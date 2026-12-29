# FOR YOU Releases

Public downloads for the FOR YOU app (Android TV / Google TV / Android TV Box / Android phones / Samsung Tizen).

## Latest release — v0.3.1 (remote-control playback fix)

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.1>
- **Direct APK download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.1/FORYOU-TV-v0.3.1-release.apk>
- **Tizen WGT download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.1/FORYOU-Tizen-v0.3.1.wgt>
- Checksums: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.1/SHA256SUMS.txt>

| Artifact | Size | SHA-256 |
|---|---|---|
| `FORYOU-TV-v0.3.1-release.apk` | 1.5 MB | `37a69d66048316fa99f32109c3654d85646e18133e798b42ac2ddc65863eeafe` |
| `FORYOU-Tizen-v0.3.1.wgt` | 276 KB | `9afd0fd73b93ef771909b4953e126a9a3e75e63798113a85c6a65abb2d74ac6f` |

### What's in v0.3.1

- Focusable player HUD for TV remotes: D-pad Up/Down (or Menu/Info) opens Play/Pause, Back 10s, Forward 10s, Subtitles, Sources, Fullscreen, Pointer and Exit controls, each with a clear focus ring; OK activates and Back closes HUD → options sheet → player.
- Subtitles and source selection work fully from the remote through the options sheet (focused on the active language/source).
- Seeking ±10s and play/pause work through the provider command channel on Source 1; opaque sources keep their native remote keys and gain the host Subtitles/Sources/Pointer controls.
- Virtual pointer mode is now opt-in from the HUD instead of being forced on during playback.
- Catalog category chips and poster/backdrop card layout from the previous release.
- Android package `tv.foryou.app`, versionCode 4, versionName 0.3.1, minSdk 24, targetSdk 34. Tizen app id `FORYOU2026.FORYOU`.

### Install

- Android TV / Google TV / phone: `adb install -r FORYOU-TV-v0.3.1-release.apk` or download directly on the device.
- Samsung TV: `sdb push FORYOU-Tizen-v0.3.1.wgt /home/owner/share/tmp/sdk_tools/` then `sdb shell 0 vd_appinstall FORYOU2026.FORYOU /home/owner/share/tmp/sdk_tools/FORYOU-Tizen-v0.3.1.wgt`.

All releases: <https://github.com/yusufalelivi11-maker/foryou-releases/releases>
