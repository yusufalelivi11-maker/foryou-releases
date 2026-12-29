# FOR YOU Releases

Public downloads for the FOR YOU app (Android TV / Android phones / Samsung Tizen).

## Latest release — v0.3.0 (Android TV + Samsung Tizen)

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.0>
- **Direct APK download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.0/FORYOU-TV-v0.3.0-release.apk>
- **Tizen WGT download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.0/FORYOU-Tizen-v0.3.0.wgt>
- Checksums: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.0/SHA256SUMS.txt>

| Artifact | Size | SHA-256 |
|---|---|---|
| `FORYOU-TV-v0.3.0-release.apk` | 1.5 MB | `ae9b21eae01f6e63dcfce4ba546ae91fdc5732ec034aacb14194fc62731f688b` |
| `FORYOU-Tizen-v0.3.0.wgt` | 273 KB | `8c3445947728b88e461bc61512a3dafb33d330c25fe3b490184d0ca54ac3001f` |

### What's in v0.3.0

- Rebuilt player with a reliable source manager: switching sources tears down the previous iframe cleanly and never leaves a black screen or stale provider error; every source shows Available / Loading / Playing / Failed.
- Binge-inspired player sheet with title / season-episode metadata, source cards and subtitle language pills; opens with the remote MENU/INFO key on Android TV.
- VOD providers render unsandboxed (VidLink, VidSrc, VidSrc.top, APIPlayer), provider config refreshes after activation, and source switches retry the signed watch URL.
- Discover category/genre chips and a Settings toggle for poster vs. backdrop card layout.
- Android package `tv.foryou.app`, versionCode 3, minSdk 24, targetSdk 34. Tizen app id `FORYOU2026.FORYOU`.

### Install

- Android TV / phone: `adb install -r FORYOU-TV-v0.3.0-release.apk` or download directly on the device.
- Samsung TV: `sdb push FORYOU-Tizen-v0.3.0.wgt /home/owner/share/tmp/sdk_tools/` then `sdb shell 0 vd_appinstall FORYOU2026.FORYOU /home/owner/share/tmp/sdk_tools/FORYOU-Tizen-v0.3.0.wgt`.

All releases: <https://github.com/yusufalelivi11-maker/foryou-releases/releases>
