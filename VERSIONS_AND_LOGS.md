# Versions and logs — F1 2014

## Detected versions

| Item | Value | Notes |
|---|---|---|
| Project | F1 2014 | Project name supplied by the user; exact game build must be confirmed. |
| Game version | Not confirmed in publishable material. | This is not the port or SDK version. |
| Tool/base | ReXGlue v0.12.0.672-dev.g880528c8; SDK 0.12.0; checkout 880528c898c3b2ba5feb6d8869a5f53112fd1f95 | Detected in local manifests, logs, or repository metadata. |
| Active source dates | 28 Nov–1 Dec 2026 (observed active source-file mtimes). | File modification dates, not source-control history. |
| Original history | No .git directory was present in the original checkout; there is no original commit history to recover. | No invented or backdated code commits. |

## Local log catalog

Only file metadata is cataloged. Raw logs remain in their private original locations and are not included here. Timestamps are local file modification times and do not prove the exact time of a test.

| Date/time | Filename | Size (bytes) |
|---|---|---:|
| 2026-11-28 22:02 | codegen.log | 1.938 |
| 2026-11-28 22:06 | cfg.log | 24.455 |
| 2026-11-28 22:17 | build.log | 153.857 |
| 2026-11-28 22:23 | build2.log | 63 |
| 2026-11-28 22:24 | run.log | 9.747 |
| 2026-11-28 22:31 | run2.log | 31.705 |
| 2026-11-28 22:34 | run3.log | 367.532 |
| 2026-11-28 22:45 | run4.log | 3.820.935 |
| 2026-11-28 23:05 | run6.log | 13.560 |
| 2026-11-28 23:06 | run7.log | 2.879.002 |
| 2026-11-28 23:11 | run8.log | 2.882.162 |
| 2026-11-28 23:14 | run5.log | 7.630.357 |
| 2026-11-28 23:18 | run9.log | 4.787.893 |
| 2026-11-28 23:42 | run10.log | 25.170.825 |
| 2026-11-28 23:48 | run11.log | 13.008 |
| 2026-11-28 23:50 | run12.log | 11.343 |
| 2026-11-29 00:01 | run13.log | 10.740 |
| 2026-11-29 00:04 | run14.log | 18.446.304 |
| 2026-11-29 00:14 | run15.log | 16.623.397 |
| 2026-11-29 00:24 | run17.log | 1.690.254 |
| 2026-11-29 00:30 | run18_preso.log | 1.982.422 |
| 2026-11-29 00:36 | run16.log | 1.871 |
| 2026-11-29 00:38 | run16b.log | 1.871 |
| 2026-11-29 00:53 | run_gdb.log | 3.460.902 |
| 2026-11-29 01:04 | build3.log | 1.772 |
| 2026-11-29 01:05 | run19.log | 1.940 |
| 2026-11-29 02:22 | android_config.log | 7.517 |
| 2026-11-29 02:22 | android_build.log | 3.880 |
| 2026-11-29 02:44 | android_build2.log | 2.102 |
| 2026-11-29 02:57 | android_build3.log | 8.505 |
| 2026-11-29 03:05 | android_build4.log | 2.102 |
| 2026-11-29 03:11 | android_build5.log | 2.102 |
| 2026-11-29 03:27 | android_build6.log | 607 |
| 2026-11-29 03:59 | android_build7.log | 2.102 |
| 2026-11-29 13:11 | android_build8.log | 2.102 |

Total cataloged: **35 log file(s)**.

## Release history

| Version | Date | GitHub release | Notes |
|---|---|---|---|
| `v1.0.1-test.1` | 2026-12-06 | [Private prerelease](https://github.com/elfomagico/f1-2014-android/releases/tag/v1.0.1-test.1) | ARM64 debug APK and selected app-source ZIP attached. This is a private test release, not clearance for public redistribution. |

## Current app update

- Review build: Android app version 1.0.1 (versionCode 2), ARM64 debug APK built on 2026-12-06.
- Build passed; archive was statically inspected. No device install/play test.
- APK asset: `F1-2014-Android-v1.0.1-debug.apk` (90,256,981 bytes; SHA-256 `03b88ce57619758ef6cb4c1c86272c1c1bd1910b6d558528a7dd34fef2d5d957`).
- Selected app-source ZIP: `F1-2014-Android-Source-v1.0.1.zip` (SHA-256 `1fe3854a6ef028546b78d12a3ce1dd271abd7d48bdd141630313c49fb97494b5`). It is not a complete buildable source tree.
- Both files are attached to the private GitHub prerelease; the APK is not committed to the Git tree.
- The APK includes title-specific recompiled game code in `libmain.so`; see [APK_REVIEW.md](APK_REVIEW.md). Private testing does not establish rights or clear it for public redistribution.
