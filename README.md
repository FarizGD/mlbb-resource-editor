# MLBB Resource Editor

An experimental Android toolkit for inspecting and editing Wwise sound banks (`.bnk`) used by **Mobile Legends: Bang Bang**.

Use it to browse the game's audio banks, preview and export embedded WEM files, replace sounds with audio from your phone, and safely install a patched bank with a verified backup.

> **Unofficial project.** Not affiliated with or endorsed by Moonton. Always keep backups and test changes before relying on them.

## Features

- **Browse game banks** — list `.bnk` files from the MLBB audio folder through Shizuku, search by name, or open any BNK from storage.
- **Inspect BNK contents** — parses Wwise `BKHD`, `DIDX`, and `DATA` chunks and lists every embedded WEM entry with its ID and codec.
- **Preview audio** — decode WEM audio to OGG with VorbisLib and play it in-app, including a quick preview from the bank list.
- **Replace sounds** —
  - Import MP3, OGG, WAV, FLAC, or other formats supported by Android's media decoder.
  - Audio is decoded with `MediaExtractor`/`MediaCodec`, converted to PCM16 WAV, then encoded to Wwise Custom Vorbis (codec `0xFFFF`) with VorbisLib.
  - Also supports importing a prepared `.wem` file directly.
  - Codec compatibility is checked before installation, and changes are staged until you confirm.
- **Safe repacking** — rebuilds the BNK while preserving unknown chunks and their order, verifies the repacked entries, and exports to a separate file so the original is untouched.
- **Install with backup & restore** — before writing a patched bank, the original is saved as `.bnk.bak` (never overwritten). Installation is atomic and SHA-256 verified; the original bank can be restored from its backup.
- **Export options** — export original `.wem` files, decoded OGG files, or native test WEMs.
- **Experimental TypeScript Wwise engine** — dependency-free BNK/WEM inspector and repacker in [`wwise-ts`](wwise-ts), including experimental WEM writers.
- **Standalone ARM64 build** — a Termux-free module (`standalone`) that keeps only the MLBB editor classes, AIDL broker, and VorbisLib JNI code.

### Coming soon

- Models
- Emotes
- Images
- Other resources
- Developer terminal (requires a rebuilt bootstrap matching the app package)

## Requirements

- Android **7.0+** (minSdk 24)
- **ARM64 (`arm64-v8a`)** device for native VorbisLib encoding/decoding
- [Shizuku](https://shizuku.rikka.app/) running and authorized for direct access to the MLBB audio folder:
  `Android/data/com.mobile.legends/files/dragon2017/assets/Audio/android`
- **Close Mobile Legends** before installing or restoring a bank

You can still open and inspect BNK files from storage without Shizuku, but installing into the game requires Shizuku access.

## How to use

1. Start Shizuku and grant this app permission.
2. Open **Audio Editor** and choose a game bank (names like `lobby` or `bgm` are a good start), or open a BNK from storage.
3. Select an audio entry. From there you can:
   - **Play** the original or prepared replacement.
   - **Export** the original `.wem`.
   - **Import audio** to prepare a Custom Vorbis replacement.
   - **Import WEM** to use a prepared RIFF/WEM file.
   - **Cancel prepared change** to discard a replacement before installing.
4. If replacing from phone audio, let the app decode and encode it, then preview the result.
5. Optionally save the patched BNK to storage for testing.
6. Tap **Install edited bank** and confirm. The original bank is backed up first.
7. To undo, select the same bank and tap **Restore original bank**.

## Safety and limitations

- **Keep the `.bnk.bak` file.** It is the clean copy of the original bank.
- Modified audio is written as **Wwise Custom Vorbis**. Successful encoding does not guarantee the game will accept or play the result. Test with vgmstream and in-game before relying on it.
- Imported audio generally needs to match the original entry's codec; the app refuses incompatible replacements for installation.
- The experimental legacy Ogg-to-Vorbis writer in `wwise-ts` does **not** produce the modern stripped-codebook Custom Vorbis format used by recent MLBB banks. Its output is for external testing/export only and must not be installed.
- Native VorbisLib encoding accepts mono/stereo audio at 8–48 kHz. Unsupported sample rates or channel counts fail instead of being silently converted.
- Audio loading is array-based and bounded by phone memory; very large files may be rejected.
- Read the detailed notes in [`docs/MLBB-ROADMAP.md`](docs/MLBB-ROADMAP.md), [`docs/VORBISLIB-INTEGRATION.md`](docs/VORBISLIB-INTEGRATION.md), and [`wwise-ts/README.md`](wwise-ts/README.md).

## Project layout

```text
app/                 Termux-fork application module (package com.farizgd.mlbbeditor)
  src/main/java/com/termux/app/MLBB*.java   MLBB editor, bank parser, audio bridge, Shizuku service
  src/main/cpp/      Native VorbisLib JNI bridge and prebuilt ARM64 library
  src/main/aidl/     IMLBBFiles broker interface
standalone/          Termux-free ARM64 editor module
wwise-ts/            TypeScript BNK/WEM inspector, repacker, and experimental encoders
docs/                Roadmap, standalone release, and VorbisLib integration notes
terminal-emulator/   Termux terminal emulator library (GPLv3/Apache-2.0 exceptions)
terminal-view/       Termux terminal view library
termux-shared/       Shared Termux library
.github/workflows/   CI builds and release workflows
```

## Building

### Prerequisites

- JDK 17
- Android SDK with platform **36** and matching build tools
- Android NDK **29.0.14206865**
- Node.js 22+ and npm (for the TypeScript engine)

### Build the standalone ARM64 APK

```bash
./gradlew :standalone:assembleRelease
```

The standalone module does not include Termux terminal modules or bootstrap packages. See [`docs/STANDALONE-RELEASE.md`](docs/STANDALONE-RELEASE.md) for signing and release workflow details.

### Build the full app debug APK

```bash
./gradlew :app:testDebugUnitTest :app:assembleDebug
```

The app module downloads Termux bootstraps during the build and produces a debug APK with application ID `com.farizgd.mlbbeditor`.

### Build the TypeScript Wwise engine

```bash
cd wwise-ts
npm install --no-audit --no-fund
npm test
node scripts/package-android.cjs
```

The last command copies the compiled legacy encoder into the Android app assets. CI runs these steps before building the APK.

## Continuous integration

Workflow definitions live in [`.github/workflows`](.github/workflows):

- `mlbb-editor-build.yml` — builds and uploads the debug APK artifact
- `mlbb-standalone-release.yml` — builds the standalone ARM64 APK and publishes a signed release when signing secrets are configured
- `wwise-ts.yml` — runs the TypeScript Wwise tests
- Additional inherited Termux workflows handle legacy builds and validation

Signing secrets for standalone releases: `MLBB_RELEASE_KEYSTORE_BASE64`, `MLBB_RELEASE_KEY_ALIAS`, `MLBB_RELEASE_KEYSTORE_PASSWORD`, and `MLBB_RELEASE_KEY_PASSWORD`.

## Third-party components and license

This project is based on [`termux/termux-app`](https://github.com/termux/termux-app) and is distributed under **GPLv3**, with the original exceptions documented in [`LICENSE.md`](LICENSE.md). The terminal emulator/view libraries retain their respective Apache 2.0 notices.

VorbisLib is a third-party BSD-3-Clause library with additional component terms; see [`docs/VORBISLIB-INTEGRATION.md`](docs/VORBISLIB-INTEGRATION.md) before redistributing binaries. No proprietary Wwise codec code is included.
