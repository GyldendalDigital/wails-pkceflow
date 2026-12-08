# wails-pkceflow

A [Wails v3](https://wails.io/) service wrapper for
[go-pkceflow](https://github.com/GyldendalDigital/go-pkceflow). It provides
OIDC PKCE authentication as a Wails service with lifecycle management, event
bridging, automatic mobile refresh-loop control, and an adapter from Wails
launch-URL events to the core mobile callback handler.

## Status

**Pre-1.0 alpha wrapper, built and tested with Wails v3.1.0.** The wrapper API
may still change. A manual run against a vanilla Keycloak, on Wails
v3.0.0-beta.2, has covered login, token exchange, refresh, and logout on both
Linux and Windows. The macOS auth lifecycle still needs manual validation. The
wrapper's mobile adapter is unit-tested, but Wails v3.1.0 does not produce the
required launch-URL events on Android or iOS (Wails itself marks mobile as
experimental), so end-to-end Wails mobile support is not available on the
pinned release. This does not limit core `mobileflow` or Wails desktop use.

Wails v3 requires Go 1.26 or newer, and so does this module. Build with Go
1.26.10 or 1.27.3 or later, which include a `crypto/x509` security fix
(GO-2026-6809), as the Wails v3.0.0 release notes recommend. The core library
still supports Go 1.25.

## Features

- Wails v3 service adapter with `ServiceStartup` / `ServiceShutdown` lifecycle
- Automatic session restore, optional background OIDC discovery, and background
  token refresh
- Configurable handling of operational session-restore failures, with a
  frontend-safe latched status
- Event bridge from go-pkceflow auth events (`oidcauth:*`) to Wails application events
- Mobile event adapter: forwards `ApplicationLaunchedWithUrl` events when the
  Wails host supplies them; Wails v3.1.0 does not yet do so on Android or iOS
- Automatic refresh pause/resume from Android and iOS application lifecycle
  events; desktop behavior is unchanged
- Library-provided frontend service with no raw OAuth token or core-client
  access
- Structured, frontend-friendly results with fixed, redacted error summaries
- Backend-only `Pause` / `Resume` methods for explicit application policy
- Injectable HTTP client for auth traffic: timeouts, proxies, custom CA bundles

## Installation

```bash
go get github.com/GyldendalDigital/wails-pkceflow
```

## Usage

Create the auth service with `New`, keep its core client for Go-side API calls,
and register the service returned by `Frontend()` with Wails. The frontend
service deliberately omits the backend-only `Client()`, `Pause()`, and
`Resume()` methods:

```go
package main

import (
	"context"
	"log"
	"net/http"

	"github.com/wailsapp/wails/v3/pkg/application"

	pkceflow "github.com/GyldendalDigital/go-pkceflow"
	"github.com/GyldendalDigital/go-pkceflow/desktopflow"
	"github.com/GyldendalDigital/go-pkceflow/filestore"
	wailspkceflow "github.com/GyldendalDigital/wails-pkceflow"
)

func main() {
	handler := desktopflow.New(15051) // desktop: localhost callback
	store, err := filestore.NewDefault("com.example.myapp")
	if err != nil {
		log.Fatal(err)
	}

	authSvc, err := wailspkceflow.New(wailspkceflow.Options{
		Config: pkceflow.Config{
			IssuerURL: "https://login.example.com/realms/myapp",
			ClientID:  "myapp-desktop",
		},
		Flow:     handler,
		Store:    store,
		AutoInit: true, // run OIDC discovery in the background on startup
	})
	if err != nil {
		log.Fatal(err)
	}

	// Keep this in the Go API layer. Frontend() has no Client accessor.
	client := authSvc.Client()
	// Use BearerTransport to inject tokens into API calls automatically:
	apiClient := &http.Client{
		Transport: pkceflow.BearerTransport(client.TokenFn(context.Background()), nil),
	}
	_ = apiClient // inject into your API service constructors

	app := application.New(application.Options{
		Name: "My App",
		Services: []application.Service{
			application.NewService(authSvc.Frontend()),
		},
	})
	app.Window.NewWithOptions(application.WebviewWindowOptions{
		Title:  "My App",
		Width:  900,
		Height: 700,
	})
	if err := app.Run(); err != nil {
		log.Fatal(err)
	}
}
```

The complete [desktop example](examples/wails-desktop) uses this pattern with a
Dockerized Keycloak realm, event-driven notifications, and ID token claims.
Register `authSvc.Frontend()`, not `authSvc`: binding `AuthService` itself would
also expose its Go-only methods to Wails binding generation.

While the service is active, let it own `Client().StartRefreshLoop` and
`Client().StopRefreshLoop`; calling those core controls directly bypasses the
wrapper's lifecycle state. Use the backend-only `authSvc.Pause()` and
`authSvc.Resume()` methods for application policy.

### Session restore failures

Session restoration distinguishes a normal logged-out start from an operational
persistence failure. Missing or malformed persisted content is a normal
`no_session` outcome. A Keychain, Keystore, permission, I/O, or native bridge
failure is `persistence_unavailable`.

The compatibility-default `RestoreErrorContinue` policy starts the service
logged out or with any unchanged usable in-memory state, logs a fixed warning,
and emits the advisory
`wailspkceflow:restore-persistence-unavailable` event. Set
`RestoreErrorFailStartup` when an operational failure from an attempted startup
Load must abort startup:

```go
authSvc, err := wailspkceflow.New(wailspkceflow.Options{
	Config:             config,
	Flow:               handler,
	Store:              store,
	RestoreErrorPolicy: wailspkceflow.RestoreErrorFailStartup,
	OnRestoreError: func(err error) {
		// Go-only policy or telemetry. Use errors.Is/errors.As deliberately;
		// never forward the cause or its text to the frontend.
		_ = err
		reportPersistenceUnavailable()
	},
})
```

Strict failure occurs before event subscriptions, refresh work, and background
discovery start. `OnRestoreError`, when configured, runs synchronously in both
modes outside the service lifecycle lock and must return promptly. The returned
and callback errors have fixed safe text and preserve the backend cause for
Go-side `errors.Is` / `errors.As` use.
An overlapping `ServiceStartup` call returns `ErrServiceStartupInProgress`;
calling startup again after the service is active remains an idempotent no-op.
Strict mode fails that startup attempt; it does not zeroize or revoke an
existing in-memory session, hide the backend-only `Client()`, or monitor later
Save/Delete availability.

Core can also retain an authoritative in-memory generation whose Save is still
pending recovery. In that case `RestoreSession` returns `restored` without
probing Load, and strict startup proceeds. Strict mode is an error policy, not a
forced persistence-health probe.

Frontend listeners may not exist during Wails service startup, so the event is
only advisory. Its payload is the string `"persistence_unavailable"`.
`RestoreStatus()` is the authoritative latched query:

| Value | Meaning |
|-------|---------|
| `pending` | Startup has not completed its latest restore attempt |
| `restored` | Non-zero persisted or authoritative in-memory state was retained or installed |
| `no_session` | No usable persisted state was returned; missing and malformed content land here |
| `persistence_unavailable` | An operational persistence Load failure prevented restoration |

Restore status describes the startup Load attempt, not current token validity;
use `AuthStatus()` for validity and grace-period decisions. In particular
`restored` does not imply a usable session: a session the provider has refused
still restores, because the ID token is retained so `Claims()` can name the user
for a re-authentication prompt. Gate the UI on `AuthStatus()` or
`IsAuthenticated()`, never on `restored`. It also does not
report later persistence Save failures after login/refresh or Delete failures
during logout. Those transitions follow the core library's documented
durability behavior.

### Frontend-bound methods

`FrontendService` exposes exactly these application methods. Tokens are never
returned by them; Wails consumes the service lifecycle methods internally.

| Method | Returns | Purpose |
|--------|---------|---------|
| `Login()` | `AuthResult` | Start the OIDC PKCE login flow |
| `Logout()` | `AuthResult` | Clear in-memory state, attempt persistence deletion, revoke the refresh token when the provider advertises an endpoint, and run RP-Initiated Logout when supported |
| `AuthStatus()` | `pkceflow.AuthStatusResult` | Current auth state (no network) |
| `IsAuthenticated()` | `bool` | Whether a usable session exists |
| `Claims()` | `(ClaimsDTO, AuthResult)` | Decoded ID token claims |
| `RestoreStatus()` | `RestoreStatus` | Latched, frontend-safe session restore outcome |

`AuthStatus()` and `IsAuthenticated()` report whether a session is usable,
including while the core library's offline grace period covers an expired access
token. Grace is asymmetric by design: it covers "the app could not reach the
provider", and it ends immediately when the provider is reachable and refuses the
refresh token, so a revoked account stops working at once rather than coasting to
the end of the grace window. That refusal is persisted, so it also survives a
restart. An app can opt out of this with `RefusalKeepsGrace`; see
[Asking the user to sign in again](#asking-the-user-to-sign-in-again). See the
core library's "Grace Period Semantics" for the full table.

`AuthResult` carries a stable `code` (`""` on success, or `cancelled`,
`flow_in_progress`, `not_initialized`, `not_authenticated`, `session_expired`,
an OAuth2 error code, or `error`) so the frontend can branch without string
matching. `flow_in_progress` means another frontend login or logout command is
still active. `message` is a fixed frontend-safe summary; backend and provider
error text is never forwarded.

`ClaimsDTO.Raw` contains all verified provider-issued ID-token claims, but not
the encoded ID token or OAuth tokens. Configure custom claims with the webview
audience in mind.

Claims come from the most recently verified ID token. If a refresh returns a new
ID token that cannot be checked because the provider's signing keys could not be
fetched, the session continues on the refreshed access and refresh tokens, the
new ID token is discarded, and `Claims()` keeps returning the previous claims
until a later refresh returns one that verifies.

### Auth events

The service forwards go-pkceflow events to Wails app events verbatim. Listen for
them in the frontend or in Go:

- `oidcauth:logged-in`
- `oidcauth:logged-out`
- `oidcauth:token-refreshed`
- `oidcauth:session-expired`
- `oidcauth:reauth-required` (only under `RefusalKeepsGrace`, below)
- `oidcauth:init-failed`

`oidcauth:session-expired` needs care. By default it fires as soon as the
provider refuses the refresh token, which can be during `ServiceStartup` —
before the webview has run its JavaScript and attached listeners. Delivery is
best effort: it is emitted at most once per refusal and normally not again on a
later launch (it can be, if the app ended before the refusal was saved). A
frontend that only listens for the event can miss it permanently.

**Call `AuthStatus()` when your frontend mounts** and treat
`can_use_app == false` as the authoritative logged-out signal. Use the event to
react promptly while the app is running, not as the only source of truth.

The wrapper also emits
`wailspkceflow:restore-persistence-unavailable` as a startup advisory. Its
payload is `"persistence_unavailable"`; query `RestoreStatus()` for the latched
outcome. As with other Wails application events, concurrent asynchronous
shutdown may race with delivery; it cannot restart refresh work or leave a
service-owned subscription active.

### Asking the user to sign in again

Some providers end refresh tokens on a fixed schedule, for example a day after
sign-in. By default the refusal that follows ends the session, so online users
have to sign in every time a token runs out. Set the core library's
`RefusalKeepsGrace` policy to keep them working for the rest of the grace period
instead:

```go
svc, err := wailspkceflow.New(wailspkceflow.Options{
	Config: pkceflow.Config{
		// ...
		GracePeriod:    30 * 24 * time.Hour,
		RefreshRefusal: pkceflow.RefusalKeepsGrace,
	},
	// ...
})
```

When the provider refuses the refresh token while grace remains, the session
stays usable (`can_use_app` is true) and the service asks for a new sign-in:

- `AuthStatus()` reports `needs_login: true`. It is persisted, so it survives a
  restart. `needs_login` is only ever true while `can_use_app` is.
- `oidcauth:reauth-required` is emitted when that state is committed.
  Delivery is best effort: it is normally not repeated on a later launch, but
  it can be if the app ended before the state was saved. Like
  `oidcauth:session-expired`, it can fire before the webview listens, so read
  `needs_login` when the frontend mounts and treat the event as a prompt to
  consult it.
- A successful `Login()` clears it. If the user does not sign in,
  `oidcauth:session-expired` is emitted when grace runs out, also after a
  restart.

Show a sign-in prompt while keeping the app's content available. The desktop
example does this when run with `PKCEFLOW_KEEP_GRACE`. The provider's answer
cannot tell an expired refresh token from a revoked one, so a revoked user also
keeps working until grace ends. Opt in only when the app's backend enforces
access to anything new. See the core library's
[Keeping grace after a refusal](https://github.com/GyldendalDigital/go-pkceflow#keeping-grace-after-a-refusal).

### Mobile

On mobile, pass a `mobileflow.Handler` as `Flow`. Because the handler also
implements `URLDeliverer`, the wrapper automatically routes Wails
`ApplicationLaunchedWithUrl` events to it:

```go
handler := mobileflow.New(
	"https://app.example.com/auth/callback",
	openURL,
)
authSvc, err := wailspkceflow.New(wailspkceflow.Options{
	Config: pkceflow.Config{
		IssuerURL: "https://login.example.com",
		ClientID:  "my-mobile-app",
	},
	Flow: handler,
})
```

The application configures its Android intent filters or iOS URL
types/associated domains and supplies the external-browser opener. On a Wails
release with mobile host delivery, Wails turns native callbacks into
`ApplicationLaunchedWithUrl`; this wrapper forwards that event unchanged; core
`mobileflow` validates and correlates it. The pinned Wails release does not yet
provide that native event path.

`DeepLinkDelivery` remains available as an explicit override when delivery must
go somewhere other than `Flow`. The wrapper forwards every launch URL unchanged
and never parses or logs it; hardened callback URI and state correlation belongs
to core `mobileflow`, which safely ignores unrelated links.

The wrapper automatically stops refresh work for Android `ActivityPaused` and
iOS `ApplicationDidEnterBackground`, then resumes it for Android
`ActivityResumed` and iOS `ApplicationWillEnterForeground`. Mobile applications
do not need to duplicate those subscriptions. Desktop builds register no mobile
lifecycle events. The backend-only `Pause()` and `Resume()` methods remain
available for explicit application policy; repeated calls are no-ops. Manual
and mobile pause reasons compose: `Pause()` remains in effect across automatic
foreground events until Go code calls `Resume()`, and `Resume()` does not start
refresh work while the application is still backgrounded.

Pausing, automatically or through `Pause()`, schedules no further refresh but
does not cancel one already in flight. A provider that rotates refresh tokens
may already have spent the token that was sent, so the attempt runs until the
provider answers or the core library's two-minute deadline passes, and its
result is committed and persisted. A Save and an `oidcauth:token-refreshed` or
`oidcauth:session-expired` event can therefore still follow a pause.

Service shutdown cancels a pending login/logout and removes the launch-URL and
mobile lifecycle subscriptions. Callbacks that observe a stopped service
generation are ignored.

Wails v3.1.0 does not preserve source order when dispatching application
events: it starts independent goroutines for events and listeners. The wrapper
serializes refresh transitions but cannot reconstruct pause/resume order after
Wails has discarded it. Wails also registers native iOS listeners
asynchronously, so it can miss an initial background event in a narrow startup
window. The listener-teardown race of earlier betas is fixed: dispatch now
copies the listener list before calling it. Wrapper state remains
generation-guarded; complete ordering guarantees require upstream Wails
changes.

The active core flow exists only in process memory. A cold-launch URL can prove
that the host delivered an event, but it cannot resume a login or logout whose
process was killed; the application must start that flow again.

The wrapper subscription and forwarding behavior is implemented and
unit-tested, and core `mobileflow` validates callbacks once delivered. The
missing step is native OS-to-Wails event production: Wails v3.1.0 does not yet
include the proposed mobile deep-link delivery
([wailsapp/wails#5808](https://github.com/wailsapp/wails/pull/5808)). The
Android warm-start change, which defaults the activity to `singleTask`
([wailsapp/wails#5727](https://github.com/wailsapp/wails/pull/5727)), shipped
in Wails v3.0.0.

[Issue #8](https://github.com/GyldendalDigital/wails-pkceflow/issues/8) tracks
only that Wails mobile host integration and its emulator/device acceptance
test. It does not block go-pkceflow or Wails desktop dogfooding. Do not claim
turnkey Wails mobile support until the host path exists in an official pinned
Wails release and the device check passes.

### Running the example in a paired workspace

`examples/wails-desktop` is a nested Go module. If a parent `go.work` includes
only the two library modules, either add the example module to that workspace
or run it with:

```bash
GOWORK=off go run .
```

PowerShell equivalent:

```powershell
$env:GOWORK = "off"
go run .
```

## Custom HTTP client

`Options.HTTPClient` is used for every outbound request the core client makes:
OIDC discovery, JWKS fetching, token exchange, token refresh, and token
revocation on logout.

Set it. The standard library's default client has **no timeout**, so a slow or
blackholed token endpoint blocks every caller of the token getter indefinitely,
including whatever application code sits on that path.

```go
authSvc, err := wailspkceflow.New(wailspkceflow.Options{
	Config: config,
	Flow:   handler,
	Store:  store,
	HTTPClient: &http.Client{
		Timeout: 30 * time.Second,
	},
})
```

Use the same field for corporate proxies, custom CA bundles or mutual TLS, and
transport tuning. The client is passed to `pkceflow.WithHTTPClient` unchanged;
the library never mutates it and never disables TLS verification on your behalf.
Context deadlines (`LoginTimeout`, `LogoutTimeout`, and any `ctx` you pass) still
apply independently of the client's own `Timeout`, except that the revocation
request carries its own short budget in addition to `LogoutTimeout`, and always
refuses to follow redirects so a discovery document cannot replay a refresh token
to another host.

## One instance per token store

If your provider rotates refresh tokens, run the desktop app as a single
instance.

Every instance of the app uses the same token store, because `filestore` derives
its path from the app ID. Each instance runs its own refresh loop on the same
schedule, so all of them present the same refresh token at about the same time.
A provider that rotates refresh tokens accepts that token only once, and refuses
the other instances. Depending on timing, an instance can record that refusal in
the shared store, which ends the session for every instance. See the core
[Grace Period Semantics](https://github.com/GyldendalDigital/go-pkceflow#grace-period-semantics).
On a provider with reuse detection, the second presentation can also revoke the
new token the first instance just received.

Wails v3 can enforce a single instance. Use the same identifier you pass to
`filestore.NewDefault`. On Linux, Wails uses it as a D-Bus name, so it must be
dot-separated elements of letters, digits, `_` and `-`, none empty and none
starting with a digit, such as `com.example.myapp`:

```go
app := application.New(application.Options{
	Name: "My App",
	SingleInstance: &application.SingleInstanceOptions{
		UniqueID: "com.example.myapp",
		OnSecondInstanceLaunch: func(application.SecondInstanceData) {
			// Bring the existing window to the front.
		},
	},
	// ...
})
```

Windows and Linux start a new instance on every launch by default. On macOS,
launching from Finder normally brings the running app to the front, but
starting the binary directly runs a second copy.

## Related

- [go-pkceflow](https://github.com/GyldendalDigital/go-pkceflow) -- The core OIDC library (framework-agnostic)
- [Core provider setup guides](https://github.com/GyldendalDigital/go-pkceflow#documentation)
- [Desktop example](examples/wails-desktop)

## License

[MIT](LICENSE)
