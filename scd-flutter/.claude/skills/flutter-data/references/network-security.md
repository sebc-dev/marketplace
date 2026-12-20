# Network security — trust stores and pinning for `dart:io`

Whether and how to pin a Flutter app's traffic, and what `dart:io` does with the platform trust
stores. It does not carry app attestation, integrity checks or root detection (skill
`flutter-build-release`).

Facts dated 2026-12-20, read in code at Dart 3.14.3 and the Flutter 3.50.3 engine — re-check at
each stable.

## What `dart:io` trusts

- **Android** — BoringSSL verifies alone against a directory of roots:
  `/apex/com.android.conscrypt/cacerts` when it exists (Android 14+, since Dart 3.13.7), else
  `/system/etc/security/cacerts`. No per-domain configuration is read. **User-installed CAs and
  user-disabled CAs are not honoured**: `dart-lang/sdk#50435` (P3, open — the Dart maintainer, of `cupertino_http` and
  `cronet_http`: *"it should be possible to use those packages to with user-installed
  certificates"*), `#48056` (disabled CAs trusted, open). `#65293`, opened 2026-12-18 without
  reply, reports user CAs no longer trusted after Flutter 3.47.8 — the reporter has not isolated
  the cause.
- **iOS / macOS** — BoringSSL handshake, chain evaluated by `SecTrust` with a standard SSL
  policy; `SecTrustSetAnchorCertificatesOnly` when built-in roots are disabled. The iOS engine
  forces `may_insecurely_connect_to_all_domains = true` and an empty `domain_network_policy` —
  the only host-to-`dart:io` channel, and it concerns cleartext only. Apple attaches ATS to the
  URL Loading System (`URLSession`), which `dart:io` does not use.
- **Consequence**: a NSC `pin-set` or an `NSPinnedDomains` entry does not bind `HttpClient`.
  Certain on Android; on iOS a strong deduction, tested by no public source `[NOT ESTABLISHED]`.

Symptom: a request that works on a home network and fails only behind a corporate CA or proxy —
Dart is not proxy-aware and ignores certificates installed on the system (OWASP
MASTG-TECH-0109).

## Pinning `dart:io`

By anchors only:

```dart
final context = SecurityContext(withTrustedRoots: false);
context.setTrustedCertificatesBytes(cert); // one call per trusted anchor
final client = IOClient(HttpClient(context: context));
```

- **No SPKI (public-key) pinning** in `SecurityContext` — `dart-lang/sdk#35981`, open since 2019.
- `dart:io` does not exist on web; neither does `SecurityContext`.
- Or a platform client — `cronet_http`, `cupertino_http`, the path the Dart maintainer points to
  for platform trust. That they apply NSC / `NSPinnedDomains` is plausible (Cronet, `URLSession`)
  and **not sourced**.

## Whether to pin — the positions disagree

Juxtaposed, not resolved:

| Source | Position |
|---|---|
| Android `security-ssl` | *"not recommended for Android apps"* (a CA change breaks the app until updated); if done, several backup pins and a short expiration |
| Android `security-tips` | *"For an extra layer of security, you can consider implementing certificate pinning"* |
| Apple, *Identity Pinning* | *"In most cases, pinning is not necessary and should be avoided"*; pin CA public keys, not servers |
| OWASP MASWE-0028 / MASVS-NETWORK-2 | Pin a public key with backup pins; expected at profile **L2** (health and finance apps) and EUDIW, not L1; *"not foolproof"* |

Tension on top: MASWE-0028 says *"Prefer Platform-Provided Solutions"* (NSC, ATS), while Flutter
goes through its own `HttpClient` on BoringSSL (MASTG-KNOW-0015) — the platform solution does
not reach Dart traffic.

The question to ask the project before pinning: **does this app claim MAS-L2?**

## Android 17

Pinning no longer applies to localhost, and Certificate Transparency becomes the default
`[VERIFY per version]` — read through a third-party blog and a page whose lines were not
extracted; no effect on `dart:io` traffic either way.
