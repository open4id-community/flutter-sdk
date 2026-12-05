# Open4ID Flutter SDK — User Guide

Welcome to the Open4ID Flutter SDK (`open4id_sdk`), the Flutter authentication
SDK for Open4ID player identity in games and apps. One Dart API drives all
supported platforms: Android delegates to the native Java SDK, and iOS and
macOS share the Swift sources delegating to the native Swift SDK. This guide
walks producers through installation, per-platform setup, configuration,
sign-in, and the operational details needed to ship to Google Play, the App
Store, and the Mac App Store.

For a condensed reference, see [README.md](README.md).

**At a glance:**

- OAuth 2.0 Authorization Code + PKCE (S256) against the Open4ID
  authorization server — no web views you own, no OAuth secrets in the app.
- Opaque, server-validated tokens; the SDK never parses or trusts a JWT
  locally.
- Authentication and payment operations delegate to the platform-native
  clients through platform channels. The Dart facade does not expose every
  native API; consult its API reference for supported methods.
- Google sign-in works on all platforms: Google Play Services on Android,
  the interactive GoogleSignIn sheet on iOS, and the native
  `signIn(withPresentingWindow:)` browser flow on macOS.
- Optional prebuilt login UI: a full-page view and a modal dialog widget with
  English/French/Turkish/Japanese/Korean localization.

## Contents

1. [Requirements](#requirements)
2. [Installation](#installation)
3. [Android project setup](#android-project-setup)
4. [iOS project setup](#ios-project-setup)
5. [macOS project setup](#macos-project-setup)
6. [Configure the client](#configure-the-client)
7. [Sign players in](#sign-players-in)
8. [Login UI (built-in widgets)](#login-ui-built-in-widgets)
9. [Social providers](#social-providers)
10. [Session management](#session-management)
11. [Player account flows](#player-account-flows)
12. [Delegate verification to your server (server callback)](#delegate-verification-to-your-server-server-callback)
13. [Device attestation](#device-attestation)
14. [Payments](#payments)
15. [Error handling](#error-handling)
16. [Token storage](#token-storage)
17. [Security model](#security-model)
18. [Troubleshooting](#troubleshooting)

## Requirements

| Item | Requirement |
|------|-------------|
| Dart SDK | 3.0.0 or newer |
| Flutter | 3.16.0 or newer |
| Android | minSdk 26 (Android 8.0); Google Play Services device for the Google flow |
| iOS | iOS 16.0+ deployment target; Swift Package Manager enabled in the host project |
| macOS | macOS 13.0+ deployment target; Swift Package Manager enabled in the host project |

## Installation

Add the package from [pub.dev](https://pub.dev/packages/open4id_sdk):

```yaml
dependencies:
  open4id_sdk: ^1.1.2
```

```sh
flutter pub get
```

The package delegates each platform to its native SDK, resolved automatically
at build time:

- **Android** — `com.open4id:open4id-sdk:1.1.2` from Maven Central (the plugin
  declares it; no host action needed) plus the platform channel plugin
  `com.open4id.sdk.flutter.Open4idSdkPlugin`.
- **iOS** — the native Swift SDK (`Open4IDSDK`, from `1.1.1`) resolved through
  the plugin's Swift Package manifest, plus the `GoogleSignIn-iOS` dependency
  used by the Google seam.
- **macOS** — the same native Swift SDK and shared Apple plugin sources,
  resolved through `macos/open4id_sdk/Package.swift`.

## Android project setup

Before configuring the client, your Android host needs three pieces of wiring:

1. **Deep-link intent filter.** Your `MainActivity` receives the redirect for
   GitHub/Facebook/Apple social flows as a `VIEW` intent. Register the redirect URI's
   scheme in `AndroidManifest.xml`, exactly matching the redirect URI
   registered in the Open4ID console:

   ```xml
   <activity android:name=".MainActivity" ... >
     <intent-filter>
       <action android:name="android.intent.action.VIEW" />
       <category android:name="android.intent.category.DEFAULT" />
       <category android:name="android.intent.category.BROWSABLE" />
       <!-- scheme/host/path must character-match your redirect URI -->
       <data android:scheme="com.example.game"
              android:host="open4id"
              android:pathPrefix="/" />
     </intent-filter>
   </activity>
   ```

2. **Google Play Services.** The plugin declares `play-services-auth` as a
   runtime dependency and forwards Google activity results itself. Register
   the Android package and signing certificate SHA-1 with Google.

3. **Forward social deep links.** Deliver incoming callback URLs to Dart
   through your host's deep-link integration and call
   `await auth.handleNewIntent(callbackUrl)`. The manifest filter must also
   match the provider paths (`/github-callback`, `/facebook-callback`, and
   `/apple-callback`); a filter limited to `/callback` does not match them.

## iOS project setup

1. **Enable Swift Package Manager** for the Flutter host, once:

   ```sh
   flutter config --enable-swift-package-manager
   ```

   Then run `flutter pub get` / `flutter run` once so Flutter migrates the
   Xcode project. The plugin's Swift Package manifest
   (`ios/open4id_sdk/Package.swift`) resolves the native `Open4IDSDK` and
   `GoogleSignIn-iOS` automatically — no host dependency edits needed.
   CocoaPods does not support this plugin's iOS side (the podspec fails fast
   with instructions) — the native SDK ships via SPM only.

2. **Deployment target.** Set the iOS deployment target of your host Runner to
   **16.0** or newer (matching the native SDK).

3. **Register both URL schemes** in `ios/Runner/Info.plist` — the Open4ID
   redirect scheme (must character-match the redirect URI registered in the
   Open4ID console; the example below registers bundle id
   `com.example.game` as the scheme) and, for Google, the reversed GCP
   iOS-type client id:

   ```xml
   <key>CFBundleURLTypes</key>
   <array>
     <dict>
       <key>CFBundleURLName</key>
       <string>com.example.game</string>
       <key>CFBundleURLSchemes</key>
       <array><string>com.example.game</string></array>
     </dict>
     <dict>
       <key>CFBundleURLName</key>
       <string>Google Sign In</string>
       <key>CFBundleURLSchemes</key>
       <array>
         <string>com.googleusercontent.apps.<ios-client-id></string>
       </array>
     </dict>
   </array>
   ```

   No `Info.plist` keys are needed for GitHub/Facebook/Apple — they use
   `ASWebAuthenticationSession`, which the SDK drives in-app.

### macOS project setup

The Apple sides share one set of Swift sources, so the macOS steps mirror
the iOS ones:

1. **Enable Swift Package Manager** the same way (`flutter config
   --enable-swift-package-manager`, then one `flutter pub get` /
   `flutter run`). The plugin resolves the native `Open4IDSDK` for macOS
   through `macos/open4id_sdk/Package.swift` — the same SPM tag as iOS, so
   both Apple platforms always run the same native client. CocoaPods is
   not supported (the macOS podspec fails fast with instructions).

2. **Deployment target.** Set the macOS deployment target of your host
   Runner to **13.0** or newer (matching the native SDK).

3. **Entitlements.** Flutter macOS apps run sandboxed, so add to both
   `macos/Runner/DebugProfile.entitlements` and
   `macos/Runner/Release.entitlements`:

   - `com.apple.security.network.client` (`true`) — every SDK call is an
     outbound HTTPS request and the GitHub/Facebook/Apple/Google flows open
     the default browser.
   - A keychain access group with `$(AppIdentifierPrefix)$(CFBundleIdentifier)`
     as the **first** item (`keychain-access-groups` array) — required for
     the Keychain-backed session and installation-id storage, and for
     Google credentials on macOS.

4. **Register both URL schemes** in `macos/Runner/Info.plist` exactly like
   on iOS (`CFBundleURLTypes`): your Open4ID redirect scheme and, for
   Google, the reversed GCP iOS-type client id
   (`com.googleusercontent.apps.<client-id>`). GitHub/Facebook/Apple need
   no scheme — they use `ASWebAuthenticationSession` anchored to the app's
   key window.

## Configure the client

Create exactly one `Open4IDAuthClient` per app (the plugin scopes the native
client behind it) and configure it early, e.g. in your root widget's
`initState`:

```dart
import 'package:open4id_sdk/open4id_sdk.dart';

final auth = Open4IDAuthClient();

await auth.configure(
  appId: 'app_9f3ab2c1',
  environment: 'production',                 // development | sandbox | production
  publicSdkKey: 'sdk_pk_xV7...',             // public by design; never a secret
  redirectUri: 'com.example.game://open4id/callback',
  packageName: 'com.example.game',
);
```

The `redirectUri` and `packageName` usually carry the same string on both
platforms (a custom scheme bound to your app identity), but they must be the
values registered **for that platform** in the Open4ID console — the
application registration holds one native binding per platform.

Parameters:

| Parameter | Notes |
|-----------|-------|
| `appId` | Your app's identifier (`app_` prefix), from the Open4ID console. |
| `environment` | `production` for store builds, `sandbox` for pre-release testing, `development` for local integration. |
| `publicSdkKey` | Public by design (`sdk_pk_…`); safe to embed. Never embed a secret key (`sdk_sk_…`). |
| `endpoint` | Optional override; leave the default `https://id.open4id.com/api`. A custom endpoint is invalid in `production`. |
| `redirectUri` | Native custom-scheme callback or an allowed HTTPS redirect. On Android the custom scheme must match the registered package name. Register the scheme with the operating system for social callbacks. |
| `scope` | Optional, default `openid profile email`; your value must include `openid`. |
| `packageName` | The platform's registered native binding — bundle id on iOS/macOS, package name on Android. |
| `portalOrigin` | Optional override of the Portal origin hosting the per-provider social bridges; leave for production. |
| `googleIosClientId` | **Apple platforms only.** The GCP *iOS-type* OAuth client id bound to your bundle. Needed for `signInWithGoogle()` on iOS and macOS; omitted/empty keeps Google reporting `client.auth.provider_unavailable`. Ignored on Android, which binds through its package name + SHA-1. |

Re-running `configure` reconfigures the native client and clears the Dart
session snapshot. Native configuration can restore a persisted session;
see [Token storage](#token-storage).

## Sign players in

1. **Bootstrap** — performs the native application handshake
   (`platform: "android"` / `"ios"` / `"macos"` + your native binding). It fetches app
   metadata, provider availability, and login readiness, and drives the
   provider buttons in the SDK's login UI. Re-run it on each app launch.

2. **Pick a flow** — password, guest, social, or built-in login UI.

3. **Manage the session** — read state, refresh, sign out.

```dart
import 'package:open4id_sdk/open4id_sdk.dart';

// Subscribe to session transitions from any source.
final unsubscribe = auth.onAuthStateChanged((session, user) {
  if (session != null) {
    print('signed in: ${session.userId} ${user?.email ?? '(no email)'}');
  } else {
    print('signed out');
  }
});

try {
  // 1. Bootstrap (required once per launch before using flows/UI).
  final bootstrap = await auth.bootstrap();
  print('app: ${bootstrap.displayName ?? '(no name)'} '
      'google=${bootstrap.login.google.enabled}');

  // 2. Sign in.
  // (a) Email + password.
  final session1 = await auth.signInWithPassword(
      'player@example.com', 'correct-horse');
  final user = await auth.getUser();
  print('signed in as ${user.email ?? '(no email)'} (${session1.userId})');

  // (b) Or a guest session (anonymous account; upgradeable later).
  final session2 = await auth.continueAsGuest();

  // 3. Session lifecycle.
  print(auth.getSession()?.userId);        // current session or null
  print(auth.getCachedUser()?.email);      // last user info
  print(auth.isAuthenticated());           // true while the token is fresh
  await auth.refresh();                    // rotates the token; single-flight
  await auth.ensureSession(60000);         // refresh only if within 60 s of expiry
  await auth.signOut();                    // revokes server-side, clears locally
} on SdkError catch (e) {
  // Stable keys and numeric codes — see [Error handling](#error-handling).
  print('auth error: $e');
}

// later: unsubscribe();
```

The Dart facade maintains its own in-memory session snapshot. Native SDKs
also have their own default session persistence; do not assume that
`getSession()` immediately reflects a session restored by the native layer.
See [Token storage](#token-storage) before designing restart behavior.

Error mapping note: the Dart mapper re-hydrates native errors into the typed
classes below, so identical `catch (e) { }` code works on both platforms.

## Login UI (built-in widgets)

The SDK ships two ready-made widgets so you do not have to build login screens
yourself: **`showOpen4IDAuthView`** (full-page route: email/password, sign-up,
forgot-password, guest, provider buttons, email verification, session account
view, account deletion) and **`showOpen4IDLoginDialog`** (center-screen modal
on a dimmed, tap-outside-dismissable backdrop). Both are localized in English
(`en`, default), French (`fr`), Turkish (`tr`), Japanese (`ja`), and Korean
(`ko`); unknown tags fall back to English. Each renders the provider list from the
`Bootstrap` snapshot you pass — provider buttons render only for providers
that bootstrap reports as enabled.

```dart
import 'package:open4id_sdk/open4id_sdk.dart';

// After configure + bootstrap succeeded:
await showOpen4IDLoginDialog(
  context,
  auth,            // the configured client
  bootstrap,       // last snapshot from auth.bootstrap()
  locale: 'en',    // 'en' (default), 'fr', 'tr', 'ja', 'ko'
  listener: (event) {
    // event: 'email_password' | 'guest' | 'google' | 'github' | 'facebook'
    //        | 'apple'
    //        'signed_out' | 'account_deleted' | 'session' (re-rendered
    //        an already-signed-in state)
    print('login happened: $event');
  },
);
```

Or the full-page view:

```dart
await showOpen4IDAuthView(
  context,
  auth,
  bootstrap,
  locale: 'en',
  appName: 'My Game',        // overrides bootstrap displayName in the header
  listener: (event) => print('login happened: $event'),
);
```

Both widgets close themselves after the flow they were opened for completes
(sign-in/sign-up/guest, and account deletion), and re-render to the login form
on sign-out; `onAuthStateChanged` on the client keeps any host UI around them
in sync. When provider availability changes (e.g. you enabled Google in the
console mid-session), re-open the widget after another `auth.bootstrap()` so
its provider buttons reflect the fresh snapshot.

While the signed-in account view is showing, it exposes refresh, sign out, and
delete account directly — the same operations as the headless methods.

## Social providers

Every provider is implemented by the platform-native SDK through the same
channel surface; the plugin supplies the activity on Android and the
presentation anchor on iOS automatically. State/nonce generation and the code
exchange are SDK-owned.

### Google

- **Android** — Google Play Services: the plugin presents the account picker
  and requests a **fresh server auth code** whose audience is the Web client
  from `bootstrap().auth`/`login`. Sign-outs are best-effort before each
  interactive sign-in so the picker always appears.
- **iOS** — the plugin overrides the native SDK's Google code seam with the
  interactive **GoogleSignIn-iOS** sheet: the pre-configured
  `googleIosClientId` identifies the GCP iOS-type OAuth client and
  `serverClientID` is the Web client from bootstrap; the same
  fresh-server-auth-code rule applies.

```dart
try {
  final session = await auth.signInWithGoogle();
  print('google session: ${session.userId}');
} on SdkAuthError catch (e) {
  // user closed the picker → client.auth.popup_closed
  // interaction budget (120 s) expired → client.auth.popup_timeout
  // provider consent denied / other failure → client.auth.access_denied
  print('google failed: ${e.message}');
}
```

**Simulator note (iOS):** GoogleSignIn's keychain handshake cannot complete on
iOS simulators; the Google button surfaces a typed
`client.auth.access_denied` with `gid_*` diagnostics there. Verify the full
Google round-trip on a physical device (GitHub/Facebook/Apple and all other
flows are unaffected on the simulator).

### GitHub, Facebook, and Apple

`signInWithGitHub()` (scopes `read:user user:email`) and `signInWithApple()`
(`scope=email`, `response_mode=form_post`, `nonce` doubling as state) open the
Open4ID Portal bridges — Custom Tabs on Android, `ASWebAuthenticationSession`
on iOS — and return control to your app through the redirect scheme; the SDK
exchanges the return code automatically.

`signInWithFacebook()` opens the Facebook OAuth dialog (`v26.0`,
`scope=email`) the same way and posts `facebook_code` +
`facebook_redirect_uri` to `POST /client/player_facebook_authorize`, which
exchanges the code server-side with the Vault-backed App Secret. Its default
callback is the per-app Portal bridge
`<portalOrigin>/facebook-callback/<package>` for custom-scheme redirects (or
the origin-derived `facebook-callback` page for web redirects); the resolved
URI must be registered in the Facebook app's Valid OAuth Redirect URIs.

```dart
await auth.signInWithGitHub();                    // default game callback URI
await auth.signInWithGitHub(
    callbackUri: 'com.example.game://open4id/callback'); // optional override
await auth.signInWithFacebook();                  // default Facebook callback URI
await auth.signInWithFacebook(
    callbackUri: 'com.example.game://open4id/facebook-callback'); // override
await auth.signInWithApple();                     // default Return URL
```

Facebook requires the provider enabled in bootstrap
(`bootstrap().login.facebook.enabled`); otherwise the call throws
`client.auth.provider_unavailable` with `provider=facebook`.

Timeout (120 s) maps to `client.auth.popup_timeout`; user cancellation to
`popup_closed`.

**Deep links:** register the scheme per platform (both setup sections above).
On Android, route the callback URL from your host's deep-link integration to
the Dart completion path:

```dart
final handled = await auth.handleNewIntent(callbackUrl);
// true when a pending transaction could be completed from this URL
```

## Session management

### Observing state

`onAuthStateChanged` reports Dart-client state changes such as sign-in,
sign-out, refresh, email verification, and account deletion, including
actions initiated by the built-in Flutter login UI. It is not a general
subscription to every native-side background state change. The unregister
callback cancels the listener:

```dart
final unsubscribe = auth.onAuthStateChanged((session, user) { ... });
// later:
unsubscribe();
```

### Refresh and validity

- `isAuthenticated()` checks token freshness locally (with a 30 s expiry
  skew) — useful for gating UI.
- `refresh()` rotates the token; concurrent callers coalesce into a single
  flight while one is in progress.
- `ensureSession(minValidityMs)` refreshes only when the token is inside the
  validity window; call it before routing a player into gameplay.

If the refresh token has been invalidated elsewhere (used by another client,
or revoked at sign-out), the refresh fails and the local session is cleared —
never a partially swapped state. Catch `client.auth.not_authenticated` and
route the player back to sign-in.

## Player account flows

Beyond sign-in, the SDK covers the complete account surface:

| Method | Purpose |
|--------|---------|
| `register(email, password)` | Create a new player account. |
| `resendVerification(email)` | Re-send the email-verification message. |
| `verifyEmail(token)` | Complete email verification (`token` comes from the verification link). |
| `requestPasswordReset(email)` | Send a password-reset email. |
| `resetPassword(token, newPassword)` | Finish the reset using the emailed token. |
| `linkEmail(email, password)` | Attach an email/password identity to the **current guest** session and sign in with it. |
| `deleteAccount()` | Permanently delete the signed-in account (confirm before calling; irreversible). |
| `getUser()` | Fetch `/userinfo` claims for the current access token. |

Guest sessions become real accounts through `linkEmail`; regular accounts
already own their email.

## Delegate verification to your server (server callback)

For games where sensitive entitlements (purchases, bans, leaderboards) are
verified by your own backend, the SDK can deliver a signed receipt of a
**fresh sign-in** to that server automatically. The behavior is driven by the
bootstrap snapshot: only when your app has the server callback **enabled**
(as configured in the Open4ID console) do fresh sign-ins trigger best-effort
delivery of a `ServerCallbackReceipt` (bearer access token, expiry, scope, and
user claims — never a refresh token, verifier, or authorization code). When
disabled, nothing happens.

To opt in manually (e.g. re-delivering after a failed attempt):

```dart
try {
  await auth.notifyServer();
} on SdkError catch (e) {
  // `client.auth.server_callback_disabled` when the toggle is off;
  // otherwise transport errors — the session itself is unaffected.
}
```

Best-effort means a delivery failure never invalidates the session.

## Device attestation

`Attestation.collect()` returns an audit-only verdict envelope (Play Integrity
on Android, App Attest/DeviceCheck on iOS). In this release it is never
blocking: absence or failure never gates bootstrap or auth flows, and the
verdict reports `unavailable` on emulators/simulators or when attestation is
not yet contracted for your app. Treat it as telemetry, not as an entitlement
gate.

```dart
final verdict = await Attestation.collect();
print('${verdict.platform} ${verdict.status} ${verdict.error ?? '(no error)'}');
```

## Payments

The plugin bridges each platform's native built-in store — Play Billing
(Android SDK 0.6.0+) and StoreKit (iOS SDK 0.6.0+) — behind one Dart
surface. Core API re-verifies every purchase with the store before granting
anything; the client claim is only a hint.

- **Shop**: `store().loadShop()` resolves the platform's catalog rows with
  store prices. Rows the store cannot resolve arrive with
  `resolvable: false` (disable the Buy button); a store error (network,
  store unreachable) throws `SdkStoreUnavailableError` (160003, retryable).
- **Buy**: `store().buy(productId)` opens the real store sheet, verifies
  the purchase through Core API, and acknowledges (one-time/subscription)
  or consumes (consumable) only after the server accepted the proof — an
  unverified purchase can still be auto-refunded. Branch on
  `PurchaseOutcome`: grant from `entitlements` or `receipt` only when
  `isVerified`; `pending` means ask-to-buy (a later restore picks it up);
  `cancelled` is not an error.
- **Consumables**: a verified consumable carries a `ConsumableReceipt`
  with a stable `transactionRef` (`ptx_...`, never the store token). Grant
  items keyed by that reference on `delivered`/`already_delivered`, and
  reverse `refundedQuantity` when a later ledger read reports a refund.
  Open4ID never owns item balances.
- **Restore**: `payments().restore()` is self-sufficient — the native
  stores register themselves as the proof source. A stored session
  re-submits its purchases (idempotent); a reinstall starts as a fresh
  guest and the store proof moves the anonymous binding, which is how what
  the player paid for follows the store account. A valid proof owned by
  another **credentialed** account is never taken: `restore` reports a
  `conflict` count (the player must sign in as the owner) and `verify`
  throws `SdkConflictError` (140006).
- **Interactive restore**: a "Restore purchases" button must call
  `payments().restoreInteractive()`, not `restore()`. It syncs the store
  account first — iOS runs `AppStore.sync()`, so a signed-out App Store
  account gets the sign-in sheet (a cancelled sheet throws
  `SdkStoreSignInCancelledError`, 140007); Android connects the Play client
  explicitly and includes suspended subscriptions in the query (no sheet and
  no cancellation — a failed connection stays retryable `160003`). The
  result is marked `storeSynced`, so `verified == 0` on a synced result
  means "this store account owns none of our products"; the passive
  `restore()` leaves it `false` and keeps the startup path unchanged.
- **Entitlements**: `entitlements().refresh()` re-reads the server-derived
  rows; `has(key)` is true only for `active`/`grace`; `list()` keeps
  expired/revoked history. The snapshot is cleared when the signed-in
  player changes or signs out. `onChanged` fires on verify, restore,
  refresh, sign-in, and sign-out.
- **Ledger receipts**: `payments().purchases()` is the reconciliation read
  (webhook delivery is not implemented): grant from `quantity` and reverse
  `refundedQuantity`, both idempotent per `transactionRef`. Android only in
  0.5.0 — the iOS SDK has no ledger read yet and answers
  `sdk.not_implemented`.
- **Headless proofs**: hosts that buy through Unity IAP or their own
  billing client skip `store()` entirely and forward the proof:
  `payments().verifyTransaction(productId, purchaseToken)` (Play purchase
  token on Android) or the StoreKit 2 JWS representation (iOS),
  `payments().verifyConsumable(...)` for consumables.
- **Android manifest**: hosts must declare
  `com.android.vending.BILLING` (Play refuses in-app products without it).
  The store is inert without Play services.

```dart
// A minimal shop screen.
final shop = await auth.store().loadShop();
for (final row in shop) {
  // render row.product.productId with row.formattedPrice; disable the
  // button when !row.isResolvable
}

final outcome = await auth.store().buy('sku_premium');
if (outcome.isVerified) {
  await auth.entitlements().refresh();
}
```

## Error handling

The SDK exposes a typed error hierarchy with **stable keys and integer
codes**. Never branch on the message text — strings are human-readable and can
change between minor versions:

| Dart type | Code | Meaning |
|-----------|------|---------|
| `SdkValidationError` | `100003` | Request-shape validation failure; `fieldErrors` maps the unsafe fields (e.g. `appId`, `redirectUri`). |
| `SdkAuthError` | `110003` | Invalid credentials (`110005`), email verification required (`120001`), token failures. |
| `SdkRateLimitedError` | `150001` | Rate limit; carries `retryAfterSec` (`-1` when the server did not specify). |
| `SdkUnavailableError` | `160001` | Core API or transport unavailable (timeout, HTTP 5xx, connectivity). |
| `SdkStoreUnavailableError` | `160003` | Store-side failure (Play Billing / StoreKit unreachable, product unavailable). Retryable. |
| `SdkConflictError` | `140006` | The purchase is bound to another credentialed account (`client.payment.owned_by_another_account`); restore reports it as a `conflict` count instead. |
| `SdkStoreSignInCancelledError` | `140007` | The player dismissed the App Store sign-in sheet raised by `restoreInteractive()` (`client.payment.store_sign_in_cancelled`). Nothing was submitted; offer the button again instead of treating it as a failure. iOS only. |
| `SdkInternalError` | `170001` | Unexpected internal failure. |
| `SdkNotImplementedError` | `-1` | Method not supported on the current platform or not yet shipped. |

Stable error keys mirror the sibling SDKs, e.g. `client.auth.not_authenticated`,
`client.auth.invalid_request`, `client.auth.provider_unavailable`,
`client.auth.popup_closed`, `client.auth.popup_timeout`, `client.auth.access_denied`,
`client.auth.server_callback_disabled`, `system.*`, `sdk.*` (e.g.
`sdk.not_initialized`, `sdk.not_implemented`).

All platform errors arrive as `PlatformException` and are re-thrown as the
typed classes above; `fieldErrors` and `retryAfterSec` are carried through
unchanged, so error handling code is identical on Android and iOS.

## Token storage

| Backend | Default | Notes |
|---------|---------|-------|
| Dart session snapshot | In memory | `getSession()` reads the Dart snapshot, not the native store directly. |
| Android native session | Private SharedPreferences by default | The native SDK can restore its session after a restart; Android backup settings can affect restoration after reinstall. |
| Apple native session | Keychain by default | Keychain items can survive app reinstall. |

The Dart constructor's `SessionStore` parameter is not currently wired to the
native clients. `configure()` clears the Dart snapshot even when native
configuration restores a session; test restart behavior on each platform
before relying on `getSession()` as a persisted-session check. Avoid logging
tokens and protect device backups and access to the app.

## Security model

- **No secrets in the SDK.** `sdk_sk_...`, OAuth client secrets, the Facebook
  App Secret, Apple private keys, and Vault references never enter the client.
  The `sdk_pk_...` key is public by design.
- **No local JWT validation.** Player tokens are opaque and validated
  server-side. The SDK never parses a JWT nor exchanges JWKS material.
- **Native redirects.** Register the native package or bundle identifier and
  the callback scheme with the OS. Android custom schemes must match the
  registered package. Provider bridge URLs must also be registered with the
  corresponding provider.
- **No WebView authentication.** All hosted flows use Custom Tabs (Android) or
  `ASWebAuthenticationSession` (iOS) — never a web view you own.

## Troubleshooting

| Symptom | Likely cause / fix |
|---------|-------------------|
| `SdkValidationError` with `fieldErrors["appId"]` or `["publicSdkKey"]` | Values do not match the `app_…` / `sdk_pk_…` shapes — check for copy-paste truncation. |
| `SdkValidationError` with `fieldErrors["redirectUri"]` | The redirect URI is not exact-registered (character-for-character) for the current platform, or the scheme is not registered in the manifest / `Info.plist`. |
| `sdk.not_initialized` | `configure` did not complete successfully (or was never called) before another method ran. |
| `client.auth.not_authenticated` | The session expired or was cleared; use `ensureSession(minValidityMs)` before gameplay. |
| `sdk.not_implemented` on a platform method | The method is not supported on that platform in this SDK version. |
| `client.auth.provider_unavailable` from `signInWithGoogle` on Android | Play Services unavailable on the device/emulator, or the SHA-1/package binding of the debug/release build is not registered in the Google console for this app. |
| `client.auth.provider_unavailable` from `signInWithGoogle` on iOS | `googleIosClientId` was not supplied (or is empty) at `configure`; supply the GCP iOS-type client id and the reversed scheme in `Info.plist`. |
| Google fails on the iOS simulator with `access_denied` and `gid_*` diagnostics | Expected — GoogleSignIn's keychain handshake cannot complete on iOS simulators; verify on a physical device. |
| `client.auth.popup_timeout` from GitHub/Facebook/Apple | The redirect scheme is not registered (Android manifest / iOS URL Types), or the sign-in browser was dismissed/blocked; re-register and call again. |
| `client.auth.provider_unavailable` from `signInWithFacebook` | The Facebook provider is disabled in the Publisher console (or bootstrap has no `facebook` entry); enable it and re-run `bootstrap()`. |
| GitHub/Facebook/Apple callback arrives but the flow does not complete on Android | Check that the host passes the callback URL to `auth.handleNewIntent(...)` and that the manifest matches the provider callback path (see [Android project setup](#android-project-setup)). |
| `SdkRateLimitedError` (`150001`) | Rate limit hit; honor `retryAfterSec` before retrying the same request. |
| Dart session is empty after restart | The Dart snapshot is in memory; native persistence and Dart state are distinct. See [Token storage](#token-storage). |
