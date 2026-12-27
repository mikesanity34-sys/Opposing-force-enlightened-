# Porting status and compatibility audit

## Confirmed from the supplied archives

- The Enlightened game-data archive contains `op4enlightened/`, including 45 BSP maps, 64 MDL models, and 234 SVD model files.
- `op4enlightened/dlls/hl.dll` and `op4enlightened/cl_dlls/client.dll` are Windows x86 PE binaries (machine type `0x014c`). They are not loadable as Android ARM64 native libraries.
- The mod's `liblist.gam` declares `fallback_dir "gearbox"`, so a compatible Opposing Force base-game data set is required.
- The supplied portable Opposing Force SDK contains Android/Xash3D FWGS build infrastructure and is a candidate starting point.

## Not yet established

- Whether the portable SDK revision exactly matches the source used for Enlightened's custom DLLs.
- Which Enlightened-specific server and client code changes are absent from that SDK.
- Whether the preliminary Gradle/CMake configuration builds cleanly for `arm64-v8a`.
- Whether Xash3D loads the produced native libraries and whether the campaign is playable on device.

## Work plan

1. Import the portable Opposing Force SDK source into this repository, preserving upstream license notices and provenance.
2. Import Enlightened data only where redistribution rights permit; otherwise document a separate local-data staging step.
3. Build the unmodified SDK baseline for Android ARM64 and inspect the APK for the expected native libraries.
4. Locate the original Enlightened DLL source/revision or reconstruct the mod-specific changes from available source and behavioral evidence.
5. Integrate the mod-specific server and client changes; do not treat a stock Opposing Force build as feature-complete.
6. Add repeatable packaging for mod data and document the required `gearbox` fallback data.
7. Test campaign startup, map transitions, HUD, weapons, models, audio, saves, and scripted sequences on an ARM64 device. Compare against the original mod.

## Validation policy

A successful Gradle task is not sufficient proof of a working port. Mark the port playable only after the native libraries load in Xash3D and the campaign has been tested on a real ARM64 device. Track any missing behavior explicitly.
