# OpenCode 0.9.2 — Lightweight Android 9+ Rebuild

![Android 9+](https://img.shields.io/badge/Android-9%2B-3DDC84?logo=android&logoColor=white)
![ABIs](https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20x86_64-blue)
![Version](https://img.shields.io/badge/version-0.9.2--android9-informational)

An unofficial, self-signed, lightweight rebuild of the **OpenCode Android companion app** (`ai.opencode.mobilecode`) that runs on **Android 9 (API 28) and newer**.

> **Not an official release.** Uninstall any official OpenCode app before installing this build. It is signed with a different key, so Play/GitHub updates will not install over it.

## Official app

If your phone runs **Android 13 or later**, you should try the official version instead of this rebuild:

- **Official Website:** https://opencode.ai/mobile
- **Google Play Store:** https://play.google.com/store/apps/details?id=ai.opencode.mobilecode

The **official app** is the OpenCode Android companion app (`ai.opencode.mobilecode`), made and maintained by the OpenCode team (Anomaly) — its original creators and owners — **not by me**. It is the original, supported way to connect to your OpenCode server from your phone.

This repository is **only an unofficial rebuild** for **older Android versions (Android 9+)**. It is not affiliated with, endorsed by, or maintained by the official OpenCode team.

## Who built it

I built this together with the **DeepSeek V4.1 Flash 1214** model — and no one else. I simply told it that the app was not supported on my phone, and it built the entire thing for me.

— [@rokibultopff](https://github.com/rokibultopff)

> **Note from Rokibul:** I (Rokibul) have never installed or used the official app because it was not supported on my phone, so I don't know what it is like or what features it has. If any feature is missing or important, please let me know and I will try to fix or add it.

## How it was made

The official app was **reverse-engineered using REA (Reverse Engineer Anything)** and then **rebuilt** for Android 9+ as a lighter package.

The supplied OpenCode 0.9.2 XAPK was analysed statically with REA, and the app was rebuilt from its Android source with Android 9 compatibility fixes and smaller packaging. No app modules or core features were removed.

## Features

OpenCode for Android is a companion client for an OpenCode server running on your computer. This rebuild keeps the app's modules and features:

- **Server connection** — pair by QR code (`opencode pair --remote`) or add a server manually with its URL and password.
- **Sessions** — Catch Up, Recents, projects, new sessions, and transcript rendering with Markdown and code highlighting.
- **Composer** — send messages, choose build/model, attach photos and files, and use dictation.
- **Voice / calls** — the voice and WebRTC call flow is kept in the build with Android 9 guards (not runtime-tested on Android 9).
- **Settings & navigation** — drawer, settings, themes, haptics and other UI features, with Android 9 fallbacks where newer APIs are unavailable.
- **Languages** — English plus the languages that shipped in the original app.
- **Runs on Android 9+** — minimum SDK lowered to 28, with fallbacks for newer-only APIs.

## Lightweight build

| APK | Best for | Size | SHA-256 |
|---|---|---:|---|
| [`OpenCode-0.9.2-android9-arm64-v8a.apk`](https://github.com/rokibultopff/opencode-android9/releases/download/v0.9.2-android9/OpenCode-0.9.2-android9-arm64-v8a.apk) | Most physical Android phones and tablets (64-bit ARM) | 18.51 MiB | `0a3d181222b4f707c1e968fc16a3d388aa4de41c91638146115b84a485cca26e` |
| [`OpenCode-0.9.2-android9-x86_64.apk`](https://github.com/rokibultopff/opencode-android9/releases/download/v0.9.2-android9/OpenCode-0.9.2-android9-x86_64.apk) | BlueStacks 5 64-bit / x86_64 emulators | 18.49 MiB | `492542a18a903e8247dbd4fd4fd56b9571231ce15f8f3cfd9dc4560b0dd7e59f` |
| [`OpenCode-0.9.2-android9-universal.apk`](https://github.com/rokibultopff/opencode-android9/releases/download/v0.9.2-android9/OpenCode-0.9.2-android9-universal.apk) | One APK for both arm64-v8a and x86_64 | 23.70 MiB | `a493a2285d2352b1a9325d72642644bdc8d127a2ce237a3407cf736872e97ab8` |

Full checksums are in [`SHA256SUMS.txt`](SHA256SUMS.txt). All APKs are attached to the [latest release](https://github.com/rokibultopff/opencode-android9/releases/latest).

**How lightweight is it?**

- arm64-v8a and x86_64 are **~44.6% smaller** than the original 33.43 MiB XAPK (18.5 MiB vs 33.4 MiB).
- The universal APK is **~29% smaller** than the original XAPK and **~65% smaller** than the 71.9 MB official universal sideload APK.
- Made lighter with ABI splits, compressed DEX and native libraries, R8 minification, resource shrinking, and dropping 40 extra source-only translations. Every app module is still included.

Note: because DEX and native libraries are compressed in the APK and extracted at install time, the installed size on your phone is larger than the download size.

## Install

Requires **Android 9 (API 28) or newer**.

1. Uninstall any official OpenCode app if it is installed. This build uses the same package name (`ai.opencode.mobilecode`) with version `0.9.2-android9` (versionCode `2031`) but is signed with a different key, so it cannot update over the official app.
2. Enable "Install unknown apps" for your file manager or browser.
3. Pick the APK for your device:
   - **Phone/tablet:** `OpenCode-0.9.2-android9-arm64-v8a.apk`
   - **BlueStacks 64-bit / x86_64 emulator:** `OpenCode-0.9.2-android9-x86_64.apk`
   - **Not sure:** `OpenCode-0.9.2-android9-universal.apk`
4. Open the APK to install it, or use `adb install <apk-file>`.
5. Connect to your computer exactly as with the official app: run `opencode pair --remote` and scan the QR code, or choose **Add Server Manually** and enter your OpenCode server URL and password.

## Testing notice

**I only have a Vivo Y11 and no other phones, so this has only been tested on the Vivo Y11 and not on other phones.**

If you encounter any issues, please **report them** by opening an [issue](https://github.com/rokibultopff/opencode-android9/issues) — include your phone model, Android version, which APK you installed, and what happened. I will try to fix them.

Notes from the build verification during development:

- **Static checks passed:** APK hashes, ZIP CRC, badging/manifest, signature verification, DEX format, locale list, 16 KB ELF alignment and zipalign.
- **Emulator smoke test passed:** BlueStacks 5 Pie64 (Android 9, x86_64) installed and cold-launched the x86_64 and universal APKs, connected to a test server, and rendered a session transcript with zero fatal exceptions or ANRs.
- Real-phone coverage is limited to the **Vivo Y11** mentioned above; other phones and other Android versions were not tested on real hardware.

## Build facts

| Item | Value |
|---|---|
| Package | `ai.opencode.mobilecode` |
| App label | `OpenCode` |
| Version | `0.9.2-android9` (versionCode `2031`) |
| Min / target / compile SDK | `28` (Android 9) / `37` / `37.1` |
| ABIs | `arm64-v8a` and/or `x86_64` |
| DEX | `dex\n039` (Android 9 format), R8-minified |
| Native libs | 16 KB page-aligned `PT_LOAD` segments; `extractNativeLibs=true` |
| Signature | Self-signed with a local sideload key (APK Signature Scheme v3) |

## What was changed

- **Android 9 compatibility:** lowered `minSdk` from 33 to 28 and added API 28 fallbacks across every module, including:
  - AGSL `RuntimeShader` decorative effects (Catch Up drift, onboarding resonance, connection scope, voice orbs/scopes, message reveal, activity orb) → static/CPU fallbacks below API 33; API 33+ rendering is unchanged.
  - Haptics/vibration, per-app language, app night mode, dynamic system colors, predictive back, tiles, overlay hiding, PiP, photo picker, gallery save (with legacy storage permission flow), dictation, location, AppSearch, foreground services, media/browser insets, receiver flags and version/installer lookups.
- **Lightweight packaging:** ABI splits (arm64-v8a, x86_64 and universal), compressed DEX and native libraries, R8 minification, resource shrinking, and only the languages shipped in the original XAPK.
- **Nothing removed:** all app modules are still built (sessions, transcript, composer, drawer, settings, media, system, voice, devtools). Changes are compatibility guards plus build/packaging configuration.

## Known limitations on Android 9

- **Self-signed build:** cannot update over Play/GitHub installs; existing official app data is not migrated.
- **Decorative graphics:** AGSL `RuntimeShader` visuals fall back to simpler static/CPU versions below API 33. Functional UI is intact, and API 33+ uses the original effects.
- **Per-app language picker:** unavailable below API 33; the app follows the system language.
- **Dictation:** on API 28–32 uses the installed default `SpeechRecognizer` (no on-device language install).
- **Voice/calls:** kept in the build with API guards but not runtime-tested on API 28.
- **Push notifications:** not exercised in testing.
- **Other fallbacks:** AppSearch indexing disabled below API 31; simpler haptic patterns on API 28–29; `singleTask` launch mode; per-app night-mode override skipped below API 31.

## License

I do not know what license the official OpenCode app is under, so I am not stating one here. This is an unofficial rebuild; OpenCode and the original app belong to their respective creators and owners. No license is claimed for this rebuild.
