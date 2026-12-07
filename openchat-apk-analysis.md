# Open Chat APKM — static inventory and next analysis steps

This repository contains an analysis note only. It does **not** redistribute the APK or claim to be a modified app.

## Artifact inspected
- App title: Open Chat — AI bot app
- Package: `open.chat.gpt.aichat.bot.free.app`
- Version: 1.4.1 (version code 60)
- APKM variant: universal, 480–640 dpi, Android 8.0+ (min API 26)
- Architectures listed in package metadata: arm64-v8a, armeabi-v7a, x86_64
- APKM archive size: 41,643,488 bytes
- SHA-256 of uploaded APKM: `503df332bc4f1bb266940e2113c99d6852fdd9d9adb0d95aa39f82a5cdb22475`

## Files extracted
The APKM is a ZIP-based bundle containing `base.apk`, architecture-specific APK splits, density splits, APKMirror metadata, and installer URL metadata. The main APK contains three DEX files:
- `classes.dex`
- `classes2.dex`
- `assets/audience_network/classes.dex` (Facebook/Meta Audience Network code)

The DEX files were extracted and scanned for strings. This is a static string inventory, **not** a full decompilation or runtime test.

## Confirmed strings / indicators from the APK
- Google Mobile Ads / AdMob integration indicators, including an AdMob manifest warning.
- Meta/Facebook Audience Network classes and ad formats (banner, interstitial, rewarded).
- Pangle SDK indicators and ad placement/loading error strings.
- InMobi SDK classes and ad-related strings.
- Google Play Billing API symbols and subscription offer details.
- App-related entitlement/error strings such as `ERROR_CODE_PREMIUM_ACCOUNT_REQUIRED` and `ERROR_CODE_SKIP_LIMIT_REACHED`.
- Subscription-related backend URL strings were previously found:
  - `https://gpay.rotech.dev/api/v1/android/ack`
  - `https://gpay.rotech.dev/api/v4/user/subscription/info`

SDK presence and strings do not prove every network/ad feature is active, nor do they identify the precise app-owned call sites. Backend endpoint names are not proof of their full behavior.

## Interpretation
The package contains several ad SDKs and billing/subscription-related code. A reliable ad-removal patch would require tracing app-owned initialization and placements, distinguishing those from SDK internals, then building and testing a separately signed APK. A client-side change would not grant a server-side Premium entitlement.

## Safety and scope
No original APK was modified. This note does not include patched binaries, license bypasses, spoofed purchase acknowledgements, or instructions to forge Premium entitlements. The APK is a third-party copyrighted application; this public repository intentionally does not host or redistribute its binary.

## Tooling limitation
This environment currently lacks Android reverse-engineering/build tools such as JADX, apktool, aapt/aapt2, and apksigner. Therefore, a manifest decode, method-level bytecode review, APK rebuild, signing, and device test have not been performed.

## Recommended next steps
1. Use JADX/apktool in a local Android reverse-engineering environment to decode the manifest and inspect app-owned classes.
2. Trace the app's ad initialization and placements (not merely SDK library code).
3. Identify which limits are enforced locally and which are enforced by the service.
4. If the developer permits modification, make a minimal separate test build, sign it with a new key, and test installation and core chat flows.


## Additional app-owned class inventory (DEX descriptor scan)

A second pass scanned class descriptors in the two primary DEX files and separated the app's package namespace from third-party SDK namespaces. This is stronger than SDK-string presence, but still does not establish which methods execute at runtime.

App-owned classes relevant to further review include:
- Startup ad flow: `page/splash/OpenAdActivity`
- Chat screen and state: `page/chat/ChatActivity`, `ChatViewModel`, `ChatDelegate`
- Main screen: `page/main/MainActivity`, `MainViewModel`
- In-app purchase UI/state: `page/iap/IapActivity`, `IapViewModel`, `BaseIapViewModel`
- Premium presentation: `page/premium/PremiumFeaturesActivity`
- Web/native chat bridge: `chatweb/bridge/ChatWebBridge` and protocol classes, including `NativeToWeb$ShowLimit`
- App initialization: `AppApplication`

The DEX class inventory also contains multiple feature delegates whose names indicate premium-associated functionality (e.g. web analysis/search, YouTube summary, image tools, document tools). This is a naming-level observation, not proof of the exact server entitlement rule.

## Current outcome
This additional pass identified promising app-owned investigation targets rather than just SDK classes. However, without a DEX disassembler and Android build/signing tools in this runtime, I cannot responsibly make a bytecode patch, rebuild the split APKM, or verify a working install. No altered APK has been produced.
