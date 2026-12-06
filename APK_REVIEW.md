# APK candidate review — F1 2014

**Status:** local review candidate only. This APK is not tracked in Git and has not been uploaded to a GitHub release. The repository remains private.

## Build

- Android package: `com.f1recomp.game`
- Candidate app version: `1.0.1` (`versionCode 2`)
- Build type: ARM64 debug APK; Gradle `assembleDebug` succeeded on 2026-12-06.
- Artifact: `release-review/F1-2014-Android-v1.0.1-debug.apk`
- App-layer source snapshot: `release-review/F1-2014-Android-Source-v1.0.1.zip` (SHA-256 `1fe3854a6ef028546b78d12a3ce1dd271abd7d48bdd141630313c49fb97494b5`).
- Size: 90,256,981 bytes (about 87 MiB)
- SHA-256: `03b88ce57619758ef6cb4c1c86272c1c1bd1910b6d558528a7dd34fef2d5d957`
- Archive inspection: 34 ZIP entries; 268,154,227 uncompressed bytes; the APK contains no raw `.xex`, `.pak`, `.obb`, `.ipk`, or game-data asset directory.
- No Android device install or play test was performed.

## Rights and content finding

The APK includes `lib/arm64-v8a/libmain.so`, a title-specific native library built from this project's generated ReXGlue sources. The native project's CMake configuration invokes the ReXGlue project generator with `OUTPUT_DIR generated/default`; its local build consumed a locally supplied `assets/default.xex`, and the generated source tree has 531 files. Therefore the APK omits the original executable and game assets, but it does contain compiled, game-specific recompiled code. The app's GPL-2.0-or-later notice does not grant rights to that game-derived code.

This BYOG release model is used by some public recompilation projects, including projects whose APK contains recompiled program code but excludes game assets. Other projects instead require users to build game-specific code locally and explicitly prohibit sharing it. Those examples show that the workflows differ; they do not establish rights for this particular binary. The author has selected the BYOG model; these GitHub repositories remain private. This is not a generic launcher APK, and the private test model does not itself establish third-party rights or clear this binary for a public release.

## What was checked

- Static APK archive listing and entry count.
- Presence of title-specific `libmain.so` and ReXGlue runtime libraries.
- Absence of raw game dump extensions and an APK `assets/` game-data tree.
- Version values in the Gradle app config and Android manifest.

This is a content inventory, not a legal opinion or a runtime test.

