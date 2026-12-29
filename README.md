# FOR YOU Releases

Public downloads for the FOR YOU app (Android TV / Google TV / Android TV Box / Android phones / Samsung Tizen / native smart TVs).

## Latest release — v0.3.3 (Virtual Mouse for Google TV / Android TV)

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.3>
- **Direct APK download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.3/FORYOU-TV-v0.3.3-release.apk>
- **Tizen WGT download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.3/FORYOU-Tizen-v0.3.3.wgt>
- Checksums: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.3/SHA256SUMS.txt>

| Artifact | Size | SHA-256 |
|---|---|---|
| `FORYOU-TV-v0.3.3-release.apk` | 1.5 MB | `edb9c52d0d2f7c3f1b915f9d11a53f963dddabda9e9a9cdab085d68d54b32f3a` |
| `FORYOU-Tizen-v0.3.3.wgt` | 278 KB | `93d80424828156b8c3956c9322f7e44a9ef394a67b68141196a2e8d29324f643` |

### What's in v0.3.3

- Android TV / Google TV Virtual Mouse: a visible arrow cursor opens centered on the BingeAPI player, moves with the remote D-pad, and OK performs a real touch click at the exact cursor hotspot inside the BingeAPI iframe (Subtitles, Server/Source, Play/Pause, Seek ±10s, Fullscreen, Settings all respond natively).
- Host UI (options sheet via MENU, HUD via INFO, error overlay) releases the cursor for the existing focus system and restores it afterwards; source/subtitle reloads re-center the mouse.
- Back closes playback in one press; media keys keep working.
- Native smart TVs (Panasonic/Tizen/webOS) unchanged: no host HUD/cursor; BingeAPI keeps its own arrow pointer and receives keys directly.
- Android package `tv.foryou.app`, versionCode 6, versionName 0.3.3, minSdk 24, targetSdk 34. Tizen app id `FORYOU2026.FORYOU`.

### Install

- Android TV / Google TV / phone: `adb install -r FORYOU-TV-v0.3.3-release.apk` or download directly on the device.
- Samsung TV: `sdb push FORYOU-Tizen-v0.3.3.wgt /home/owner/share/tmp/sdk_tools/` then `sdb shell 0 vd_appinstall FORYOU2026.FORYOU /home/owner/share/tmp/sdk_tools/FORYOU-Tizen-v0.3.3.wgt`.

All releases: <https://github.com/yusufalelivi11-maker/foryou-releases/releases>
