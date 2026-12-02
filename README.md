# open4id_sdk

Open4ID client sdk for Flutter. Android delegates to the native Java SDK
(`com.open4id:open4id-sdk`); iOS and macOS share the plugin's Swift sources
and delegate to the native Swift SDK (`Open4IDSDK`), resolved through the
plugin's Swift Package Manager manifests. One Dart API for all three
platforms.

For a step-by-step integration walkthrough, see the [User Guide](USER_GUIDE.md).

## Status

**Approved 2026-10-16.** v1 shipped Android-only (iOS was a
`platform_unavailable` stub). **iOS support is implemented** on top of the
`v0.4.0` native tag: same method surface, same wire maps. **macOS support**
(native SDK 1.1.0) shares those Swift sources verbatim — web-session providers
anchor to the key `NSWindow`, Google sign-in uses GoogleSignIn's native
macOS flow, and payments run on StoreKit like iOS. Provides
`signInWithPassword`, `continueAsGuest`, `signInWithGitHub`,
`signInWithFacebook`, `signInWithApple`, and `signInWithGoogle` (interactive
GoogleSignIn picker, supplied by the plugin's `Open4IDSocialClient` —
enable it per app with `configure(googleIosClientId: ...)`). `ensureSession`
maps to `ensureSession(minValidityMs)`.

## Installation

```yaml
dependencies:
  open4id_sdk: ^1.1.0
```

### iOS host requirements

- iOS 16.0+ deployment target.
- Build with **Swift Package Manager** for iOS: enable
  `flutter config --enable-swift-package-manager` and migrate the host
  project (see flutter SPM doc: `flutter run` after `flutter pub get`; the
  plugin resolves `Open4IDSDK` from
  `https://github.com/open4id-community/ios-sdk`, tag `v1.1.0`, via
  `ios/open4id_sdk/Package.swift`). CocoaPods is not supported for the iOS
  side — the podspec intentionally fails fast with the reason.
- Google sign-in works out of the box once you configure it:
  - Pass the GCP **iOS-type** OAuth client id to `configure(googleIosClientId:)`
    (ignored on Android, which binds via package name + SHA-1). Empty/omitted
    keeps the typed `provider_unavailable` behavior on the Google button.
  - Add the reversed client id (`com.googleusercontent.apps.<client-id>`) as
    a URL scheme in the host `Info.plist` (plus your `redirectUri` scheme).
  - The GoogleSignIn-iOS SDK itself is resolved automatically by the plugin's
    Swift Package manifest — no host dependency needed.

### macOS host requirements

- macOS 13.0+ deployment target.
- Build with **Swift Package Manager** for macOS: enable
  `flutter config --enable-swift-package-manager` and migrate the host
  project. The plugin resolves the native `Open4IDSDK` through
  `macos/open4id_sdk/Package.swift` — the same SPM tag as iOS, so the two
  Apple platforms always run the same native client. CocoaPods is not
  supported for the Apple-platform sides — the macOS podspec intentionally
  fails fast with the reason.
- Sandboxed hosts (default for Flutter macOS apps) need in
  `DebugProfile.entitlements` **and** `Release.entitlements`:
  - `com.apple.security.network.client` — every SDK call is an outbound
    HTTPS request and the web-session providers open the default browser.
  - The keychain access group `$(AppIdentifierPrefix)$(CFBundleIdentifier)`
    as the **first** item — required for Keychain-backed session and
    installation-id storage and for Google credentials (GoogleSignIn's
    macOS requirement).
- Add the reversed Google client id (`com.googleusercontent.apps.<client-id>`)
  and your `redirectUri` scheme as URL types in the host `Info.plist`
  (`CFBundleURLTypes`), same list as the iOS side.
- Google sign-in: pass the same GCP **iOS-type** OAuth client id to
  `configure(googleIosClientId:)`. The GoogleSignIn SDK uses the identical
  configuration on macOS — only the presentation differs (the default
  browser, anchored to the app's key window).
- Attestation stays audit-only; the macOS envelope reports
  `platform: "macos"` with `status: "unavailable"`.

Or depend on the local plugin:

```yaml
dependencies:
  open4id_sdk:
    path: ../sdks/flutter/open4id_sdk
```

## API

See `lib/open4id_sdk.dart` and `lib/src/open4id_auth_client.dart`. The Dart
API mirrors `@open4id/sdk` and the Android native SDK:

```dart
import 'package:open4id_sdk/open4id_sdk.dart';

final auth = Open4IDAuthClient();

await auth.configure(
  appId: 'app_...',
  environment: 'development',
  publicSdkKey: 'sdk_pk_...',
  redirectUri: 'com.example.game://open4id/callback',
  packageName: 'com.example.game',
);

final boot = await auth.bootstrap();
final session = await auth.signInWithPassword('player@example.com', 'password');
final user = await auth.getUser();
await auth.refresh();
await auth.signOut();

// App-open analytics (optional, fire-and-forget — resolves on every path):
await auth.appOpen();                       // cold-start ping → opens/devices
final deviceId = await auth.deviceIdentifier(); // native-persisted installation id
```

The installation id is minted and persisted by the native layer (Keychain
on iOS/macOS, SharedPreferences on Android) and forwarded through the
method channel. It is attribution metadata, not a credential: the server
stores only a salted hash, and every payment call rides the same id beside
the session — the money path never depends on it.

### Publisher events (`trackEvent`)

`appOpen()` is automatic tracking. `trackEvent()` is the explicit one: call
it when something the publisher cares about happened, and the Portal's
**Events** tab charts it. Nothing calls it for you, and it never touches the
install/open/MAU numbers.

```dart
await auth.trackEvent('level_completed');            // count
await auth.trackEvent('level_completed', value: 42); // numeric aggregate
await auth.trackingEnabled();                        // true unless opted out
await auth.setTrackingEnabled(false);                // opt out, clears the queue
```

- **Name**: lowercase snake_case, 2–40 characters; `open4id.*` is reserved
  for automatic tracking. No properties in v1 — an optional numeric `value`
  only (`|value| <= 1e9`).
- **Pre-declared keys**: the Events tab is an allow-list — create the
  event in the Portal first. The server silently discards entries whose
  key is not a declared, active event (the batch answers with the
  discarded count in `rejected`); siblings still write.
- **Native contract**: the native SDKs own the queue — batching (20 events
  or 10 s), retry on network/`429`/`5xx` up to five times, 100 events /
  7 days persisted offline, bearer attribution when a session exists. Dart
  only forwards, so behaviour matches the platform SDK exactly (including
  at-least-once counts across retries).
- **Never throws**: an unconfigured client, an invalid name/value, and every
  server error resolve silently.
- **Opting out**: `setTrackingEnabled(false)` clears the native buffered and
  persisted queue and stops sends. It does **not** affect `appOpen()`.

## Payments and entitlements

The plugin bridges both platforms' native built-in stores, so one Dart
surface covers buying, restoring, and entitlement reads:

```dart
// Shop: catalog rows resolved with store prices (Play Billing on Android,
// StoreKit on iOS). Unresolvable rows come back with resolvable == false.
final shop = await auth.store().loadShop();

// Buy: store sheet -> server verification -> acknowledge/consume after
// acceptance. Branch on the outcome.
final outcome = await auth.store().buy('sku_premium');
if (outcome.isVerified) {
  // one_time/subscription: grant from outcome.entitlements
  // consumable: grant from outcome.receipt (transactionRef, quantity)
} else if (outcome.isPending) {
  // ask-to-buy: nothing verified yet; a later restore picks it up
}

// Restore: self-sufficient on both platforms (the native stores register
// themselves as the proof source), so a restart and a reinstall recover
// purchases with no host wiring. A fresh guest is signed in first when the
// application allows guest login.
final restored = await auth.payments().restore();
// restored.verified / rejected / conflict / hasConflict / proofsUnavailable

// "Restore purchases" button: the interactive path syncs the store first
// (iOS AppStore.sync -> sign-in sheet, cancellable 140007; Android connects
// Play explicitly and includes suspended subscriptions), and marks
// storeSynced, so verified == 0 is the honest "owns nothing" answer.
final pressed = await auth.payments().restoreInteractive();
// pressed.storeSynced == true on a completed store sync

// Headless proofs (Unity IAP hosts): forward the purchase token yourself.
await auth.payments().verifyTransaction('sku_premium', purchaseToken);
final receipt = await auth.payments().verifyConsumable('sku_gems', token);
if (receipt.isDelivered) { /* grant receipt.quantity for receipt.transactionRef */ }

// Entitlements: cached snapshot with change listeners.
await auth.entitlements().refresh();
auth.entitlements().has('premium'); // active or grace
auth.entitlements().onChanged((snapshot) { /* re-render the shop */ });

// Ledger receipts (Android only in 0.5.0; iOS answers sdk.not_implemented):
final rows = await auth.payments().purchases();
```

Hosts must declare `com.android.vending.BILLING` in their Android manifest
to sell products; the store is inert without Play services. See
`USER_GUIDE.md` § Payments for the full contract.

## Login dialog (UI widget)

The SDK ships `Open4IDLoginDialog` — a modal dialog that mirrors the native
Android `Open4IDLoginDialog`:

```dart
import 'package:open4id_sdk/open4id_sdk.dart';

// After configure + bootstrap:
showOpen4IDLoginDialog(
  context,
  auth,
  bootstrap,
  locale: 'en', // 'en' (default), 'fr', 'tr', 'ja', 'ko'
  appName: 'My Game',          // optional; falls back to bootstrap.displayName
  listener: (provider) {
    print('signed in via $provider');
  },
);
```

The dialog renders email/password, sign-up ("Create account"), forgot-password,
guest, and social buttons (Google, GitHub, Facebook, Apple) per bootstrap
readiness, in
the same order as the Android SDK (social first, then email/password). The
dialog auto-dismisses on successful sign-in/sign-up/guest. It listens to
`onAuthStateChanged` so it reflects sign-in/sign-out/deletion from any source —
the host app reacts via the `listener` callback rather than in-dialog status
toasts.

## Login view (UI widget)

The SDK ships `Open4IDAuthView` — a full-screen login view that mirrors the
native Android `Open4IDAuthView`:

```dart
import 'package:open4id_sdk/open4id_sdk.dart';

// After configure + bootstrap:
showOpen4IDAuthView(
  context,
  auth,
  bootstrap,
  locale: 'en', // 'en' (default), 'fr', 'tr', 'ja', 'ko'
  appName: 'My Game',
  listener: (provider) {
    print('signed in via $provider');
  },
);
```

The view renders email/password, sign-up ("Create account"), forgot-password
("Send reset link"), guest, link-email ("Link email"), delete-account
("Delete my account"), and social buttons (Google, GitHub, Facebook, Apple) per
bootstrap
readiness. While the bound client holds a session, it renders the signed-in
account view (refresh, sign out, delete account) instead of the login form.
Action buttons (Sign in, Continue as guest, Sign up, Send reset link, Link
email, Delete my account, Refresh, Sign out, Delete account, BACK) render
without icons; only social provider buttons carry brand SVG icons (Google,
GitHub, Facebook, Apple). It listens to `onAuthStateChanged` so it reflects
state
changes from any source.

## Deep-link callback forwarding

### Android

GitHub/Facebook/Apple Custom Tab callbacks return via a deep-link intent
(`?code&state`) on `onNewIntent`. The host app's `MainActivity` should forward
the intent URL to the SDK:

```dart
// In your MainActivity or equivalent:
import 'package:open4id_sdk/open4id_sdk.dart';

final auth = Open4IDAuthClient();

// Forward onNewIntent URL:
await auth.handleNewIntent(intentDataString);
```

### Apple platforms

On iOS and macOS, GitHub/Facebook/Apple callbacks complete inside the SDK's
`ASWebAuthenticationSession`
(the plugin attaches the foreground key window as the presentation anchor:
`UIWindow` on iOS and `NSWindow` on macOS).
Deep-link forwarding is not required for the standard flows; when a callback
URL is forwarded to your app anyway (e.g. an interrupted flow that kept the
system browser alive), pass it to `auth.handleNewIntent(...)` and the same
completion is attempted — the method returns whether a pending transaction
was consumable.

The Flutter plugin (`Open4idSdkPlugin`) implements `ActivityAware` on Android
and forwards `onActivityResult` to `SocialAuthClient.completeGoogleSignIn()`
for the Google account picker result. GitHub/Facebook/Apple callbacks are
handled by the base SDK on both platforms; `handleNewIntent` completes the
parked code slot when a deep link actually reaches the app.

## Platform strategy

- Dart owns the public API and error mapping (`client.auth.*` / `system.*`).
- Android platform side delegates to `sdks/android/open4id-sdk/` (Java,
  version `0.4.0`) via platform channels. GitHub/Facebook/Apple Custom Tabs
  are implemented by the base SDK (`Open4IDAuthClient.openGitHubCustomTab` /
  `signInWithFacebook` / `openAppleCustomTab`); pass the host `Activity` via
  `new Open4IDAuthClient(activity)` or `setHostActivity(activity)`.
- The Flutter plugin (`Open4idSdkPlugin`) implements `ActivityAware` on
  Android and forwards Google sign-in `onActivityResult` results to
  `SocialAuthClient.completeGoogleSignIn()`; host `MainActivity` should also
  forward `onNewIntent` URLs to `auth.handleNewIntent()` for
  GitHub/Facebook/Apple callbacks.
- iOS and macOS platform sides delegate to the native Swift SDK (`Open4IDSDK`
  v1.1.0) via platform channels — the same
  `Open4IDAuthClient` headless surface as Swift apps:
  `bootstrap()` (`platform: "ios"` / `"macos"` binding), `handleCallback`/PKCE,
  single-flight refresh, server-callback receipt, `signOut` with best-effort
  revocation. Social providers:
  - Apple/GitHub/Facebook: SDK-owned `ASWebAuthenticationSession` (plugin
    supplies the foreground key window as the presentation anchor).
  - Google: interactive GoogleSignIn picker implemented by the plugin's
    `Open4IDSocialClient` (subclass of the native client overriding
    `getGoogleAuthorizationCode`) — iOS uses its sheet and macOS uses
    `signIn(withPresentingWindow:)`; both are the Apple analogue of Android
    `SocialAuthClient`. Client id arrives through
    `configure(googleIosClientId:)`; empty keeps the typed
    `provider_unavailable` behavior. Cancel maps to `popup_closed`,
    the interaction budget (120 s) to `popup_timeout`, other GID failures
    to `access_denied` with the `gid_*` diagnostics in `field_errors`.
    Note: iOS simulators cannot complete the Google keychain handshake
    (`gid_code=-2` keychain error); verify on a physical device.
- Attestation stays audit-only on all platforms (Play Integrity stub on
  Android, `unavailable` verdict on iOS/macOS until the attestKey handshake is
  contracted).

## Security boundary

- Never stores `sdk_sk_...`, OAuth secrets, Apple private keys, Vault refs,
  or raw tokens in Dart. Tokens at rest use platform encrypted storage
  (opt-in); memory-only default.
- All errors branch on stable keys, never localized text.
- `play-services-auth` is `compileOnly` in the SDK AAR — the host app must
  add `implementation 'com.google.android.gms:play-services-auth:21.2.0'`
  as a runtime dependency for Google sign-in to work (see both example
  apps' `build.gradle.kts`).

## Verification

```sh
cd sdks/flutter/open4id_sdk
flutter pub get
flutter analyze
flutter test
```

iOS plugin verifier (scratch host app, matches the pass run for v0.4.0 +
iOS support):

```sh
cd /tmp && flutter create --platforms=ios --org com.open4id \
    --project-name open4id_scratch open4id_scratch && cd open4id_scratch
# - add `open4id_sdk: { path: /path/to/sdks/flutter/open4id_sdk }` to pubspec.yaml
# - bump IPHONEOS_DEPLOYMENT_TARGET to 16.0 in ios/Runner.xcodeproj
#   (FlutterGeneratedPluginSwiftPackage raises its SupportedPlatform to the
#    host project's deployment target; 16.0 matches the plugin + native SDK)
flutter pub get
flutter build ios --simulator --no-codesign   # resolves Open4IDSDK via SPM
```

Live smoke on Android emulator + real device: bootstrap, redirect sign-in,
password/guest/social, refresh rotation, revoke, delete. On iOS: password +
guest round-trips and the GitHub/Facebook/Apple web sessions on a real device
(simulator web sheets can be flaky on iOS 27.1 per the native SDK task
records).

All Markdown in English.
