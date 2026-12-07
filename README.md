# ♟ True Advanced Chess

A Chess Game Where You have 500+ Levels And You Can Obtain Custom pieces While Leveling up.

## Play

Website : https://sharable.link/90uqyp8b

Open `index.html` in any modern browser, or serve the folder locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Progress and settings are saved in your browser's `localStorage`.

## Project structure

```
.
├── index.html          # Page markup (HUD, map, board, modals)
├── css/
│   └── style.css       # All styling
├── js/
│   ├── images.js       # Embedded piece/art images (base64 data URIs)
│   └── game.js         # Game logic, bot AI, levels, sound, admin panel
├── scripts/
│   └── build.py        # Bundles everything into one HTML file
└── dist/               # Build output (git-ignored)
```

`images.js` must load before `game.js` (already set up in `index.html`).

## Build a single-file version

Useful for sharing or publishing as one page:

```bash
python3 scripts/build.py
# -> dist/True-Advanced-Chess.html
```

## Admin panel

The game has a built-in admin panel (shield icon, top right) for testing: jump to any level, unlock all custom pieces, or reset progress. The access code is defined as `ADMIN_CODE` in `js/game.js`.

> Because this is client-side code, the code is visible to anyone who opens the source. Treat it as a convenience for testing, not as security.

## License

No license has been chosen yet. Add a `LICENSE` file if you plan to share this publicly.
