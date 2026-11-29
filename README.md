# VOXORA 2.0 — National Civic Voice DPI

Voice-first public grievance and civic accountability for Bharat. **Your Voice Can Fix Your City.**

## Quick start (one command)

Requires [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
docker compose up -d
```

Then open **http://localhost:3000**. The folder is served as-is, so `index.html` loads at `/`.

Stop it with:

```bash
docker compose down
```

## No secret keys required

The demo runs entirely in the browser with built-in APIs (Web Speech API, SpeechSynthesis, HTML5 Canvas, IndexedDB/LocalStorage). You don't need any API keys.

`.env.example` lists optional variables. Copying it to `.env` is optional:

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | Port the demo is served on |
| `BHASHINI_API_KEY` | `optional_not_required_for_demo` | Reserved for a future production BHASHINI ASR/NMT integration |

## Without Docker

Any static server works, for example:

```bash
python -m http.server 3000
```

## Files

| File | What it is |
|---|---|
| `index.html` | The VOXORA app (served at `/`) |
| `pitch-deck.html` | 7-slide pitch deck. Open it, then Ctrl+P → Save as PDF (Landscape, Margins: None, Background graphics on) |
| `docker-compose.yml` | One-command local server on port 3000 |
| `.env.example` | Optional variables; no secrets required |

> Speech recognition works best in Chrome or Edge. Browsers allow microphone access on `http://localhost`, so the Docker setup works for voice capture.
