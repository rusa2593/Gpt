# Open Chat APKM — preliminary static inventory

This repository contains an analysis note only. It does **not** redistribute the APK or claim to be a modified app.

## Artifact inspected
- App title: Open Chat — AI bot app
- Package: `open.chat.gpt.aichat.bot.free.app`
- Version: 1.4.1 (version code 60)
- APKM variant: universal, 480–640 dpi, Android 8.0+ (min API 26)
- Architectures listed in package metadata: arm64-v8a, armeabi-v7a, x86_64
- APKM archive size: 41,643,488 bytes
- SHA-256 of uploaded APKM: `503df332bc4f1bb266940e2113c99d6852fdd9d9adb0d95aa39f82a5cdb22475`

## Container contents
The APKM is a ZIP-based bundle containing `base.apk`, architecture-specific APK splits, density splits, APKMirror metadata, and installer URL metadata.

## Preliminary notes
Earlier string/structure inspection indicated Google Play Billing integration, subscription-related API strings, and several advertising SDK references. These observations are preliminary: strings and SDK presence do not prove which ad calls are active or which entitlement checks can be safely changed. A complete manifest decode, bytecode review, and runtime testing would be needed for stronger conclusions.

## Safety and scope
No original APK was modified. This note does not include patched binaries, license bypasses, spoofed purchase acknowledgements, or instructions to forge Premium entitlements. The APK is a third-party copyrighted application; this public repository intentionally does not host or redistribute its binary.

## Next technical steps
1. Decode the Android manifest and inspect app-owned code separately from third-party SDK code.
2. Trace ad SDK initialization and app-owned ad placement calls.
3. Identify client-side UI gates versus server-side subscription checks.
4. Test any developer-authorized changes on a separate build, without altering the original artifact.
