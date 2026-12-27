# Opposing Force: Enlightened — Android ARM64 port

This repository is the development home for a native Android ARM64 port of the **Opposing Force: Enlightened** mod for Xash3D FWGS.

## Goal

Produce a playable `arm64-v8a` build while preserving Enlightened-specific gameplay, maps, models, client behavior, HUD, weapons, scripted sequences, and campaign progression. Replacing the mod with stock Opposing Force is not an acceptable final result.

## Porting status

The initial source/data inspection found that the supplied Enlightened archive includes Windows x86 game libraries (`dlls/hl.dll` and `cl_dlls/client.dll`). Those binaries cannot run in an Android ARM64 process and must be replaced by native ARM64 builds.

A portable Opposing Force SDK is available as a candidate native build baseline. It has **not** yet been verified as the source revision used to build Enlightened's custom DLLs. Building that baseline alone may omit custom mod behavior. See [PORTING_STATUS.md](PORTING_STATUS.md) for the evidence and remaining work.

## Required outcome

- Native ARM64 server/game DLL and client DLL, built from source.
- Xash3D FWGS Android launcher configuration for the `op4enlightened` game directory.
- Enlightened game data packaged separately from the APK.
- Validation on an actual ARM64 Android device, including campaign startup and transitions.
- A documented comparison against the original mod so missing custom behavior is identified rather than silently discarded.

## Build inputs and rights

The Android launcher/native SDK source and Enlightened data archive were supplied for this porting task. Before publishing maps, models, textures, sounds, or other game assets in this public repository, confirm redistribution rights. If those rights are not established, keep copyrighted game data out of the public repository and distribute it separately only where permitted.

The mod declares `fallback_dir "gearbox"`; users need a legally obtained Opposing Force base-game data installation.

## Current state

This repository is being initialized. The Android port workspace has been prepared separately, but the native build has not yet been proven, no APK has been validated, and no claim is made that all Enlightened-specific code has been ported.
