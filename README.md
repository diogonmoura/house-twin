# house twin

A forkable digital twin of your home. Draw (or let AI draft) your floor plans in 2D and get a 3D house you can light with the real sun, place plants and Wi-Fi access points in, and wire to Home Assistant, solar and cameras.

It runs on **your** infrastructure: free on Cloudflare Workers, or in Docker on a Raspberry Pi next to Home Assistant. There is no central server, no account and no telemetry.

![Sun exposure on the demo flat](docs/screenshot-sun.jpg)

**Try the demo:** a read-only preview of a real flat (a T2+1 on the 4th floor in Porto, location rounded to about 1 km). You can run the whole setup guide and the editor; anything you save stays in your browser.

## What it does

| | |
|---|---|
| **3D from 2D** | Walls, rooms, doors, sliding doors, windows, garage doors and roofs (gable, hip, shed, flat with a parapet) are generated from a small JSON profile. L-shaped houses get one roof per volume. You can also drop in your own `.glb` model per floor. Plans can be images or PDFs (rendered in your browser; give the printed scale, e.g. 1:100, and it is measured for you). |
| **Sun** | Sun path for any day, sunrise and sunset, and a heat map of direct-sun hours per room and in the garden, with walls and roofs casting shadows. |
| **Plants** 🪴 | Where each plant lives, when to water (adjusted for the season and the sun it gets), and whether its spot gets the light it needs. Watering log, photos, AI identification and check-ins with your own OpenRouter key, and a daily push reminder (Web Push, no third-party service). |
| **Wi-Fi** 📶 | Access points and a predicted signal map through walls and floors. Import a survey (CSV or JSON) and it fits the path-loss exponent and wall loss to your measurements. On floors that use a 3D model, walls can be detected from the model. |
| **Home Assistant** 🏠 | Sensors, lights, switches and covers pinned to rooms, with live state and toggles; doors and gates always ask first. Place devices from your HA areas in one click. Simple automations (time, sunrise/sunset or a device changing → turn something on or off) are created and edited in HA; others are listed and can be switched on/off or run. |
| **Solar** 🔆 | Panels on the roof and a clear-sky production estimate per hour, day and month, optionally adjusted with the Open-Meteo cloud forecast. |
| **Cameras** 📷 | View cones in 3D (direction, angle and range set in the editor); live snapshot through Home Assistant. |
| **Furniture** 🛋 | Simple furniture pieces you can add, move and turn, and pieces of an imported model you can move, turn or hide. |
| **Site** | Sunken forecourts, paving, ramps, boundary walls and gates (gates follow a Home Assistant cover) in `site.features`. Roof view for the solar layout. |
| **One view, layers** | Everything is stacked in one 3D scene. The **Show** bar turns layers on and off (sun, plants, Wi-Fi, devices, solar, cameras; several at once, remembered in the browser; Wi-Fi starts off). The **Details** panel is closed by default; open it for sun hours per room, plants to water, device states and so on, for whichever layer or object you pick. Links can preset this: `?layers=sun,plants&panel=1`. |
| **Floors** | The **View** menu (top right) shows the floors **together**, as built, or **separated** into an exploded view, one layer per floor with the roof lifted off. Click a floor (in either view, on its tag, or in the menu) and the camera eases in while the other floors drift away; **All floors** or Esc brings them back. Remembered in the browser; links can preset it with `?layout=exploded` or `?floor=f1`. Sun exposure is always calculated with the floors at their real heights. |
| **Half-height walls** | The lower part of every wall is solid and the upper part is glass with faint edges, so you can see into the rooms from any angle. Shadows still use full walls. Set `display.walls` to `"half"` (default) or `"full"` and `display.wall_cut` (metres, default 1.2); The ⋯ menu switches it. Roofs hide in the house view and show in the roof view. |
| **Languages** | English and European Portuguese (`?lang=pt` / `?lang=en`). |

![Editor with the demo flat](docs/screenshot-editor.jpg)

## Setup guide

New houses start with a step-by-step guide. The house builds itself in 3D next to each step (the footprint, walls rising, the roof, then the layers), so you see progress as you go. Progress is saved in the browser: close it and pick up where you left off. Optional steps have **Do this later**, and the step list lets you jump back to anything.

**Connect**
1. **Hosting:** where the app runs (Cloudflare Workers, free; or Docker on a Raspberry Pi or NAS), with the deploy commands, then claim the house with the one-time setup code and a password.
2. **Keys** (optional): OpenRouter, Home Assistant URL and token, and where to get each. Stored as platform secrets, never in the repo or the profile.

**The house**
3. **Location:** search or tap the map (OpenStreetMap) to pin the house; time zone.
4. **Floor plans:** upload a PNG, JPG or PDF per floor, mark a known distance to set the scale, then either
   - **Draft with AI:** a vision model on OpenRouter traces walls, rooms, doors and windows; you correct the draft in the editor, or
   - **Draw by hand** in the editor over the image, or start from a plain rectangle.
5. **Rooms:** names, types and ceiling heights.
6. **North:** rotate the arrow to match the plan's north.
7. **Aerial view** (optional): your own north-up image, or Esri World Imagery live (never stored). Google imagery is not supported: its terms don't allow storing it.
8. **Walls:** half height (recommended) or full, and where the cut sits.
9. **Roof and terrain.**

**Layers** (each optional): plants, Wi-Fi, Home Assistant devices, solar panels, cameras; each says what it needs and what comes next.

**Finish:** review and save. The house then lights up one layer at a time and you land in the app.

Everything can be changed later from the **Edit** button (2D editor) or the **⋯** menu (setup guide).

## Privacy

- **Your storage only.** The profile, images, password hash and secrets live in your Cloudflare KV namespace or your Docker volume.
- **No telemetry**, no analytics, no third-party scripts. A strict Content-Security-Policy only allows map tiles (OpenStreetMap, Esri), geocoding (Nominatim), OpenRouter and Open-Meteo.
- **Rounded location:** the optional weather forecast (Solar panel, off by default) sends Open-Meteo only rounded coordinates (2 decimals, about 1 km).
- **Images are re-encoded** in the browser before upload, which strips EXIF and GPS tags.
- **Scrubbed export** (⋯ → Export): removes the location, aerial image, plans, SSIDs, survey points, Home Assistant entity IDs and names, so you can share a layout safely.
- **Floor plans go to OpenRouter only** when you press "Draft with AI", using your own key.
- The public demo has no storage at all. If you paste your own OpenRouter key there, it stays in that browser tab (sessionStorage) and goes straight to OpenRouter.

## Deploy on Cloudflare (free plan)

You need a Cloudflare account (free) and Node 20+.

```sh
git clone https://github.com/<you>/house-twin && cd house-twin
npx wrangler@4 login
npx wrangler@4 kv namespace create TWIN        # copy the id into wrangler.jsonc
npx wrangler@4 secret put SETUP_CODE           # any long random string; you type it once in the wizard
npm run cf:deploy
```

Open the `*.workers.dev` URL it prints and follow the wizard. Optional keys:

```sh
npx wrangler@4 secret put OPENROUTER_API_KEY   # AI floor-plan draft
npx wrangler@4 secret put HA_BASE_URL          # e.g. https://ha.example.com (must be reachable from Cloudflare)
npx wrangler@4 secret put HA_TOKEN             # Home Assistant long-lived access token
```

If Home Assistant sits behind Cloudflare Access, also set `CF_ACCESS_CLIENT_ID` and `CF_ACCESS_CLIENT_SECRET` (a service token scoped to that one application).

Notes:
- Storage is Workers KV (free tier: 1 GB, 1,000 writes a day, which is plenty). Images up to 8 MB each.
- Want the house visible without a password (read-only)? Set the var `PUBLIC_VIEW = "1"`.
- Your own read-only demo: `npm run cf:deploy:demo` (uses `wrangler.demo.jsonc`, no storage, no secrets).

## Deploy with Docker (Raspberry Pi or any server)

```sh
git clone https://github.com/<you>/house-twin && cd house-twin
docker compose up -d --build
docker compose logs house-twin | grep "setup code"
```

Open `http://<pi>:8787`, enter the setup code and choose a password. Data lives in `./data` (back it up). The image is `node:22-alpine` with no npm dependencies, and works on arm64 and amd64.

Keys can be saved from the wizard (written to `/data/secrets.env`, mode 600) or set as environment variables in `docker-compose.yml`. On the same machine as Home Assistant, `HA_BASE_URL=http://homeassistant.local:8123` usually works.

Expose it outside your network with Tailscale, a Cloudflare Tunnel or a reverse proxy with HTTPS. Session cookies are marked `Secure` automatically when served over HTTPS.

Without Docker: `npm start` (owner mode) or `npm run demo` (demo), with Node 20+.

## The house profile

A single versioned JSON document (`schema: "house-twin/profile"`, `version: 1`). Units are metres, in a plan frame where x points right and y points down. `location.bearing_deg` is the compass bearing of the plan's +x axis; the wizard sets it from the north arrow.

```jsonc
{
  "schema": "house-twin/profile", "version": 1,
  "name": "My house", "locale": "en",
  "location": { "lat": 0, "lon": 0, "timezone": "Europe/Lisbon", "bearing_deg": 90 },
  "site": { "terrain": { "type": "flat" }, "aerial": null },
  "floors": [{ "id": "f0", "name": "Ground floor", "elevation": 0, "height": 2.7,
    "walls": [{ "id": "w1", "a": [0, 0], "b": [10, 0], "thickness": 0.3 }],
    "rooms": [{ "id": "r1", "name": "Living room", "type": "living", "polygon": [[0,0],[10,0],[10,8],[0,8]] }],
    "openings": [{ "id": "o1", "wall": "w1", "type": "window", "offset": 2, "width": 1.5, "sill": 0.9, "height": 1.2 }] }],
  "roofs": [{ "id": "roof1", "floor": "f0", "type": "gable", "pitch_deg": 30, "overhang": 0.4, "ridge": "x", "outline": [[0,0],[10,0],[10,8],[0,8]] }],
  "modules": { "plants": { "enabled": true, "items": [] } }
}
```

Opening `type` is `door`, `sliding`, `window`, `garage` or `opening`. Hinged doors take optional `"swing": "in" | "out"` (towards the inside of the floor outline; on interior walls "in" is the left of the wall direction) and `"hinge": "left" | "right"` (seen from the side the door opens to).

Around the house, `site.features` takes `sunken` (cuts the lawn, adds retaining walls), `paving`, `ramp` (a path with a width and start/end heights), `wall` and `gate` (optionally with a Home Assistant `cover.*` entity):

```jsonc
"site": { "features": [
  { "type": "sunken", "polygon": [[0,9],[8,9],[8,14],[0,14]], "y": -2.9, "open_edges": [0] },
  { "type": "ramp", "path": [[8,11],[14,11],[18,6]], "width": 3.4, "y0": -2.9, "y1": -0.2 },
  { "type": "gate", "a": [18,4], "b": [18,8], "y": -0.2, "height": 1.8, "style": "sliding", "entity_id": "cover.gate" }
] }
```

Sloped ground: `paving` and `sunken` take `vertex_y` (one height per polygon point), so a driveway, a ramp of any shape or a green bank can be drawn as a polygon. `sunken` with `"floor": false` only cuts the lawn and builds retaining walls (from each point's `vertex_y` up to 0); other features then draw the floors.

Floors built from a 3D model (`floors[].model`) can drop CAD extras such as a garden slab or a pool with `"crop": { "x0": -14, "y0": -8, "x1": 14, "y1": 3.4, "min_h": -0.5 }` (plan metres; meshes reaching outside are hidden). Their walls are not drawn, but they still feed the Wi-Fi prediction: in the editor, "Detect walls from the model" slices the model at 1.2 m and marks walls with an outdoor side as exterior (`"exterior": true`).

See `web/demo/profile.json` for a complete example (an apartment) and `test/fixtures/sample-house.json` for a two-storey house that uses every module and `web/profile/profile.js` for validation. A sample plan image to try the wizard with is in `examples/`.

## Architecture

- `web/`: the app. Plain ES modules, no build step; three.js r170 is vendored in `web/vendor/` (MIT).
  - `engine/`: procedural 3D (`build3d.js`), sun position and irradiance (`sun.js`), sun exposure by ray casting (`exposure.js`), viewer.
  - `modules/`: one file per module (sun, plants, wifi, homeassistant, solar, cameras, furniture). Each exports a panel, 3D overlays and editor items.
  - `vendor/pdfjs/`: pdf.js 4.10 (Apache-2.0) to render PDF plans in the browser.
  - `editor/`: the 2D editor. `wizard/`: the setup guide (`wizard.js`) and its live 3D preview (`preview.js`).
- `server/`: one API (`core.js`) shared by the Cloudflare Worker (`worker.js`, KV storage) and the Node server (`node.js`, file storage).
  - Auth: PBKDF2 password hash, HMAC-signed HttpOnly SameSite=Strict session cookie, login rate limit, same-origin check on writes.
  - The Home Assistant proxy only allows a short list of services (lights, switches, fans, scenes, scripts, media, climate on/off, covers with an explicit confirmation, automations on/off/run). Automations it writes are limited to a simple, validated subset and it refuses to change automations made in HA itself.

## Development

```sh
npm run demo            # http://localhost:8787 with the demo flat
npm test                # unit tests
npm run headers         # regenerate CSP hashes after editing web/index.html
npm run cf:dev          # local Cloudflare runtime
```

### Keeping personal data out of your fork

`scripts/privacy-guard.mjs` blocks commits that contain API keys or tokens, private keys, private file types, or any string from **your own denylist** (your address, coordinates, Wi-Fi names, email, domain…). The denylist is never committed:

```sh
git config core.hooksPath .githooks
export HT_DENYLIST_FILE=~/.config/house-twin/denylist.txt   # one string per line, outside the repo
```

In GitHub Actions, add the same list as a repository secret named `HT_DENYLIST`. CI also runs gitleaks over the full history.

Your real house profile should not live in a public fork: keep it in your deployment's storage (KV or the Docker volume), or in a separate private repository.

## Limitations

- Roofs are generated per rectangle of the top floor's outline; complex roofs (dormers, valleys between different heights) need a custom `.glb`.
- Terrain is flat or a single slope; level changes around the house are modelled with `site.features` (sunken areas, ramps).
- The AI draft is a starting point. Expect to fix a few walls and openings in the editor.
- Wi-Fi prediction is a simple path-loss model; calibrate it with a few measurements.

## Em português

O house twin é um gémeo digital da sua casa, para fazer fork e alojar por sua conta: grátis no Cloudflare Workers ou em Docker num Raspberry Pi. A partir das plantas dos pisos em 2D (imagem ou PDF, desenhadas à mão ou com rascunho por IA) gera a casa em 3D, mostra o sol direto em cada divisão ao longo do dia e junta plantas, Wi-Fi, Home Assistant, painéis solares e câmaras. Tudo fica numa só vista 3D, com os pisos juntos ou separados (e um piso em foco com um clique), com camadas que pode mostrar ou ocultar e um painel de detalhes que abre quando precisa; as paredes ficam a meia altura para se ver o interior. Um guia passo a passo ajuda a configurar a casa e pode ser retomado mais tarde. Os dados ficam no seu armazenamento, sem telemetria. A interface está em português europeu (`?lang=pt`). As instruções de instalação acima aplicam-se tal e qual.

## Licence

MIT. See [LICENSE](LICENSE). Map data © OpenStreetMap contributors; imagery © Esri and its providers when you turn it on.
