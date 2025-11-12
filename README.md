# Chat-App-Test
[README.md](https://github.com/user-attachments/files/23488130/README.md)
# Parcel Visualizer — Agent-built MVP (Starter Repo)

Paste an APN + County → get a highlighted parcel image (No‑Crop, Focused, or Marketing Sheet) with your brand defaults (neon green #00FF00 border ≈1% of shortest edge).

This repo is a *working starter* with:
- **Backend (FastAPI)** for APN normalization, ESRI FeatureServer queries, and PNG/PDF image rendering.
- **Lightweight Frontend (static HTML+JS)** that calls the backend.
- **Agent Orchestrator (optional)** using Crew-style roles to help extend the code automatically.
- **Docker Compose** for one-command local run.
- **Sample GeoJSON** so you can test render without live county connections.

> ⚠️ County ESRI endpoints vary. This MVP ships with a small, editable `COUNTY_CONFIG` map and a **sample polygon**. Replace placeholders with your target counties’ FeatureServer `layer_url` and `apn_field` when ready.

---

## Quick start

### 1) With Docker (recommended)
```bash
# from repo root
docker compose up --build
```
Open **http://localhost:8080** in your browser.

### 2) Bare-metal (Python 3.11+)
```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```
Then open **frontend/index.html** in your browser (or serve it). Frontend expects backend at `http://localhost:8000` by default.

---

## What works right now (no internet needed)
- **Render from sample GeoJSON** (pretend parcel) in three modes:
  - **No‑Crop** (keeps original image frame; shows parcel overlay)
  - **Focused** (tight bbox + padding slider)
  - **Marketing Sheet** (map + title/APN/size/coords/QR placeholder + legal disclaimer)
- **Neon-green border (#00FF00)** sized ~1% of shortest side by default.
- **Area & centroid** computed; printed on marketing sheet.
- **CSV batch** API stub that returns a ZIP plan (ready to implement queue).

> Basemaps/tiles are **optional** and off by default in MVP. You can wire a static-map URL in `renderer.py` if you have a tile key (MapTiler/Mapbox/ESRI Static Map).

---

## Hooking up real counties (ESRI)
Edit **`backend/gis/esri_connector.py`** → `COUNTY_CONFIG`. For each county add:
- `layer_url`: the FeatureServer/MapServer layer endpoint (e.g., `.../FeatureServer/0`)
- `apn_field`: the field name holding APNs (varies by county, e.g., `AIN`, `APN`, `APN_NUM`)
- Optional: `where_template` if APNs need formatting.

Then call the API:
```
POST /api/parcel/by_apn
{ "county": "la", "apn": "1234-567-890" }
```
You’ll get GeoJSON geometry (if county search is public), which can be sent to `/api/render`.

---

## Green Border Rule (your default)
- Border color: **#00FF00** (neon green)
- Border thickness: **~1% of the shortest image edge**
- Always on by default. Toggle in payload: `"border": true/false`.

---

## Endpoints (summary)
- `GET  /health`
- `POST /api/normalize_apn` → `{ county, apn }` → `{ normalized, display }`
- `POST /api/parcel/by_apn` → `{ county, apn }` → `GeoJSON` (requires county config)
- `POST /api/render` → `{ mode, style, geojson, padding_ft? }` → **PNG** (bytes)
- `POST /api/render/marketing_sheet` → `{ meta, style, geojson }` → **PNG** (bytes)
- `POST /api/batch/zip` → `{ rows:[{apn, county, mode, ...}] }` → **(stub)**

See **`frontend/index.html`** for working examples.

---

## Agents (optional but fun)
Inside **`agents/`** you’ll find:
- `crew.yaml` → roles (Product, GIS, Backend, Frontend, QA)
- `run.py` → minimal runner scaffold (uses OpenAI + CrewAI-style flow)
- `prompts/` with role prompts

> The agents can take a task like “add Riverside County” and generate a PR. Wire them to your Git provider and CI when ready.

---

## Roadmap you can hand to the agents
- ✅ MVP (this repo)
- ⏭ County connectors (LA/Kern/Riverside)
- ⏭ Static-map basemap option (MapTiler or ESRI)
- ⏭ CSV batch with background queue + ZIP download
- ⏭ Vector export (KML/SHP/SVG) for designers
- ⏭ Chrome extension: detect APN on county pages → “Render with PV”

---

## License
MIT for the starter; check county terms for data usage. Always include: *“Not a legal survey. For marketing only.”*
