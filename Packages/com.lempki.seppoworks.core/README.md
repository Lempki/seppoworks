# Seppoworks Core

Seppoworks Core is the genre-agnostic base that every Seppoworks game builds on.
It will hold the kernel with its scoped service locator and boot sequence, the foundation services, audio, saves and settings, and the scene and session lifetimes.
It references no genre, no platform, and no netcode library.

The package is in early development and contains no code yet.

## Requirements

The package needs Unity 6.7 LTS or later and UniTask 2.5.11.
UniTask comes from the OpenUPM registry, so the project's `Packages/manifest.json` needs a scoped registry for `com.cysharp.unitask` at `https://package.openupm.com`.
