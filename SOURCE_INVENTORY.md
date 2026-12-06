# Source inventory — F1 2014

## Included app-layer source subset

The review packet includes the following active project-specific Java files under `app/src/main/java/com/f1recomp/game/`:

- `F1GameActivity.java`
- `LauncherActivity.java`
- `TouchControlsView.java`

These source files carry GPL-2.0-or-later notices. The packet does not include the SDL Java sources, Android manifest/resources/build configuration, ReXGlue native libraries, generated/recompiled engine output, or any game data. `TouchControlsView` calls the external `rexhid` JNI library; `F1GameActivity` also depends on SDL. Those dependencies are not bundled here.

## Private local review material not uploaded

`source-review/` contains selected host-side C++ entry files, CMake metadata, and a project manifest copied for private review. It remains ignored by this review repository and was not uploaded. The active C++ sources refer to generated output produced from a commercial game executable. The local generated-output tree has 531 files; the generated files and executable are excluded because their redistribution rights have not been established.

## Content intentionally excluded

- XEX/game dump, extracted assets, and game-derived/recompiled output.
- SDL and other third-party source or binaries, native `.so` files, and title-specific game libraries.
- APKs, icons/artwork, build outputs, logs, saves, and device-specific files.
- Backup source files, the large local JVM memory dump, and machine-local configuration.

## Git history

The original source folder had no `.git`; its file dates are not a substitute for source history. This review repository records documentation and the selected app-layer source snapshot only. It does not recreate historical code commits or claim to be a complete build.