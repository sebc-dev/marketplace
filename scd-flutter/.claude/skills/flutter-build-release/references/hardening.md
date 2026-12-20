# Hardening a release — integrity, attestation, resistance to analysis

What makes a release harder to analyse or tamper with, and how to check integrity on the
server. It does not carry certificate pinning or secret storage — both are `flutter-data`'s.
Flutter's own docs are silent here; what follows comes from Android, Apple, OWASP and the
package maintainers.

Facts dated 2026-12-19/20 (Flutter 3.50.3, Dart 3.14.3) — package versions and quotas are the
most perishable: re-check before quoting one.

- [Decide whether it applies](#decide-whether-it-applies)
- [Obfuscation limits](#obfuscation-limits)
- [Security advisories](#security-advisories)
- [Root and jailbreak detection](#root-and-jailbreak-detection)
- [Play Integrity](#play-integrity)
- [App Attest](#app-attest)
- [Firebase App Check](#firebase-app-check)
- [RASP packages](#rasp-packages)

## Decide whether it applies

MASVS-RESILIENCE is **defence in depth**: its absence is not in itself a vulnerability, it does
not replace a sound security architecture, and it suits public-interest apps poorly (false
positives exclude legitimate users) `[OFFICIAL]` (OWASP). Play Integrity and App Attest also
deepen platform lock-in.

Ask the project **"which MAS profile does this app claim?"** rather than applying a threshold:

| Profile | Assumes | Recommended for |
|---|---|---|
| **MAS-L2** | the device's primary user is **not** an adversary | *"apps that handle high-risk sensitive data"* — health, finance |
| **MAS-R** | the primary user **is** the adversary | *"apps that have a strong need to safeguard their own business assets and logic"* — the official example is a competitive online game; *"meant to augment and not replace MAS-L1 and MAS-L2"* |

All fifteen RESILIENCE weaknesses (MASWE-0051 to 0065) carry profile R. Banking and insurance
are L2 examples, not R — a source that puts them under R mixes the two profiles.

## Obfuscation limits

Rule 4 of the skill body stands. Beyond it `[OFFICIAL]`:

- release builds only; it renames classes and functions, encrypts no resources, does not
  protect against reverse engineering, and breaks code that depends on names;
- web apps are not obfuscated (only minified); enum names are not obfuscated (#94751, open);
- the plugins' Kotlin/Java and Swift/Objective-C code is handled separately — secondary
  source, consistent with MASTG-TEST-0368/0369, stated by no Flutter page;
- string literals and URLs stay readable in `libapp.so` — blog sources only, no primary source
  read.

## Security advisories

**GHSA-frr6-h895-5pxp** (2026-10-23, high) `[OFFICIAL]`: on Android and Windows, `dart:io`
validated TLS chains with its embedded BoringSSL without reading the OS intermediate-certificate
blocklists; web, iOS and macOS were not affected. Fixed in **Dart 3.13.7 / Flutter 3.47.8** →
rebuild and republish. Since Android 14, `dart:io` loads system roots from the updatable
Conscrypt APEX module.

The advisory lives on `dart-lang/sdk` — zero advisories on `flutter/flutter` or
`flutter/engine` → **a watch limited to `flutter/flutter` misses it.**

## Root and jailbreak detection

MASWE-0051 / MASTG-BEST-0030 `[OFFICIAL]` (OWASP): root detection is a bypassable risk signal.
Layer it with integrity checks and backend enforcement, respond proportionately (limit
high-risk operations, step-up authentication, avoid full lockout when confidence is low), and
expect false positives — custom ROMs, enterprise test devices.

Any check that runs inside the app's process can be falsified by whoever controls that process
— Apple: *"a compromised app can falsify the results"*; MASTG-BEST-0029: *"inherently
bypassable"* → **the decision is taken server-side.**

## Play Integrity

`[OFFICIAL]`, pages updated 2026-10-23 to 2026-12-16:

- Standard requests: the token is decrypted by Google. Classic: it may be decrypted locally, in
  a secure server environment. **Never client-side.**
- Replay: automatic mitigation in Standard; nonce plus server logic in Classic.
- Default quota: 10,000 requests per app per day (an increase can be requested). Classic is
  not deprecated.
- `MEETS_DEVICE_INTEGRITY` requires, on Android 13+, hardware-backed proof of a locked
  bootloader; `MEETS_BASIC_INTEGRITY` tolerates an unlocked one.
- Library **1.7.0** (2026-12-16) raised the minimum API level to **24** for Standard and Classic.
- **Disagreement, not settled**: Google recommends hardware attestation; GrapheneOS calls it
  *"highly insecure"* (reported).

## App Attest

Server procedure `[OFFICIAL]` (Apple, *Validating apps that connect to your server*):

- the server issues a unique, single-use challenge;
- assertion check, eight steps — step 5: *"Verify that the authenticator data's counter value
  is greater than the value from the previous assertion, or greater than 0 on the first
  assertion"*, then store `counter`; at attestation, `counter` must equal 0;
- steps 7-8 check `validationCategory` and `bundleVersion` in the `extensions` dictionary; the
  page gives no expected values.

Limits: a genuine device acting as a relay for a modified app is not stopped; the risk metric
(attested keys per device over 30 days) is a signal that also grows on reinstall or restore.
**Disagreement, not settled**: the non-production `aaguid` is `appattestdevelop` on
*Validating…* and `appattestsandbox` on *Preparing…*.

## Firebase App Check

- *"Using App Check does not guarantee the elimination of all abuse"* `[OFFICIAL]`. The default
  Apple provider is **DeviceCheck**, not App Attest.
- `firebase_app_check` 0.5.0 renamed `webProvider` / `androidProvider` / `appleProvider` to
  `providerWeb` / `providerAndroid` / `providerApple`; the official `default-providers` example
  is stale and still names SafetyNet. The 0.5.2 `activate()` fix on Flutter 3.50 is Apple-only
  `[MAINTAINER]`.
- Session tokens: TTL 30 minutes to 7 days, reusable until expiry.
- Replay protection (**beta**): limited-use tokens — `getLimitedUseToken()` exists in
  `firebase_app_check` 0.5.3, though the Flutter docs do not mention it — verifiable by your own
  backend with the Admin SDKs for **Node.js, Python, Go and Java** only, and only when you ask
  for consumption (`verifyToken(token, { consume: true })` → `alreadyConsumed`; Go
  `VerifyOneTimeToken()`; Java `setConsume(true)`): *"verifyToken() doesn't reject a consumed
  token or even check whether it's consumed if consume isn't set"*. Among Google services, only
  Firebase AI Logic has replay protection. It adds latency and sometimes cost → reserve it for
  sensitive endpoints.
- Not established: what happens to a limited-use token sent to a backend that does not consume.

## RASP packages

`freerasp` 9.2.1 (Android SDK 20.1.0, iOS SDK 9.0.3; fixes the AGP 9 build) `[MAINTAINER]`.
Costs to state: since 8.3.0 the Android build requests a license token from Talsec; freemium
with a *fair usage policy*; proprietary binary parts; iOS 15 minimum since 9.2.0; root-detection
crashes and false positives fixed repeatedly (8.2.0, 8.3.0, 9.0.0).

The SANS study (root detected in 7 of 7 scenarios, among others) used one device and a native
app, in a white paper not peer-reviewed `[NOT ESTABLISHED]` — **do not transpose** it to a
Flutter plugin.
