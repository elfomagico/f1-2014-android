# F1 2014 — local review packet

> **Private review packet with selected Android app source; not a playable or buildable release.** No game files, APKs, or complete build source are included.

## About

- **Target platform:** Xbox 360 / ReXGlue.
- **Game edition/version:** Not confirmed in publishable material.
- **Detected tool/base:** ReXGlue v0.12.0.672-dev.g880528c8; SDK 0.12.0; checkout 880528c898c3b2ba5feb6d8869a5f53112fd1f95
- **Public reference:** [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk)

This packet includes selected active Java files under `app/src/main/java/com/f1recomp/game/`: `F1GameActivity.java`, `LauncherActivity.java`, and `TouchControlsView.java`, plus the startup support patch. It does not include SDL Android source, build files/resources, native libraries, generated/recompiled game code, or game data, so it cannot build a working release by itself. The original source checkout had no recoverable Git history.

## Game files and installation

No APK is included. If a rights-cleared ARM64 APK is supplied privately later, install that build on a compatible Android device. The reviewed launcher expects the user’s own lawful game dump at `/storage/emulated/0/Android/data/com.f1recomp.game/files/game/`, with `game/assets/default.xex` and the rest of the dump’s folder layout preserved. The launcher reads this fixed location; it does not provide a game-folder picker. This project does not provide, host, or accept game executables, dumps, assets, saves, or other game files.

## Status

Detected versions and the local log catalog are in [VERSIONS_AND_LOGS.md](VERSIONS_AND_LOGS.md). The 1.0.1 Android APK candidate is local-only and its archive/content review is in [APK_REVIEW.md](APK_REVIEW.md). The 1.0.1 Android APK candidate is local-only and its archive/content review is in [APK_REVIEW.md](APK_REVIEW.md). This packet makes no unverified playability or performance claims. No APK was rebuilt or tested for this update.

## Startup support prompt

The Android app shows this message on launch: “Este aplicativo independente é desenvolvido por ElfoMagico97. Se quiser apoiar o desenvolvimento, faça uma doação pelo LivePix.” **Doar pelo LivePix** opens the confirmed support page; **Continuar** dismisses the message. Supporting the project is voluntary.

## Support

[LivePix](https://livepix.gg/elfomagico) · [Twitch](https://www.twitch.tv/elfomagico97)

## License and attribution

The original project-specific app code is licensed under GNU GPL-2.0-or-later. See [LICENSE](LICENSE) and [LICENSE_REVIEW.md](LICENSE_REVIEW.md) for exact scope. The license does not cover game files, generated game-derived code, game assets, marks, or third-party components. Trademarks and game copyrights belong to their respective owners; this independent project is not affiliated with or endorsed by them. The donation request is not a license condition.
