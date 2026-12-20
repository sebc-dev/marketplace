# OAuth wiring and token storage

Below the rules in the skill body: the per-platform configuration `flutter_appauth` needs, the
two-call flow and its constraint, and where each piece of a session belongs.

Sources: the `flutter_appauth` and `flutter_secure_storage` READMEs `[MAINTAINER]` and the OAuth
2.0 / PKCE specifications. **Flutter publishes no official authentication guidance**; the rules
here rest on the OAuth RFCs, the platform security docs, OWASP and the package maintainers.

Package facts dated 2026-12-19/20 (`flutter_appauth` 13.3.0, AppAuth-iOS 3.1.0, AppAuth-Android
0.11.1, `flutter_secure_storage` 11.2.0, `passkeys` 2.24.2) — re-check at each stable.

- [The one-call flow](#the-one-call-flow)
- [Splitting authorize and token](#splitting-authorize-and-token)
- [No client secret](#no-client-secret)
- [Refresh under rotation](#refresh-under-rotation)
- [Redirect URIs](#redirect-uris)
- [Browser session and Auth Tab](#browser-session-and-auth-tab)
- [What to store, and where](#what-to-store-and-where)
- [Secure storage, in detail](#secure-storage-in-detail)
- [Logout is not just deleting the token](#logout-is-not-just-deleting-the-token)
- [Passkeys](#passkeys)

## The one-call flow

`authorizeAndExchangeCode` performs authorization and the token exchange together, and it is the
right default because it manages the PKCE parameters for you:

```dart
final result = await appAuth.authorizeAndExchangeCode(
  AuthorizationTokenRequest(
    clientId,
    redirectUri,
    issuer: 'https://issuer.example.com',
    scopes: ['openid', 'profile', 'offline_access'],
  ),
);
```

`offline_access` (or the provider's equivalent) is what yields a refresh token. Without it the
session dies at the first access-token expiry and no refresh interceptor can save it.

## Splitting authorize and token

If you call `authorize` and then `token` separately — to inspect the code, or to exchange it
server-side — **carry the same `code_verifier` and `nonce` into the exchange** `[MAINTAINER]`:

```dart
final auth = await appAuth.authorize(AuthorizationRequest(clientId, redirectUri, ...));

final token = await appAuth.token(TokenRequest(
  clientId, redirectUri,
  authorizationCode: auth!.authorizationCode,
  codeVerifier: auth.codeVerifier,   // reuse — do not regenerate
  nonce: auth.nonce,                 // reuse — do not regenerate
));
```

Regenerating either fails at exchange time on Android. The failure message points at the token
endpoint rather than at the verifier, which is why this costs more debugging time than it should.

## No client secret

`TokenRequest` (and so `AuthorizationTokenRequest`) in `flutter_appauth` exposes a
`clientSecret` parameter, undocumented in the README — **leave it empty in a public client**.
RFC 8252 §8.5 says requiring a shared secret from a native app is *"NOT RECOMMENDED"*; OAuth 2.1
rev. 18 §8.1 (draft) says *"MUST NOT"* — two strengths, same direction. The rest is normative:
Authorization Code + PKCE (RFC 8252 §6, RFC 9700 §2.1.1), `S256` the only acceptable method, an
external user-agent, never an embedded one (RFC 8252 §8.12).

## Refresh under rotation

RFC 9700 §2.2.2: refresh tokens for public clients *"MUST be sender-constrained or use refresh
token rotation"*. That is an **authorization-server obligation** — verify the AS does it;
nothing is coded in the app for it.

- **DPoP is not available here.** RFC 9449 is absent from `flutter_appauth` 13.3.0, AppAuth-iOS
  3.1.0 and AppAuth-Android 0.11.1, and no request takes custom headers (a DPoP proof is a
  header). With `flutter_appauth`, rotation is the only path.
- **What rotation costs the client.** It detects replay after the fact and revokes the session of
  the legitimate user too (RFC 9700 §4.14.2). A lost refresh response leaves the client holding an
  invalidated token (OAuth 2.1 rev. 18 §4.3.3, draft).
- **The single-flight lock.** AppAuth's native SDKs serialise refreshes per auth state
  (`OIDAuthState.performActionWithFreshTokens…` on iOS, `AuthState` on Android, both
  `synchronized`), but `flutter_appauth.token()` calls the token service **without** that state:
  two concurrent Dart calls become two requests. The lock is written in Dart — the skill body's
  *One refresh, not N*.

The README's refresh call, which is one isolated request:

```dart
final result = await appAuth.token(TokenRequest('<client_id>', '<redirect_url>',
    discoveryUrl: '<discovery_url>',
    refreshToken: '<refresh_token>',
    scopes: ['openid', 'profile', 'email', 'offline_access', 'api']));
```

## Redirect URIs

Configured in the **native** projects, not in Dart, and they must match the provider registration
character for character.

| Platform | Where |
|---|---|
| Android | `manifestPlaceholders` in `android/app/build.gradle` — the `appAuthRedirectScheme` |
| iOS / macOS | A `CFBundleURLTypes` entry in `Info.plist`. HTTPS universal links on iOS ≥ 17.4 require SwiftPM (`flutter_appauth` 13.2.0; CocoaPods stays on AppAuth 3.0.0) and the `webcredentials` Associated Domains entitlement |
| Web | The provider's allow-list; there is no native project to configure |

Custom schemes (`com.example.app:/oauth`) work everywhere; HTTPS app links and universal links
are stronger against scheme hijacking but need domain verification. Pick one and register the
same string in all three places — provider, native config, and the `redirectUri` passed in Dart.

## Browser session and Auth Tab

- **Google recommends migrating to Auth Tab** from standard Custom Tabs; Auth Tab secures only
  the redirect channel back to the app, not the OAuth protocol `[OFFICIAL]`. The Chrome version
  is in disagreement: 137 in the Android and Chrome guides, 132 in the Chrome blog post.
- `flutter_appauth` has no Auth Tab, and AppAuth-Android 0.11.1 dates from 2021-12-22 —
  issue #1159 (*maintenance of this library*) has no maintainer reply. `flutter_appauth` #668: a
  Custom Tab minimised to PiP leaves the authentication hanging.
- `flutter_web_auth_2` 6.x uses Auth Tab **by default** on Android, retries once with a Custom
  Tab, and `preferAuthTabs: false` opts out. It runs the browser session only: PKCE and the code
  exchange stay with the caller (deduced from the README, not checked in code).
- `flutter_appauth` floors since 13.0.0: Flutter 3.44 / Dart 3.12, AGP 9.0.1, iOS 15.0,
  macOS 12.0. Since 13.2.0, `ephemeralAsWebAuthenticationSession` **fails** when the session
  cannot start instead of falling back to `SFSafariViewController`.

## What to store, and where

| Item | Where | Why |
|---|---|---|
| Refresh token | `flutter_secure_storage` — on iOS, choose `accessibility` explicitly (the default is `unlocked`, without `ThisDeviceOnly`) | Long-lived and the highest-value secret in the app |
| Access token | Memory, or secure storage if it must survive a restart | Short-lived by design |
| ID token claims | Memory | Derived data; re-obtainable |
| "Has onboarded", theme, last tab | `SharedPreferencesAsync` | Not secrets |

Nothing about a session belongs in `SharedPreferences`: it is not encrypted, and the key-value
section of the skill body says so for the same reason.

> **[NOT DOCUMENTED] — do not assert either way.** As of 2026-12-20, no Apple page documents what
> happens to iOS Keychain items when the app is uninstalled: do not state that a stored token is
> removed with the app, nor that it survives a reinstall, and do not treat a behaviour observed on
> one device as a guarantee.

An app that must start clean after a reinstall purges its own items on first launch, keyed on a
flag stored outside the Keychain (`shared_preferences`, removed with the app) — the community
workaround of `flutter_secure_storage` #897, closed `not_planned`.

Session state — is the user logged in — is a Repository concern that `flutter-architecture`
already owns. This layer supplies the tokens; it does not decide what the app shows while they
are absent.

## Secure storage, in detail

**Upgrading to 11.** `flutter_secure_storage` 11.0.0 removed
`KeyCipherAlgorithm.RSA_ECB_PKCS1Padding`, `StorageCipherAlgorithm.AES_CBC_PKCS7Padding`,
`encryptedSharedPreferences`, and `sharedPreferencesName` (→ `storageNamespace`); data written
with them is unusable after a direct upgrade. Go through 10.x first — 10.3.4 is the last 10.x as
of 2026-12-19, the two lines being published in parallel. `minSdk` 24; `compileSdk` follows
Flutter's since 11.1.0. `checkUpgradeStatus()` (11.1.0) reports data lost on a direct major
upgrade; `requireBiometricsPerOperation` arrived in 11.2.0.

**Android auto-backup** can make a restored store fail with `InvalidKeyException: Failed to
unwrap key` (README) — exclude this storage from backups.

**The biometric path, as the 11.2.0 release code does it** (read at the release commit, not
executed):

- *Android* — the key is generated with `setUserAuthenticationRequired(true)`,
  `setUserAuthenticationParameters(0, AUTH_BIOMETRIC_STRONG | …)` (API 30+) and
  `setInvalidatedByBiometricEnrollment(true)`, and `BiometricPrompt` receives a
  `CryptoObject(cipher)`. Three defaults of `AndroidOptions.biometric` undo part of that:

  | Default | Effect | Change to |
  |---|---|---|
  | `enforceBiometrics = false` | On a device with no lock screen, the key is generated **without** authentication; one `Log.w` is the only signal | `true` |
  | `requireBiometricsPerOperation = false` | The cipher is unlocked once per process, then cached | `true` |
  | `biometricType = biometricOrDeviceCredential` | The device passcode is enough | `strongBiometricOnly` if biometrics are the requirement |

  Open issues on 11.2.0: #1303 — `requireBiometricsPerOperation` ignored after a cipher migration
  (fix PR #1309 not merged); #1298 — a transient Keystore error loses all data.
- *Darwin* — default accessibility `kSecAttrAccessibleWhenUnlocked` (Dart
  `KeychainAccessibility.unlocked`), no `ThisDeviceOnly`, no access control. Biometry exists only
  through `accessControlFlags` (`userPresence`, `biometryAny`, `biometryCurrentSet` — the last one
  absent from the README, present in the code). Invalidation on a new enrolment is explicit on
  iOS (`biometryCurrentSet`), default on Android. `useSecureEnclave` without flags imposes
  `userPresence`.

A key with a validity period cannot take a `CryptoObject` (Android `BiometricPrompt` docs).

## Logout is not just deleting the token

Deleting local tokens ends the session on the device and nowhere else. A complete logout also
revokes the refresh token at the provider's revocation endpoint, so a copy extracted from the
device stops working. Providers vary on whether the end-session endpoint clears the browser
session too — a user who logs out and back in without being asked for credentials is seeing the
system browser's cookie, not a bug in your code.

`flutter_appauth` 13.3.0 has **no revocation API** (only `endSession`), so the RFC 7009 call is
hand-written:

- `POST` to the revocation endpoint, `application/x-www-form-urlencoded`; the client **must**
  verify the URL is HTTPS. `token` is required, `token_type_hint` optional; a public client
  identifies itself by `client_id` (§5).
- **200** means revoked — also for an invalid token; ignore the body. `unsupported_token_type`:
  the server does not revoke that token type. **503**: the token still exists — retry later,
  honouring `Retry-After`.
- Revoking a refresh token *"SHOULD also invalidate all access tokens based on the same
  authorization grant"* — a server SHOULD, not a MUST.
- Order: revoke → `endSession` → clear local storage. `[NOT ESTABLISHED]` — a recommendation
  with no source.
- `preferEphemeralSession` must have the same value at sign-in and at `endSession`, or a browser
  session stays active `[MAINTAINER]`.

## Passkeys

- No passkeys package is published by flutter.dev, Google or Apple (`flutter/flutter` #186312
  open).
- `passkeys` 2.24.2 (vendor: Corbado) works with your own relying-party server and covers
  Android, iOS, macOS, web and Windows — **not Linux**; Dart 3.11 / Flutter 3.41. Vendor-maintained
  — weigh that before adopting. `corbado_auth` is discontinued in favour of `passkeys`.
- On Android, `google_sign_in_android` 7.0.0 runs on Credential Manager.
- Apple requires an associated domain with the `webcredentials` service type, or the request
  errors.
- WebAuthn Level 3 became a W3C Recommendation on 2026-08-25.
