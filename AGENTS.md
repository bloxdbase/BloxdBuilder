# BloxdBuilder

## What is this app?
A static, zero-dependency multi-page web app ("BloxdBuilder" — a world toolkit for bloxd).
The HTML pages share one stylesheet; `index.ts` is the only server code.

## Non-obvious quirks
- The pages are `index.html`, `world-builder.html`, `chat.html`, `script-editor.html`, and `workshop.html`.
  `index.ts` (Node http server, run with `--experimental-strip-types`) maps `/` and `/home` to
  `index.html`, and maps the other extensionless page routes to their `.html` files.
- No package.json / no npm install needed — plain `node:22-alpine` runtime, source bind-mounted.
- `node_modules/@bloxd/index.d.ts` contains the Bloxd GameApi declarations used by Script Editor autocomplete.
- All state (world grid, chat, script) persists in browser `localStorage` under keys `bloxd.*`.
  There is no database and no external service — no secrets required.
- Server reads files from disk per request with `Cache-Control: no-store`, so HTML/CSS edits show on
  refresh; `index.ts` edits trigger a restart via `node --watch`.
- The platform start command is `docker compose -f docker-compose.base44.yml up -d`, so that file must
  exist. `docker-compose.bloxdbuilder.yml` is the same config under another name — keep both in sync;
  renaming/removing `docker-compose.base44.yml` makes the app fail to start ("compose file ... no such
  file or directory").
- `textures/*.png` are the 8 x 8 block textures read by `world-builder.html`. Without them the page logs
  "Failed to load img textures/*.png" and renders untextured blocks.
- `world-builder.html` generates a 32,768 × 64 × 32,768 world from a seed and streams 16-block chunks
  around the player; only edited blocks are saved in `localStorage` under `bloxd.world4d`. An older dense
  `bloxd.world3d` world is migrated once into the origin corner.
- The same files are published on GitHub Pages from `main` at `https://christynege4-creator.github.io/BloxdBuilder/`
  (the Actions workflow `.github/workflows/static.yml` deploys every push to `main`). Because that
  site lives under the `/BloxdBuilder/` subpath, every asset and link must stay **relative**
  (`style.css`, `world-builder.html`, `textures/x.png`) — a root-absolute `/style.css` 404s there. In JS,
  `fetch()`/`TextureLoader` paths are relative too, and a module import needs the `./` prefix
  (`from "./vendor/three.module.min.js"`); `from "vendor/..."` is a bare specifier and fails to resolve.
  Pages already serves `vendor/` and `node_modules/`, so no `.nojekyll` is required.

## Verify
```
docker compose -f docker-compose.base44.yml up -d
curl -o /dev/null -w "%{http_code}" http://localhost:3000/          # 200
curl -I http://localhost:3000/world-builder | grep -i content-type  # text/html
curl -I http://localhost:3000/node_modules/@bloxd/index.d.ts
```
Check every page: `/`, `/home`, `/world-builder`, `/chat`, `/script-editor`, `/workshop`, plus `/style.css`.
