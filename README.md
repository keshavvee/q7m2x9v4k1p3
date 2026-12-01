# static bundle

A single-page build. Open `index.html` and it resolves the player it talks to
from `tunnel.json` in the same directory.

- `index.html` — the page.
- `tunnel.json` — `{"url": "..."}`, refreshed by `.github/workflows/refresh.yml`
  every ten minutes from the source bundle.
- `.env.example` — documents the server-side variables. Nothing here reads it.

No secrets are committed. `tunnel.json` carries a public hostname only.
