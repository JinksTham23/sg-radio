# 新加坡电台

A dead-simple installable radio player for Singapore Mandarin radio: **95.8 城市频道** and **93.3 顶尖流行**. One tap to play, a stop button, a fixed 30-minute auto-stop timer, and a volume slider. No sign-up, no ads.

Built in the style of Chee Wee's [Capital 95.8 player](https://ncheewee.github.io/capital958/), with the Sg Radio look: big Chinese labels, big touch targets.

## Install

**Android (Pixel):** open the Pages link in Chrome → menu (⋮) → Install app. It lands on the home screen as a standalone app.

**iPhone:** open the link in Safari → Share → Add to Home Screen.

## Use

- Tap **95.8 城市频道** or **93.3 顶尖流行** to play. Tapping the other station switches over.
- Tap **停止** to stop.
- Tap **播放 30 分钟后自动停止** to start a 30-minute countdown — it shows the time left, fades the volume out in the last 45 seconds, then stops. Tap it again to cancel.
- The **音量** slider sets the volume. The last station and volume are remembered.

iPhone will not start audio until you tap a station after opening the app.

## Streams

Official Mediacorp / Triton Digital AAC+ feeds:

- 95.8: `https://playerservices.streamtheworld.com/api/livestream-redirect/CAPITAL958FM_PREM.aac`
- 93.3: `https://playerservices.streamtheworld.com/api/livestream-redirect/YES933AAC.aac`

These are Singapore radio streams and may be geo-restricted outside Singapore.

## Deploy (GitHub Pages)

1. Create a new public repository on GitHub (e.g. `sg-radio`).
2. Upload all the files in this folder to the repository (keep the same layout: `index.html`, `manifest.json`, `sw.js`, `icons/`, `.nojekyll`).
3. In the repo: Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save.
4. Wait a minute or two, then open `https://<your-username>.github.io/<repo>/` on the phone and install it from the browser menu.

## Files

- `index.html` — the whole player (inline CSS + JS, no build step, no dependencies)
- `manifest.json` — installable-app manifest (standalone, portrait, dark theme)
- `sw.js` — cache-first app-shell service worker; the audio stream is never cached
- `icons/` — 192/512 + maskable + Apple touch icon
- `.nojekyll` — lets GitHub Pages serve the files as-is
