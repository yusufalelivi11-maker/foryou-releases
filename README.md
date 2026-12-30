# FOR YOU Releases

Public downloads for the FOR YOU app (Android TV / Google TV / Android TV Box / Android phones / Samsung Tizen / native smart TVs).

## Latest release — v0.3.5 (TV remote-control structure port)

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.5>
- **Direct APK download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.5/FORYOU-TV-v0.3.5-release.apk>
- **Tizen WGT download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.5/FORYOU-Tizen-v0.3.5.wgt>
- Checksums: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.5/SHA256SUMS.txt>

| Artifact | Size | SHA-256 |
|---|---|---|
| `FORYOU-TV-v0.3.5-release.apk` | 1.5 MB | `d920844ec4d9b95d6c1525c804c5b12fb12f2fb0f9259fb6f25b84737dc627fe` |
| `FORYOU-Tizen-v0.3.5.wgt` | 290 KB | `f3d2bb874ad227ef4e244dfb65fae1d53094a690bd61e84e67c8c3161fd5fd79` |

### What's in v0.3.5

- TV detection & mode init: TV UA regex, `?tv=1` / `sessionStorage["foryou-tv-mode"]`, standalone-PWA exclusion, `foryou-tv` / `tv-mode` classes, initial-focus timers and MutationObserver focus restore.
- Spatial focus engine: nearest-neighbor scoring `gap + (overlap ? 0.4*lateral : 3*lateral + 120)`, candidate filtering, top-most modal selection, `data-tv-initial` / `data-tv-back` / `data-tv-focus`, modal focus trap, focus memory/restore.
- Remote key map: D-pad, OK/Enter/Center, Back, MENU/INFO, media/volume/mute/fullscreen key codes; iframe-focus guard; Back order option list → icon row → legacy sheet → HUD → player exit; native `tv-menu` forwarding.
- Player chrome (no `#player-hud`): Subtitles / Quality / Server icon row opened by MENU/INFO or double-OK within 380 ms; Up/Down volume ±10%, Left/Right seek ±10 s, single OK play/pause, apply + toast feedback, auto-hide 4 s desktop / 5 s touch.
- FOR YOU identity preserved: brand logo/colours/tokens/fonts, server list, activation/login flow and backend unchanged; quality presets and server menu derive from `FORYOUPlayer.DEFAULT_SERVERS`.
- Android package `tv.foryou.app`, versionCode 8, versionName 0.3.5, minSdk 24, targetSdk 34. Tizen app id `FORYOU2026.FORYOU`, version 0.3.5.

### Install

- Android TV / Google TV / phone: `adb install -r FORYOU-TV-v0.3.5-release.apk` or download directly on the device.
- Samsung TV: `sdb push FORYOU-Tizen-v0.3.5.wgt /home/owner/share/tmp/sdk_tools/` then `sdb shell 0 vd_appinstall FORYOU2026.FORYOU /home/owner/share/tmp/sdk_tools/FORYOU-Tizen-v0.3.5.wgt`.

## Previous releases

### v0.3.4 — Native TV Virtual Mouse cursor

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.4>
- APK: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.4/FORYOU-TV-v0.3.4-release.apk>
- WGT: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.4/FORYOU-Tizen-v0.3.4.wgt>
- Checksums: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.4/SHA256SUMS.txt>

| Artifact | Size | SHA-256 |
|---|---|---|
| `FORYOU-TV-v0.3.4-release.apk` | 1.5 MB | `6516922f3a78755998cf2cdff45132e396a1e420fc855ac0648921300dade2a7` |
| `FORYOU-Tizen-v0.3.4.wgt` | 279 KB | `bfe53a4a48d0d7d426d4db87bfb731e3a708f258f6750f310f229051ebd8c341` |

### v0.3.3 — Android TV / Google TV Virtual Mouse

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.3>

### v0.3.2 — Native TV pointer fix

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.2>

All releases: <https://github.com/yusufalelivi11-maker/foryou-releases/releases>
