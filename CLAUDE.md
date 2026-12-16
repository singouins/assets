# singouins/assets — CLAUDE.md

Data and images of Singouins. No code, no build, no tests. `README.md` is a title only.

## Content

- `metas/*.json` — game metas: `armors`, `consumables`, `races`, `recipes`, `weapons`.
- `maps/*.json` — maps by id (`1`, `2`, `999` = 6x6 test arena), Tiled JSON exports.
- `sprites/` — item and creature images, named `sprites/<metatype>s/<metaid>.png` and
  `sprites/creatures/<race>.png`; tile credits in `sprites/README.md`.
- `glyphs/`, `discord/` — stat glyphs and Discord key icons (PNG/SVG, `.xcf` source).

## Consumers

- singouins/backend `python3 -m mongo.init` loads metas and maps into MongoDB from
  raw.githubusercontent.com at env `ASSETS_REF` (file list in its `mongo/_initialize.py`).
- fight-resolver reads the metas: its `dev` branch at `ASSETS_REF` via
  raw.githubusercontent.com, its `master` branch from GitHub Pages.
- GitHub Pages (`.github/workflows/static-deployment.yml`) publishes the whole repo from
  `master` at https://singouins.github.io/assets: the Front (`sprites/`) and the backend
  Discord bot (`URL_ASSETS`, sprite thumbnails) read it there.
- `ASSETS_REF` is `master` on DEV for now: a merge to master reaches DEV at the next
  mongo-init / resolver restart. Pages redeploy on every master push.

## Editing rules

- Never rename, retype or remove an existing field, file or path: consumers read them by
  name. Adding fields or entries is allowed.
- Metas are validated by the backend's mongoengine models (singouins/backend
  `mongo/models/Meta.py`, `DynamicDocument`): a wrong type makes mongo.init fail.
- Each meta file is an array of objects with a unique integer `id`; ids are referenced
  elsewhere (Items, recipes, sprites), never reuse or renumber one.
- A new map or meta file is only loaded once listed in the backend's `MAP_FILES` /
  `META_FILES`: that is a backend PR.
- Metas formatting: 4-space indent, `"key":value` with no space after the colon, one key
  per line, keys mostly alphabetical. Maps keep the format Tiled exported.
- Files are stored with LF line endings and a final newline.

## Contribution rules

- PRs from feature branches on singouins/assets itself: no fork, never push to master.
- Lordslair reviews, merges and rules the process.
- PR descriptions and issue comments addressed to humans in French; identifiers in English.
- Check JSON validity before pushing, e.g. `python -m json.tool metas/weapons.json`.
