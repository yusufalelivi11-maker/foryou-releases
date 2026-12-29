# FOR YOU Releases

Public downloads for the FOR YOU app (Android TV / Google TV / Android TV Box / Android phones / Samsung Tizen / native smart TVs).

## Latest release — v0.3.4 (Native TV Virtual Mouse cursor)

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.4>
- **Direct APK download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.4/FORYOU-TV-v0.3.4-release.apk>
- **Tizen WGT download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.4/FORYOU-Tizen-v0.3.4.wgt>
- Checksums: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.4/SHA256SUMS.txt>

| Artifact | Size | SHA-256 |
|---|---|---|
| `FORYOU-TV-v0.3.4-release.apk` | 1.5 MB | `6516922f3a78755998cf2cdff45132e396a1e420fc855ac0648921300dade2a7` |
| `FORYOU-Tizen-v0.3.4.wgt` | 279 KB | `bfe53a4a48d0d7d426d4db87bfb731e3a708f258f6750f310f229051ebd8c341` |

### What's in v0.3.4

- Native smart TVs (Panasonic/Tizen/webOS): visible host arrow cursor centered over the BingeAPI player, moved by D-pad, OK clicks the element under the cursor (real DOM click when the player document is accessible; BingeAPI supported postMessage/URL controls for the cross-origin embed). Old host HUD/options sheet remain unmounted.
- Android TV / Google TV: native Virtual Mouse arrow cursor centered on playback, D-pad moves, OK real touch click, HUD via INFO, options sheet via MENU.
- Oracle-hosted web UI updated with the same shared UI.
- Android package `tv.foryou.app`, versionCode 7, versionName 0.3.4, minSdk 24, targetSdk 34. Tizen app id `FORYOU2026.FORYOU`.

### Install

- Android TV / Google TV / phone: `adb install -r FORYOU-TV-v0.3.4-release.apk` or download directly on the device.
- Samsung TV: `sdb push FORYOU-Tizen-v0.3.4.wgt /home/owner/share/tmp/sdk_tools/` then `sdb shell 0 vd_appinstall FORYOU2026.FORYOU /home/owner/share/tmp/sdk_tools/FORYOU-Tizen-v0.3.4.wgt`.

All releases: <https://github.com/yusufalelivi11-maker/foryou-releases/releases>
