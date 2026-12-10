# Menu TVs

Five TV menu boards: plain HTML files, free hosting, no ads, no subscription.
Each TV opens one web address, shows its menu full screen, and picks up your
edits by itself within about 30 seconds.

```
 ┌─────────┬─────────┬─────────┐
 │  TV 1   │  TV 2   │  TV 3   │
 │ Frutas  │ Krazy   │ Raspas  │
 ├─────────┴──┬──────┴─────────┤
 │    TV 4    │      TV 5      │
 │ Ice Cream  │  Photo slides  │
 └────────────┴────────────────┘
```

## Files

| File | What it is |
|---|---|
| `menu.json` | **All names, prices, translations, descriptions and flavor lists. This is what you edit.** |
| `screens.json` | Which TV shows which board, the theme (`white` or `dark`), and how many seconds each slide stays up |
| `pages/frutas.html`, `krazy.html`, `raspas.html`, `icecream.html` | The layout of each board: where each item sits. Only touch these to move or add an item. |
| `pages/photo-*.html` | The photo slides for TV 5 |
| `css/menu.css` | Colors, fonts and sizes |
| `tv.html` | The player each TV opens |
| `index.html` | A preview of the whole wall for your laptop |
| `images/` | Put food photos here |

## Editing the menu (menu.json)

Each item looks like this:

```json
"fresas-con-crema": { "name": "Fresas con Crema", "prices": ["6.99", "7.99", "8.99"], "desc": "Strawberries with homemade cream" },
```

- `prices`: SM, MD, LG in order. Use `""` for a size you don't sell, e.g. `["", "8.99", "9.99"]`.
- `es`: the Spanish (or second-language) line under the name.
- `desc`: the smaller description line. Use a list `["line 1", "line 2"]` for two lines.
- **Sold out:** add `"soldOut": true` → the name gets crossed out and "SOLD OUT" replaces the prices.
  Remove it (or set it to `false`) when the item is back.
- Flavor lists are under `"lists"`: add or remove names in the list.

Save, push (see below), and the TVs update within about 30 seconds.

**Typo safety:** if `menu.json` has a mistake (a missing comma or quote), the TVs ignore it and keep
showing the last good menu. Your laptop preview will look unchanged; fix the typo and push again.
https://jsonlint.com will point at the exact line.

Or just tell Claude Code: *"raise all raspa prices by 50 cents"*, *"mark Bionico sold out"*.

**Add a new item:** add it to `menu.json` with a new id, then add `<div data-item="your-id"></div>` in the
right spot in that board's page file. If a page names an id that `menu.json` doesn't have, a red label
shows on the board so you notice it on the preview.

**Switch theme:** in `screens.json` set `"theme": "dark"` or `"white"`.
To change only one TV, add `"theme": "dark"` to that screen.

**Move a board to another TV:** change `"show"` in `screens.json`.

**Add a photo:** put `mangonada.jpg` in `images/`, then in the slide file replace
`<div class="pic empty">PHOTO</div>` with
`<div class="pic" style="background-image:url(images/mangonada.jpg)"></div>`.
Keep photos under ~500 KB each (1200 px wide is plenty).

## Preview on your laptop

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765 for the whole wall, or
http://localhost:8765/tv.html?page=krazy&theme=dark for one board.

## Put it online for free (one-time setup, about 10 minutes)

1. Create a free GitHub account and a new **public** repository, e.g. `menu-tvs`.
   (GitHub Pages is free for public repos. Menu prices aren't secret.)
2. Push this folder to it.
3. In the repo: **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
4. After about a minute your wall is at `https://YOUR-USERNAME.github.io/menu-tvs/`.

Each TV's address is then `https://YOUR-USERNAME.github.io/menu-tvs/tv.html?screen=1` (2, 3, 4, 5).

From then on, every edit is just: edit `menu.json` → save → `git commit -am "new prices"` → `git push`.
Or edit `menu.json` right on github.com (pencil icon → Commit changes). No laptop setup needed.
GitHub publishes in under a minute and the TVs update within the next 30 seconds.

(Cloudflare Pages works the same way and is also free, if you prefer it.)

## Set up each Hisense TV (once per TV)

The goal: the TV powers on and goes straight to its menu.

1. Connect the TV to Wi-Fi and sign in to Google Play.
2. Install **Fully Kiosk Browser** (fully-kiosk.com). It isn't always in the TV's
   Play Store; if not, install it with the Downloader app using the APK link from the official site.
3. In Fully Kiosk settings:
   - **Start URL:** `https://YOUR-USERNAME.github.io/menu-tvs/tv.html?screen=N` (N = that TV's number)
   - **Device Management → Launch on Boot:** ON
   - **Web Content Settings → Autoplay Videos / Keep Screen On:** ON
   - **Advanced Web Settings → Reload on Internet Reconnect:** ON
4. On the TV: **Settings → System → Power & Energy**. Turn off auto power-off, sleep timer and screensaver (Ambient Mode).
5. Unplug the TV, plug it back in, and check that it boots straight to the menu.

The settings above are in Fully Kiosk's free version. Its "PLUS" features (remote
admin, scheduling and so on) show a watermark unless you buy a one-time license
(about $9 per TV), so leave those off unless you decide to pay.

**If auto-start ever stops working** after a Google TV update, the reliable fallback is a
Raspberry Pi (~$35–60) behind each TV running Chromium full screen at the same URL.
Set the TV to power on to that HDMI input. The same `tv.html` works unchanged.

## Good to know

- **Internet drops:** the TV keeps showing the last menu. If it powers on with no
  internet, it shows the last menu it saved.
- **Everything is scaled:** boards are drawn at 1920×1080 and scale to any screen.
- **Each player restarts itself every 6 hours** so long-running TV browsers stay healthy.
