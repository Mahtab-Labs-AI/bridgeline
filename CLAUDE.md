# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Bridgeline is an Android app that shares the host phone's **cellular data** without system tethering. It runs an
app-level HTTP proxy and binds every upstream socket to the cellular network ("bound or refuse"). Up to 3 clients
connect over a Wi-Fi Direct group (`DIRECT-xy-…`) or one laptop over USB (`adb forward`). Nothing is installed on
clients; they use a PAC URL, a `.mobileconfig`, or a manual proxy setting.

The source of truth for design decisions is `docs/superpowers/specs/2026-11-19-android-wifi-proxy-design.md`
(§8a USB, §12 Plan 2b / Wi-Fi Direct decisions). `HANDOFF.md` holds current state, open items and device-test gaps.

## Build and test

Toolchain: JDK 21, Android SDK with `platforms;android-36` and `build-tools;36.0.0`, `local.properties` with `sdk.dir`.
Versions are pinned (Gradle 8.14.3, AGP 8.13.2, Kotlin 2.2.20, Compose BOM 2026.06.01; newer BOMs need compileSdk 37 +
AGP 9, so don't bump casually). On Windows, dot-source `scripts/env.ps1` first to put JDK 21 on `JAVA_HOME`.
On Linux, install Temurin 21 and the Android command-line tools under the home directory, then
`sdkmanager --sdk_root=$ANDROID_HOME "platforms;android-36" "build-tools;36.0.0" "platform-tools"` (recent
command-line tools no longer need `--licenses`). No emulator is needed: every test is a JVM unit test.

```bash
# What CI runs (.github/workflows/ci.yml) - run this before pushing
./gradlew :proxy-core:test :app:testDebugUnitTest :app:assembleDebug :app:lintDebug

# Single test class / single test (JUnit 5; test names are backtick sentences)
./gradlew :proxy-core:test --tests 'com.wifiproxy.core.clients.ClientRegistryTest'
./gradlew :proxy-core:test --tests 'com.wifiproxy.core.clients.ClientRegistryTest.addSlot respects maxClients'
./gradlew :app:testDebugUnitTest --tests 'com.wifiproxy.app.service.SessionControllerTest'
```

- **Zero Kotlin compiler warnings is enforced**: CI fails on any line starting with `w: ` in the build output.
- All tests are JVM unit tests (no instrumented/Compose UI tests, no Robolectric). `:app` tests use fakes for every
  Android-facing seam; `kxml2` stands in for `XmlPullParser`.
- Some `:proxy-core` tests bind `127.0.0.2`; macOS needs that loopback alias added.

## Architecture

Two Gradle modules (root project name `android-wifi-proxy`, package `com.wifiproxy`):

### `:proxy-core` - pure Kotlin/JVM data plane
`ProxyServer` reads one request head per connection and decides: local content (`LocalContent`: PAC, mobileconfig,
fixed `/proxy.pac` and `/proxy.mobileconfig` paths), connectivity-probe answer (`Probes`), `CONNECT` tunnel, or a single
plain-HTTP forward (`Connection: close`). Pieces it composes:
- `ClientRegistry` - slots (pinned USB slot, coded slots with tokens, and unpersisted per-IP "auto" slots for open
  admission), token→IP binding, cap enforcement, idle-seat eviction (on demand only, via `ProxyServer.revoke`).
- `Egress` interface (DNS + bound channels) → `Dialer` (happy-eyeballs, IPv6 first) → `DestinationFilter` (post-DNS
  block of loopback/RFC1918/CGNAT/link-local/P2P subnet/host's own addresses; NAT64 deliberately allowed).
- `NioLoop` (one selector thread) + `Tunnel` (per-direction failure policy, `TunnelResult.responseComplete` drives the
  RST-vs-FIN abort rule) + `ChannelIo`.
- Each `start()` creates a fresh internal `Run` so leftover handlers can't touch a later run's state.
- `ProxyEvent` is the verbose-diagnostics event stream; it must never carry hostnames, paths, tokens or destination IPs.

### `:app` - Android host
- `ProxySessionService` (`connectedDevice` foreground service, `START_STICKY`) builds the real egress/link and hosts a
  `SessionController`. Its `serviceScope` runs on a **single** `Dispatchers.Default.limitedParallelism(1)` instance so
  start/stop/watchdog/network-change coroutines are strictly serialized.
- `SessionController` owns the state machine (`Idle → Starting → Running ⇄ Degraded → Stopping → Idle`) and runs up to
  two `ProxyServer`s over **one shared `ClientRegistry`**: a loopback listener for USB and a Wi-Fi Direct listener on the
  group-owner IP while the link is up. All its dependencies (`SessionEgress`, `LinkManager`, `SlotPersistence`,
  `SessionServerFactory`, clock, scope) are injected so it is tested on the JVM with fakes.
- `SessionHolder` exposes the live controller as a `StateFlow` (intentionally never nulled - see its KDoc) to
  `ServiceSessionRepository`.
- UI talks only to the `SessionRepository` interface. `RepositoryProvider` swaps between `ServiceSessionRepository`
  (real) and `FakeSessionRepository` (demo mode, fake data) by recreating the repository and closing the old one.
- `egress/CellularEgress` (cellular `requestNetwork`, `bindSocket`, `DnsResolver` with timeout + TTL cache),
  `wifi/P2pGroupLink` + `AndroidP2pApi` (group create, SSID/passphrase read-back verification, recreate),
  `wifi/CredentialStore` + `SecretBox` (Keystore AES-GCM), `wifi/SlotStore`, `settings/HostConfigSource`,
  `logs/Verbose*` (opt-in, 30-min auto-off, rate-limited, privacy-filtered), `kit/` (offline "Laptop kit" built from
  platform-tools + `tools/usb-client/connect-usb.ps1`, copied into assets by the `copyLaptopKitAssets` Gradle task).

## Binding rules (from README "`:proxy-core` rules" and "Handoff notes for Plan 2")

- `:proxy-core` must stay Android API 29 compatible: only `java.nio`, `java.net`, `java.util`, `java.security` and
  kotlinx-coroutines. No `java.net.http`, no `java.nio.file`, no JDK 11+ library APIs.
- `ProxyServer` binds only to the group-owner IPv4 (or loopback for USB) - never a wildcard; cellular IPv6 is often
  globally routable.
- Close channels awaited on a `NioLoop` via `NioLoop.closeChannel`, and await from a real dispatcher (`NioLoop` resumes
  continuations on its own thread).
- `DirectEgress` is test-only; on Android all upstream sockets and DNS go through the cellular `Egress`.
- `Egress.newChannel()` returns a bound channel or throws ("bound or refuse"), closes what it opened on failure or
  cancellation, and throws `EgressUnavailableException` when the network is gone. Timeouts must surface as
  `IOException` (e.g. `SocketTimeoutException`), never `TimeoutCancellationException`, or the client gets no 504.
- Revoke slots only through `ProxyServer.revoke` (it also kills the slot's tunnels); `ClientRegistry.revoke` is internal.
- `ProxyConfig` is immutable. A password, group-owner IP or egress-network change means `stop()` and build a new
  `ProxyServer`. `stop()` blocks up to ~1 s - never call it on the main thread.
- Call `ClientRegistry.clearBindings()` on group teardown/recreate and password change; refresh the filter
  (`ProxyServer.updateFilter`) with the host's interface addresses whenever `LinkProperties` change.
- Never log website names, URLs, tokens, the Wi-Fi password, or non-local addresses (enforced by `VerbosePrivacyTest`).
- Many files carry KDoc explaining concurrency invariants (serialized lifecycle, lock ordering, review-finding tags like
  `(C2)`, `(I7)`). Read the comment above code before changing it.

## Versioning, branches, releases

- Version is `MAJOR.MINOR.PATCH.BUILD`. `version.properties` holds major/minor/patch; BUILD = `git rev-list --count HEAD`,
  computed in `app/build.gradle.kts` via a `ValueSource` (keep it that way for configuration-cache safety).
- Because BUILD is the commit count, `main` accepts **merge commits only** (no squash/rebase) via PR, with the
  "Build and test" check required. Flow: feature branches → `develop` → PR `develop` → `main`.
- Release: bump `version.properties`, move `## [Unreleased]` in `CHANGELOG.md` to a dated `## [x.y.z]` section, merge
  to `main`, tag `vX.Y.Z.BUILD`; `release.yml` builds and publishes the APK with that changelog section.
- Debug builds sign with the repo-pinned `app/debug.keystore` so CI and local APKs install over each other.

## Repo conventions

- Commits are authored as `Mahtab Labs AI <359696312+Mahtab-Labs-AI@users.noreply.github.com>`, with **no
  `Co-Authored-By` trailer** and no personal emails in messages or files.
- Stage and commit by explicit paths only; check `git diff --cached --name-only` first.
- Never change the host PC's proxy settings in tests; use `connect-usb.ps1 -DryRun`.
- `.gitattributes` forces LF, except CRLF for `*.bat`, `*.cmd`, `*.ps1`.
- Design work follows the superpowers flow: spec in `docs/superpowers/specs/`, plan in `docs/superpowers/plans/`, then
  implementation with per-task reviews; device verification notes go in `docs/verification/`.
