# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Wails is pinned to `v3.1.0`, up from `v3.0.0-beta.2`. Wails v3 is GA since
  `v3.0.0`; its release notes fix every published Wails v3 security advisory
  except GHSA-2p5f-2gx8-mh8m, which is partly fixed, and ask apps on
  `v3.0.0-beta.30` or earlier to upgrade. The wrapper's Go API and its frontend
  bindings are unchanged.
- The module now requires Go 1.26, the minimum for Wails v3.0.0 and later.
  Build with Go 1.26.10 or 1.27.3 or later for the `crypto/x509` security fix
  (GO-2026-6809). go-pkceflow itself still supports Go 1.25.
- Documentation describes Wails v3.1.0 rather than beta.2:
  - Application events are still dispatched without source order, and native
    iOS listeners are still registered asynchronously. The listener-teardown
    race of beta.2 is fixed upstream.
  - Android and iOS still do not deliver launch URLs as
    `ApplicationLaunchedWithUrl` (wailsapp/wails#5808), so mobile support stays
    unavailable end to end (#8). The Android `singleTask` launch-mode change
    (wailsapp/wails#5727) shipped in Wails v3.0.0.
  - The GTK3 backend (`-tags gtk3`) is still available in v3.1, but Wails has
    announced it as temporary. CI keeps building and testing it.
  - The single-instance section notes the `UniqueID` rules Wails now enforces
    on Linux.

## [v0.10.0-alpha.1] - 2026-12-08

### Added

- README section "Asking the user to sign in again", for apps that set the
  core library's new `RefusalKeepsGrace` policy, and `oidcauth:reauth-required`
  in the list of forwarded events. Both pass through the wrapper unchanged:
  `AuthStatus()` returns the core `AuthStatusResult`, which now has
  `needs_login`.
- The desktop example shows a sign-in prompt when `needs_login` is true or
  `oidcauth:reauth-required` arrives. Run it with `PKCEFLOW_KEEP_GRACE=10m` to
  opt in; its README shows how to trigger the prompt by revoking the session in
  Keycloak.

### Changed

- Core is pinned to go-pkceflow `v0.10.0-beta.1`. What wrapper consumers see:
  - `pkceflow.Config` has `RefreshRefusal`. With `RefusalKeepsGrace`, a
    refused refresh token no longer ends the session while grace remains.
    `AuthStatus()` reports `needs_login: true`, the lasting signal, and
    `oidcauth:reauth-required` is emitted as a prompt to read it (normally
    once; it can repeat after a restart if the app ended before the state was
    saved). The session stays usable until grace ends, then
    `oidcauth:session-expired` is emitted. A successful `Login()` clears it.
    The default, `RefusalEndsSession`, is unchanged.
  - A refresh whose response was lost, or one interrupted by a restart, no
    longer ends the session when the provider then refuses the refresh token it
    may have spent. Grace is kept instead. Before sending a refresh request the
    service saves the token state with a marker, so each token generation's
    first refresh writes the store once more. A refresh is not sent when that
    save fails.
  - A custom `TokenPersistence` passed as `Options.Store` must store and return
    every exported `TokenState` field, now including `RefreshInFlight` and
    `NeedsLogin`. `filestore` already does; `oidctest.CheckStoreRoundTrip`
    checks a custom store.

### Security

- go-jose is bumped from v4.1.4 to v4.1.9 through the core pin, which picks up
  GHSA-mgcc-cww5-fp2q, GHSA-vvm8-gf78-28g4 and GHSA-4w3g-jfj2-cw2q. go-jose now
  rejects RSA keys with a modulus over 4096 bits; see the core changelog.

## [v0.9.1-alpha.1] - 2026-11-30

### Added

- Changelog tracking for upcoming releases.
- README section recommending Wails `SingleInstance` for desktop apps whose
  provider rotates refresh tokens. Instances that share one token store race on
  every rotation, and the instance that loses can end the session for all of
  them.

### Changed

- Core is pinned to go-pkceflow `v0.9.1-beta.1`. What wrapper consumers see:
  - Pausing refresh work, through `Pause()` or on Android `ActivityPaused` and
    iOS `ApplicationDidEnterBackground`, no longer cancels a refresh already in
    flight. It runs to completion and is persisted, so a Save and an
    `oidcauth:token-refreshed` or `oidcauth:session-expired` event can follow a
    pause. Previously, on a provider that rotates refresh tokens, a cancelled
    refresh could spend the stored token without delivering its replacement,
    which ended the session after a restart.
  - A refresh whose new ID token cannot be checked because the provider's
    signing keys could not be fetched no longer ends the session. The new ID
    token is discarded and `Claims()` keeps returning the previous claims until
    a later refresh returns one that verifies.
  - On Linux and macOS, `AuthStatus()`, `IsAuthenticated()` and the refresh
    schedule follow the wall clock across sleep. A laptop that slept past the
    access token's expiry or the end of grace could report the session as
    usable, and a scheduled refresh ran late by the time spent asleep.
  - RP-Initiated Logout sends `client_id` alongside `id_token_hint`.

[Unreleased]: https://github.com/GyldendalDigital/wails-pkceflow/compare/v0.10.0-alpha.1...HEAD
[v0.10.0-alpha.1]: https://github.com/GyldendalDigital/wails-pkceflow/compare/v0.9.1-alpha.1...v0.10.0-alpha.1
[v0.9.1-alpha.1]: https://github.com/GyldendalDigital/wails-pkceflow/compare/v0.9.0-alpha.10...v0.9.1-alpha.1
