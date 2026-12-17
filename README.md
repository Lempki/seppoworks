# Seppoworks

Seppoworks is a genre-agnostic foundation for Unity games.
It provides what every game needs before its first feature, such as a scoped service locator, an ordered boot sequence, logging, configuration, saves and settings, scene loading, and session lifetimes, and it leaves the gameplay to the game.

## Status

Seppoworks is in early development and has no release yet.
The packages, their APIs, and this README can change without notice until version 0.1.0 is tagged.

## How it is organized

Seppoworks is a set of UPM packages that are developed together inside the Unity host project in this repository, under `Packages/`.
A game installs the packages it needs by git URL and pins them to release tags.

A game built on Seppoworks is organized in layers, and each layer depends only on the layers below it.
This repository holds the base and its optional adapters, and the game itself always lives in a repository of its own.

| Layer | What it contains |
|---|---|
| Base | The base holds the kernel, the foundation services, the scene and session lifetimes, and the editor tooling. It references no genre, no platform, and no netcode library. |
| Optional adapters | Each adapter connects the base to one third-party package, such as Addressables or FishNet, and compiles only when that package is installed. |
| Genre modules | A genre module adds services and gameplay for one kind of game, such as turn-based combat. |
| The game | The game composes the layers below it and owns everything that is specific to it. |

## Requirements

Seppoworks supports the newest Unity LTS release and moves to Unity 7 at its first stable release.
Its code is written to run on both the Mono and the CoreCLR scripting runtimes.

| Dependency | Version | Source |
|---|---|---|
| Unity | 6.7 LTS, 6000.7.0f1 or later | Unity Hub |
| UniTask | 2.5.11 | The OpenUPM scoped registry, as `com.cysharp.unitask` |

An optional adapter lists the third-party package it needs in its own README.

## License

Seppoworks is released under the [MIT License](LICENSE).
