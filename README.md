# Kitchen Crawl 0.18.2 — Roguelike HUD

Browser desktop and phone HUD: original hearts, compact counters, tappable minimap that pauses into a full map, recipe-art inventory shortcut, existing ability activation/recharge, timed room/item notices, slim boss-only health bar. Permanent sidebar removed; contextual contract/trade controls preserved. Keyboard and on-screen controls retained. No controller support added.

Open public/index.html for solo play. Existing co-op still requires the Node server; this update adds no new networking. npm test runs simulated game regression tests (not browser rendering); npm run build rebuilds the self-contained page. Test on your actual desktop and phone before replacing a working deployment. Retains existing save keys and game rules. Avoid two simultaneously active tabs sharing saves.

The Unity alpha.6 source kit is separate and requires Unity compilation and device testing. It is not an APK/IPA. Existing alpha.5 files and edited README are preserved.

## Existing hosting instructions

See HOSTING.md and README-browser-base.md for the unchanged server workflow. The base README describes the older release; HUD-RELEASE.md describes this one.