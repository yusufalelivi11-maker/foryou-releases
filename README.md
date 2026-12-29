# FOR YOU Releases

Public downloads for the FOR YOU app (Android TV / Google TV / Android TV Box / Android phones / Samsung Tizen / native smart TVs).

## Latest release — v0.3.2 (native TV BingeAPI pointer fix)

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.2>
- **Direct APK download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.2/FORYOU-TV-v0.3.2-release.apk>
- **Tizen WGT download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.2/FORYOU-Tizen-v0.3.2.wgt>
- Checksums: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.2/SHA256SUMS.txt>

| Artifact | Size | SHA-256 |
|---|---|---|
| `FORYOU-TV-v0.3.2-release.apk` | 1.5 MB | `6f7707317fbdc49b18c78644f896c91e79697bffa192d67d99126a96573a8eb2` |
| `FORYOU-Tizen-v0.3.2.wgt` | 277 KB | `f93cc5a0ae831ae3c860fd3364c1cfebbbdbe452165d3389dd15e7b23c13e681` |

### What's in v0.3.2

- Native smart TVs (Panasonic VIERA/HbbTV, Samsung Tizen, LG webOS, NetCast, generic SmartTV): the host blue HUD, host virtual cursor and host options sheet are completely removed from the DOM; no Arrow/OK/Media/Menu key is intercepted and the host never sends postMessage seek/toggle/fullscreen. The BingeAPI iframe keeps real keyboard focus so its own arrow pointer moves with the remote D-pad and OK clicks its real Subtitles / Server / Play / ±10s / Fullscreen / Settings controls.
- The player iframe no longer uses `tabindex="-1"`; no host layer covers the video; `cursor:auto !important` on the player container and iframe.
- Android TV / Google TV behavior is unchanged: focusable HUD (Play/Pause, seek ±10s, Subtitles, Sources, Fullscreen, on-demand Pointer mode) with D-pad focus rings and Back handling.
- The Oracle-hosted web UI (`https://141.148.244.25.nip.io`) was updated with the same native-TV fix.
- Android package `tv.foryou.app`, versionCode 5, versionName 0.3.2, minSdk 24, targetSdk 34. Tizen app id `FORYOU2026.FORYOU`.

### Install

- Android TV / Google TV / phone: `adb install -r FORYOU-TV-v0.3.2-release.apk` or download directly on the device.
- Samsung TV: `sdb push FORYOU-Tizen-v0.3.2.wgt /home/owner/share/tmp/sdk_tools/` then `sdb shell 0 vd_appinstall FORYOU2026.FORYOU /home/owner/share/tmp/sdk_tools/FORYOU-Tizen-v0.3.2.wgt`.

All releases: <https://github.com/yusufalelivi11-maker/foryou-releases/releases>
