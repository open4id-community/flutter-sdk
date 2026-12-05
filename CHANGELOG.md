# Changelog

## 1.1.2 (2026-12-05)

- **Android native SDK 1.1.2 required** (`com.open4id:open4id-sdk:1.1.2`):
  the publisher `server_callback` receipt is now header-free, matching iOS
  and JavaScript. Core API requests still send
  `X-Open4ID-SDK-Version`/`X-Open4ID-Api-Version`. iOS and macOS stay on the
  native Swift SDK 1.1.1. No Dart API change.

## 1.1.1 (2026-12-05)

- **Native SDK 1.1.1 required** (`com.open4id:open4id-sdk:1.1.1` on Android,
  `open4id-community/ios-sdk` `from: "1.1.1"` on iOS and macOS): the native
  releases send the installation id on `bootstrap()` (so the dashboard counts
  installs without an app-open ping) and stamp
  `X-Open4ID-SDK-Version`/`X-Open4ID-Api-Version` on Core API requests. No
  Dart API change — the plugin forwards to the natives.

## 1.1.0 (2026-12-02)

- **Native SDK 1.1.0 required** (`com.open4id:open4id-sdk:1.1.0` on Android,
  `open4id-community/ios-sdk` `from: "1.1.0"` on iOS and macOS): the native
  releases add `fr`, `tr`, `ja`, and `ko` UI message tables next to `en`
  (default) and the undocumented `vi`. The Flutter views forward `locale`
  unchanged, so hosts get the new languages through
  `Open4IDAuthView(locale: 'fr')` / `Open4IDLoginDialog(locale: 'fr')` once
  the plugin resolves the 1.1.0 natives; no Dart API change.

## 1.0.9 (2026-11-30)

- Allow custom-scheme app redirect URIs in production, matching the native
  iOS and Android SDKs. HTTP redirects remain limited to localhost in
  development and sandbox.

## 1.0.8 (2026-11-29)

- **Android native SDK 1.0.3 required** (`com.open4id:open4id-sdk:1.0.3`):
  the native 1.0.2 artifact shipped reversed Play Billing purchase-state
  constants, so a completed Play purchase was reported as `pending` and never
  sent to Core API for verification. The plugin's Android payments surface
  runs on the built-in store, so every Flutter Android host is affected until
  it resolves 1.0.3. iOS/macOS native pin (`1.0.3`) is unchanged.

## 1.0.7 (2026-11-28)

- Validate both Flutter examples on macOS before release: the headless and UI
  apps build and launch successfully.
- Fix the macOS Google Sign-In invocation and the platform-specific Flutter
  registrar messenger API so the Swift plugin compiles on macOS.

## 1.0.6 (2026-11-28)

- Require the published Open4ID iOS/macOS SDK 1.0.3, which provides the
  native direct PayPal checkout and license APIs used by the Flutter bridge.

## 1.0.5 (2026-11-28)

- Fix macOS Swift Package Manager builds: import `FlutterMacOS` on macOS and
  remove the iOS-only `FlutterFramework` package dependency from the macOS
  plugin manifest.

## 1.0.4 (2026-11-28)

- Correct the 1.0.3 release metadata after publication. The macOS support,
  Apple-platform Swift sources, and native SDK 1.0.2 pins remain unchanged.

## 1.0.3 (2026-11-28)

- **macOS support**: the plugin declares a `macos` platform (macOS 13+,
  Swift Package Manager manifest at `macos/open4id_sdk/Package.swift`) and
  the Apple plugin sources are shared verbatim between iOS and macOS —
  one Dart API, one native client, no behavior drift. Web-session flows
  (GitHub/Facebook/Apple) anchor to the key `NSWindow`; Google sign-in uses
  GoogleSignIn's native `signIn(withPresentingWindow:)` from the same
  `googleIosClientId` configuration seam as iOS; payments run on StoreKit
  like iOS. Hosts must enable SPM for the macOS project and, for a
  sandboxed app, add `com.apple.security.network.client` and put
  `$(AppIdentifierPrefix)$(CFBundleIdentifier)` first in the keychain
  access group (Keychain-backed session/device-id storage and Google
  credentials). CocoaPods stays unsupported on the Apple sides — the
  macOS podspec fails fast with the reason, like the iOS one.
- **Publisher events**: `trackEvent(name, value: …)` posts `client/events`,
  the explicit counterpart of the automatic `appOpen()` ping — nothing calls
  it for you and it never touches the install/open/MAU numbers. The native
  SDK owns the queue (batching of 20 events or 10 s, retry on
  network/`429`/`5xx` up to five times, 100 events / 7 days persisted
  offline, attribution to the signed-in player), `trackEvent` never throws,
  and an invalid name/value is dropped natively. `setTrackingEnabled(false)`
  clears the buffered and persisted queue and stops sends; `trackingEnabled()`
  reports the native state. `appOpen()` is unaffected by the switch.
  Numbers are at-least-once: a retry can inflate counts.
- **Native SDK 1.0.2 required** (`com.open4id:open4id-sdk:1.0.2` on Android,
  `open4id-community/ios-sdk` `from: "1.0.2"` on iOS and macOS) — the
  `trackEvent` surface lands there first.

## 1.0.2 (2026-11-15)

- **Typed store sign-in cancellation**: `SdkStoreSignInCancelledError`
  (`140007`, `client.payment.store_sign_in_cancelled`) joins the Dart error
  hierarchy. Dismissing the App Store sheet raised by `restoreInteractive()`
  surfaced as a generic `SdkInternalError`, so a host could not tell "the
  player changed their mind" from a real failure. Nothing is submitted to the
  ledger on that path — treat it as a normal outcome of the Restore button.
- Library docs now name the shipped native versions (1.0.0), and the error
  table documents `140007`.

## 1.0.1 (2026-11-15)

- **Docs-only patch.** The 1.0.0 archive was cut while the installation
  snippet in `README.md` and `USER_GUIDE.md` still said `open4id_sdk: ^0.4.0`;
  both now say `^1.0.0`. No code, API, or behavior change — 1.0.0 remains
  valid to use, this just fixes what the package page tells you to install.

## 1.0.0 (2026-11-15)

- **Interactive restore** (`restoreInteractive()` on `payments()`, iOS and
  Android): the call behind a "Restore purchases" button. On iOS it runs
  `AppStore.sync()` first, so a signed-out App Store account gets the store
  sign-in sheet; a cancelled sheet throws `SdkStoreSignInCancelledError`
  (`140007`). On Android it connects the Play client explicitly and widens
  the query to suspended subscriptions (grace period or on hold); Play has no
  sign-in sheet and no cancellable step, so a failed connection stays the
  retryable `SdkStoreUnavailableError` (`160003`) and no ledger request is
  made. The passive `restore()` is unchanged and still drives the startup
  restore.
- **`RestoreResult.storeSynced`**: true only when the store sync completed
  before the proofs were read. `verified == 0` on a synced result is the
  honest "this store account owns none of our products" answer; on the
  passive paths a zero count still means "the store reported nothing".
- **App-open analytics**: `appOpen()` (fire-and-forget cold-start ping that
  never fails the caller) and `deviceIdentifier()` (the installation id the
  native SDKs mint and persist locally). The id rides every payment call as
  `device_id`/`device_platform`; Core API stores only a salted hash.
- **Native platforms at 1.0.0**: Android binds
  `com.open4id:open4id-sdk:1.0.0`; iOS resolves Open4IDSDK `1.0.0` through
  Swift Package Manager. Both bring the native 1.0.0 behavior — wallet-safe
  stale-token rotation on the player calls, and device attribution on the
  payment path — through the existing channels with no other Dart API
  changes.

## 0.6.0 (2026-11-13)

- **Guest button visibility split** (parity with the native SDKs): the
  bootstrap `login` readiness gains `guestButtonVisible` (wire
  `guest_button_visible`), while `guestEnabled` remains the server
  capability that gates guest sign-in and guest-bound payments. The
  Flutter login view now renders "Continue as guest" only when the
  capability exists **and** the button is visible — previously the button
  always rendered, even with guest login disabled. The flag defaults to
  `guest_enabled` when the wire omits it, so older Core API responses
  behave exactly as before. Anonymous checkout is `guest_enabled: true`
  with `guest_button_visible: false`.
- **Native platform upgrades**: Android now binds
  `com.open4id:open4id-sdk:0.8.0` (unified event surface,
  `subscriptionState`, one-call `start()`, purchase-identity preflight
  before the Play sheet) and iOS resolves Open4IDSDK `0.8.8` through SPM
  (one event surface, `subscriptionState(productId:)`, `start()`, the
  same preflight before the StoreKit sheet). Both arrive through the
  existing channels with no Dart API changes.

## 0.5.0

- **Payments and entitlements**: new `client.payments()`,
  `client.entitlements()`, and `client.store()` — one symmetric surface over
  both platforms' native built-in stores:
  - `store().loadShop()` returns the platform's catalog rows resolved with
    store prices (Play Billing on Android, StoreKit on iOS); rows the store
    cannot resolve come back with `resolvable: false`.
  - `store().buy(productId)` opens the real store sheet, verifies the
    purchase through Core API, and acknowledges (or consumes a consumable)
    only after the server accepted the proof. The `PurchaseOutcome` is the
    single value to branch on: `verified` (grant from `entitlements` or
    `receipt`), `pending` (ask-to-buy; a later restore picks it up),
    `cancelled`.
  - `payments().restore()` is self-sufficient — the native stores register
    themselves as the proof source — so the same call recovers purchases
    after a restart (stored session) and after a reinstall (fresh guest;
    the store proof moves the anonymous binding).
  - `payments().verifyTransaction` / `verifyConsumable` keep the headless
    proof path (Unity IAP hosts): forward the Play purchase token (Android)
    or the StoreKit 2 JWS (iOS).
  - `payments().purchases()` reads the player's ledger receipts
    (consumable deliveries and refunds, including partial ones). Android
    only in 0.5.0 — the iOS SDK has no ledger read yet and answers
    `sdk.not_implemented`.
  - `entitlements().refresh()` / `current()` / `has()` / `list()` plus
    change events for any source (verify, restore, refresh, sign-in,
    sign-out).
- New typed errors: `SdkStoreUnavailableError` (160003, retryable) and
  `SdkConflictError` (140006, `client.payment.owned_by_another_account`).
- Android native SDK pin 0.4.0 → **0.6.0** (first release carrying the
  built-in Play Billing store; Play Billing 9.1.0 ships inside the SDK, so
  hosts only declare `com.android.vending.BILLING`); iOS native SDK pin is
  **0.6.0** (built-in StoreKit store).
- Flutter examples gained a payments screen exercising shop → buy →
  restore → entitlements.

## 0.4.0

- **Facebook Sign-In**: new `signInWithFacebook({callbackUri})` on
  `Open4IDAuthClient`, plus a "Sign in with Facebook" row in both
  `Open4IDAuthView` and `Open4IDLoginDialog` (rendered between GitHub and
  Apple, matching the JS element and the native SDKs). Android delegates to
  `Open4IDAuthClient.signInWithFacebook` (Custom Tab) and iOS to
  `signInWithFacebook(callbackUri:)` (`ASWebAuthenticationSession`): the
  native SDK opens the Facebook OAuth dialog (`v26.0`, `scope=email`) bound
  to the game callback URI — default the per-app Portal bridge
  `<portalOrigin>/facebook-callback/<bundleId|package>` for custom-scheme
  redirects, the origin-derived `facebook-callback` page for web redirects,
  and an explicit `callbackUri` override wins — then posts `facebook_code` +
  `facebook_redirect_uri` to `POST /client/player_facebook_authorize`.
  Requires the provider enabled in bootstrap (`LoginReadiness.facebook`);
  cancelled/denied/timed-out sessions fail like the GitHub flow.
- **Native dependency bump**: Android now wraps
  `com.open4id:open4id-sdk:0.4.0` (Maven Central) and iOS resolves the
  `v0.4.0` tag of `https://github.com/open4id-community/ios-sdk` (the
  Facebook release on both platforms). Plugin version and podspec move to
  0.4.0 in lockstep.
- **Provider marks**: the GitHub and Apple SVGs now use the web app's
  artwork (`apps/app.open4id.com/public/icons/github.svg` / `apple.svg`, the
  same paths the iOS `ProviderMark` draws) instead of the clipped inline
  glyphs: GitHub renders the correct round octocat and Apple's `viewBox`
  no longer cuts off the leaf.
- **Provider row alignment**: the social rows in `Open4IDAuthView` and
  `Open4IDLoginDialog` now render the icon + label group at the widest
  row's width, centered on the button, so every provider mark shares one
  column instead of drifting with each label's length (the native SDKs'
  `alignProviderGroups` behavior). Apple's mark is scaled 1.2× (its glyph is
  narrower than the round Google/GitHub/Facebook marks, so it read small at
  the shared canvas, exactly as the web element compensates with
  `transform: scale(1.2)`) and nudged up 2 px to sit on the label's optical
  center, matching the iOS SDK.
- **Bootstrap model**: `LoginReadiness.facebook` (a `ProviderRef`) is parsed
  from the `login.facebook` wire key, mirroring the native SDKs; callers
  constructing `LoginReadiness` directly must supply it.
- Docs: provider lists, callback forwarding, and platform notes now cover
  Facebook on both platforms.

## 0.3.4

- iOS platform side of the plugin implemented: `Open4idSdkPlugin.swift`
  delegates every platform-channel method to the native Swift SDK
  (`Open4IDSDK.Open4IDAuthClient`), returning the same snake_case wire maps
  as the Android plugin. Supported: configure/bootstrap, the complete auth
  flow set, password, guest, social, refresh, sign-out, delete.
- Error bridge: stable keys (`client.auth.*` / `system.*` / `sdk.*`) in both
  `code`/`message` and the structured `details` (`error_code`,
  `field_errors`, `retry_after_sec`), so the Dart mapper's typed classes
  match native counterparts on both branches.
- Social providers: GitHub/Apple `ASWebAuthenticationSession` supplied via
  the plugin's presentation anchor (foreground key window); Google uses an
  interactive GoogleSignIn-iOS picker (`Open4IDSocialClient`, the iOS
  analogue of the Android `SocialAuthClient`), configured through
  `configure(googleIosClientId:)` and verified on a physical device. Google
  stays `provider_unavailable` when no iOS client id is configured. iOS
  deep-link completion added to `handleNewIntent` for interrupted callbacks.
- Packaging: iOS plugin now ships as a Swift Package
  (`ios/open4id_sdk/Package.swift`, min iOS 16.0) with a remote dependency
  on `https://github.com/open4id-community/ios-sdk` (v0.3.3). CocoaPods
  consumers get a fail-fast message in `open4id_sdk.podspec` pointing at
  the SPM path; CocoaPods remains unsupported for the iOS side because a
  podspec cannot consume a SwiftPM artifact.
- Distribution: the native dependency's SPM host
  (`https://github.com/open4id-community/ios-sdk`, tag `v0.3.3`) is live as
  of 2026-10-20 — a binary-target manifest serves the prebuilt
  `Open4IDSDK.xcframework` (checksum-verified), so `flutter build ios`
  resolves the native SDK out of the box; Swift sources stay private.
- Attestation: audit-only envelope (`status: unavailable`, iOS platform)
  until the App Attest challenge handshake is contracted; never blocks
  bootstrap or auth flows.

## 0.3.3

- GitHub / Apple Custom Tab flows moved from the Flutter plugin's
  `SocialAuthClient` into the base Android SDK
  (`Open4IDAuthClient.openGitHubCustomTab` / `openAppleCustomTab` plus
  `Open4IDAuthClient.completeDeepLink`). `SocialAuthClient` now only
  overrides the Google `getGoogleAuthorizationCode` seam (interactive
  `GoogleSignInIntent` picker; still requires `play-services-auth`).
- Flutter plugin's `android/build.gradle` no longer depends directly on
  `androidx.browser:browser` (Custom Tabs come transitively from
  `open4id-sdk`).

## 0.3.2

- Initial Flutter plugin release (Android v1, iOS stub).
- Headless Dart API mirroring `@open4id/sdk` and the Android native SDK.
- Platform channels: Dart → Android native SDK (`com.open4id.sdk`).
- iOS stub returns `platform_unavailable` for every method.
- Memory-only session storage; opt-in encrypted storage adapter.
- Play Integrity attestation (audit-only).
- Two examples: `flutter-sdk-minimal` (headless only) and
  `flutter-sdk-minimal-ui` (game-built UI).
- Brand SVG icons (Google, GitHub, Apple) replace Material `IconData` in the
  login dialog and login view (`Icons.apple` did not exist).
- Login dialog restructured to mirror native Android `Open4IDLoginDialog`:
  social buttons first, then "or continue with email", then email/password
  form; white rounded-card `Dialog` with no title bar; auto-dismisses on
  successful sign-in/sign-up/guest.
- Login view and dialog action buttons (Sign in, Continue as guest, Sign up,
  Send reset link, Link email, Delete my account, Refresh, Sign out, Delete
  account, BACK) render without icons; only social buttons carry brand icons.
- All social icons standardized to `24×24` dp for vertical alignment.
- Text aligned to Android SDK: "Create account" (not "Sign up"),
  "Send reset link" (not "Send reset email").
- `Open4IDAuthClient` gains `handleNewIntent(String)` for forwarding
  `onNewIntent` deep-link URLs (GitHub/Apple callbacks).
- Flutter plugin (`Open4idSdkPlugin`) implements `ActivityAware` and forwards
  `onActivityResult` to `SocialAuthClient.completeGoogleSignIn()`.
- Both `flutter-sdk-minimal` and `flutter-sdk-minimal-ui` examples register
  `client.onAuthStateChanged(...)` for global auth-state reactions.
- Removed raw internal status strings ("account deleted", "google signed in",
  "sign in failed: $e", etc.) from both `Open4IDAuthView` and `Open4IDLoginDialog`
  UI widgets — these are not user-facing messages and should not appear in
  production UI. Host apps react via the `listener` callback instead.
- `play-services-auth:21.2.0` added as `implementation` runtime dependency
  in both example apps (SDK declares it `compileOnly`).
- Android native SDK resolved from Maven Central (`com.open4id:open4id-sdk:0.3.3`)
  instead of a local AAR file — both the Flutter SDK (`api`) and the example
  apps (transitive) no longer reference `sdks/android/open4id-sdk/build/outputs/aar/`.

All Markdown in English.
