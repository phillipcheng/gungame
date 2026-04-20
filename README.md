# gungame

**Gun Game 2.0** — a 2-player local-arena weapon race. First slayer to kill with the KNIFE wins.

## Layout

- `server.js` — authoritative Node simulation (exports `{ Game }`)
- `client.js` — browser renderer, served at `/games/gungame/client.js`
- `meta.js` — registration metadata (defaultexported)
- `constants.js`, `util.js` — weapons / arena / helpers shared by server + client
- `seed.html` — single-file HTML version used by the platform's Dev Studio

## Platform contract

The rhettgames-platform discovers this repo by dropping it at `games/gungame/`
(typically as a submodule). It expects:
- `meta.js` → default-exports `{ id, name, minPlayers, maxPlayers, tickHz, sendHz, clientModule }`
- `server.js` → exports a `Game` class with `tick`, `snapshot`, `setInput`, etc.
- `client.js` → default-exports an `init(ctx)` module, served to the browser.

## Development

Clone the platform (which has this as a submodule), run `npm start`. Or edit
this repo standalone and deploy as a submodule update.
