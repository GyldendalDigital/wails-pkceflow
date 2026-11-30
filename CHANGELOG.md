# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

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

[Unreleased]: https://github.com/GyldendalDigital/wails-pkceflow/compare/v0.9.1-alpha.1...HEAD
[v0.9.1-alpha.1]: https://github.com/GyldendalDigital/wails-pkceflow/compare/v0.9.0-alpha.10...v0.9.1-alpha.1
