# flutter_sdk_minimal

Minimal Flutter example using the `open4id_sdk` headless Dart API only (no SDK-provided UI widgets).
Mirrors the native `sdks/android/sample/` (`android-sdk-minimal`) example: editable config,
bootstrap, Google/GitHub/Apple social sign-in, email/password sign-in, guest, session management
(refresh, get user, sign out, delete account), locale switching, and `onAuthStateChanged` events.

Uses `open4id_sdk` `^1.1.2` from pub.dev (Android, iOS, and macOS). Android
delegates to `sdks/android/open4id-sdk/` (Java 1.1.2) via platform channels;
iOS and macOS delegate to the native Swift SDK (Open4IDSDK 1.1.1) through
Swift Package Manager.

## Prerequisites

1. An Open4ID application with a development environment, a public SDK
   key (`sdk_pk_...`), and email/password + guest login enabled
   (Publisher Portal → Applications → Authentication). The form comes
   prefilled with the dev `Login Show Case` values.
2. No dashboard changes needed: this example shares the package
   (`com.open4id.example.android`) and redirect URI
   (`com.open4id.example.android://open4id/callback`) already
   registered for the SDK sample app.
3. An Android device/emulator with Play Services and a signed-in Google
   account for the Google flow.
4. For macOS: macOS 13.0+, Xcode, and Swift Package Manager enabled with
   `flutter config --enable-swift-package-manager`. The checked-in macOS
   runner includes the URL schemes, outbound-network entitlement, and
   Keychain access group required by the SDK.

## Run

```sh
cd examples/flutter-sdk-minimal
flutter pub get
flutter build apk --debug   # or flutter run
flutter install             # installs the debug APK
```

> The example pins `open4id_sdk: ^1.1.2`, including macOS support. On Android, hosts must
> declare `com.android.vending.BILLING` in their manifest to sell products.

## Features

| Feature | Description |
|---------|-------------|
| **Config** | Editable app ID, environment, public key, endpoint, redirect URI, package name, portal origin |
| **Bootstrap** | Loads OAuth discovery + provider readiness from the dev Core API (auto-loads on launch) |
| **App-open analytics** | One fire-and-forget `appOpen()` cold-start ping per launch (never fails, never blocks) feeds the dashboard's opens/devices with the locally minted installation id |
| **Google sign-in** | Interactive `GoogleSignInIntent` account picker (always returns a fresh server auth code) |
| **GitHub sign-in** | Custom Tab + deep-link callback via Portal bridge |
| **Apple sign-in** | Custom Tab with `form_post` + deep-link callback via Portal bridge |
| **Email/password sign-in** | Direct headless sign-in |
| **Guest sign-in** | Guest profile/session |
| **Session** | Refresh, get user, sign out, delete account |
| **Auth state events** | `onAuthStateChanged` listener reacts to any sign-in/sign-out/refresh/deletion |
| **Payments** | Built-in store on both platforms (Play Billing / StoreKit): load shop with prices, buy through the real store sheet (verify + acknowledge/consume inside the SDK), interactive restore for the **Restore purchases** button (`restoreInteractive()`, the startup restore stays passive), ledger purchases (Android), entitlement snapshot with change events |
| **Locale** | English / French / Turkish / Japanese / Korean switching |

## Social sign-in registration

Google/GitHub/Apple bridges need their own registration (provider consoles plus
the per-app Portal bridge URLs) — email and guest work with the dev
registration above.

- **GitHub / Apple** — implemented by the base SDK
  (`Open4IDAuthClient.openGitHubCustomTab` / `openAppleCustomTab`, plus
  `Open4IDAuthClient.completeDeepLink`). Pass the host `Activity` to the
  client (`new Open4IDAuthClient(activity)` or `setHostActivity(activity)`)
  and forward the deep-link intent URL to
  `auth.handleNewIntent(...)` so the SDK completes the callback.
- **Google** — the Flutter plugin's `SocialAuthClient`
  (`sdks/flutter/open4id_sdk/android/.../SocialAuthClient.java`) overrides
  the SDK's `getGoogleAuthorizationCode` seam with the interactive
  `GoogleSignInIntent` account picker (fixes the silent empty-code issue from
  the SDK default `AuthorizationClient` flow). Requires
  `play-services-auth` as a runtime dependency in the host app.

The host app's `AndroidManifest.xml` registers the deep-link intent filter for
`com.open4id.example.android://open4id/callback`, and
`MainActivity.kt` forwards `onActivityResult` (Google picker result) and
`onNewIntent` (GitHub/Apple deep links) to the SDK.

## Auth state events

The app registers `client.onAuthStateChanged(...)` so it can react to any auth
state change (sign-in, sign-out, refresh, deletion) from any source — headless
calls or social flows.

## Runtime dependency note

The Flutter SDK declares `play-services-auth` as `compileOnly` (so it never
forces the dependency on host apps). This example adds it as
`implementation 'com.google.android.gms:play-services-auth:21.2.0'` in its
`android/app/build.gradle.kts` — required for Google sign-in to work.

## Notes

- All Android examples use different package IDs so they can coexist on the
  device:
  - `sdks/android/sample/` → `com.open4id.example.android`
  - `examples/android-sdk-minimal/` → `com.open4id.example.android`
  - `examples/android-sdk-minimal-ui/` → `com.open4id.example.android`
  - `examples/flutter-sdk-minimal-ui/` → `com.open4id.example.android`
- The native `android-sdk-minimal/` and `android-sdk-minimal-ui/` share the
  same package ID (`com.open4id.example.android`) — install and test one at a
  time.
- Sessions live in SDK instance memory only and vanish on process death; pass
  a `SessionStore` to `Open4IDAuthClient(storage)` to persist.
- iOS and macOS use the shared Apple plugin sources. Google sign-in needs a
  physical iOS device for iOS testing; macOS presents Google's browser flow
  from the app window.

## Project structure

```
examples/flutter-sdk-minimal/
├── lib/main.dart                    # Flutter UI + headless SDK integration
├── android/
│   ├── app/src/main/AndroidManifest.xml   # deep-link intent filter
│   └── app/src/main/kotlin/.../MainActivity.kt  # forwards activity results/deep links
├── macos/                            # macOS 13+ runner, URL schemes, entitlements
└── pubspec.yaml                     # depends on open4id_sdk ^1.1.2 (from pub.dev)

sdks/flutter/open4id_sdk/
├── lib/open4id_sdk.dart             # public Dart API
├── lib/src/open4id_auth_client.dart # Open4IDAuthClient (headless client)
├── lib/src/auth_types.dart          # AuthSession, UserInfo, Bootstrap, etc.
├── lib/src/auth_errors.dart         # typed SDK errors
├── lib/src/attestation.dart         # Play Integrity / App Attest verdict
├── lib/src/platform_channel.dart    # method/event channels to native
├── lib/src/storage.dart             # SessionStore abstraction
└── android/
    ├── build.gradle                 # com.open4id:open4id-sdk:1.1.2 from Maven Central
    └── src/main/java/com/open4id/sdk/flutter/
        ├── Open4idSdkPlugin.java    # delegates to native Open4IDAuthClient
        └── SocialAuthClient.java    # interactive Google sign-in seam only
```
