# FOR YOU Releases

Public downloads for the FOR YOU app (Android TV / Google TV / Android TV Box / Android phones / Samsung Tizen / native smart TVs).

## Latest release — v0.3.6 (Remote OK reliability, TV card sizing, detail order, Tizen parity)

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.6>
- **Direct APK download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.6/FORYOU-TV-v0.3.6-release.apk>
- **Tizen WGT download:** <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.6/FORYOU-Tizen-v0.3.6.wgt>
- Checksums: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.6/SHA256SUMS.txt>

| Artifact | Size | SHA-256 |
|---|---|---|
| `FORYOU-TV-v0.3.6-release.apk` | 1.5 MB | `96ed8cab10a2d41fa19c525d80d8818cbe91cf146cb60428cca42d71a1335f33` |
| `FORYOU-Tizen-v0.3.6.wgt` | 291 KB | `f182fe69c027842c8149841dbc926b73d43d01f0238c8c26b83dde64cf7857da` |

### What's in v0.3.6

- Remote OK fixed after 1–3+ minutes of playback: host focus is reclaimed from the provider iframe (`window blur`, `focusin`, 700 ms watchdog), TV keys are handled in the parent even when `activeElement === IFRAME`, the keydown listener stays on `window` (capture), and `MainActivity` re-focuses the WebView on every D-pad/OK key.
- TV-only card sizing: smaller poster/continue cards and tighter grid gaps on TV (`html.foryou-tv` / `html.tv-mode`); phone/desktop layout unchanged.
- Detail page order: Hero → Play/My List action bar (Play is the `data-tv-initial` focus target) → seasons/episodes → Similar suggestions at the bottom; D-pad follows visual order.
- Tizen WGT parity with Android TV: same host TV remote flow (D-pad, OK/double-OK icon row, MENU/INFO, Back hierarchy, seek ±10 s, volume ±10 %, focus ring, no `#player-hud`); Tizen keys registered with `registerKeyBatch`.
- FOR YOU identity preserved: logo/colours/tokens/fonts, servers, activation/login flow and backend unchanged.
- Android package `tv.foryou.app`, versionCode 9, versionName 0.3.6, minSdk 24, targetSdk 34. Tizen app id `FORYOU2026.FORYOU`, version 0.3.6.

### Install

- Android TV / Google TV / phone: `adb install -r FORYOU-TV-v0.3.6-release.apk` or download directly on the device.
- Samsung TV: `sdb push FORYOU-Tizen-v0.3.6.wgt /home/owner/share/tmp/sdk_tools/` then `sdb shell 0 vd_appinstall FORYOU2026.FORYOU /home/owner/share/tmp/sdk_tools/FORYOU-Tizen-v0.3.6.wgt`.

## Previous releases

### v0.3.5 — TV remote-control structure port

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.5>
- APK: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.5/FORYOU-TV-v0.3.5-release.apk>
- WGT: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.5/FORYOU-Tizen-v0.3.5.wgt>
- Checksums: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.5/SHA256SUMS.txt>

### v0.3.4 — Native TV Virtual Mouse cursor

- Release page: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/tag/v0.3.4>
- APK: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.4/FORYOU-TV-v0.3.4-release.apk>
- WGT: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.4/FORYOU-Tizen-v0.3.4.wgt>
- Checksums: <https://github.com/yusufalelivi11-maker/foryou-releases/releases/download/v0.3.4/SHA256SUMS.txt>

All releases: <https://github.com/yusufalelivi11-maker/foryou-releases/releases>
