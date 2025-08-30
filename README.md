# Quake PHIVOLCS — v1h4 (Full Project)

FastAPI + Leaflet + Chart.js + three.js app that simulates Philippine earthquakes:
- Satellite basemap + intensity heatmap (PEIS-like)
- Nearest cities/towns pins with PEIS colors + **Event Details** table
- **Aftershock effects** per place (24h/72h expected, P(felt ≥IV) 24h)
- **Seismograph** (acceleration) with P/S arrivals, PGA/PGV/Arias/duration, site class & distance (persistent chart)
- **Shockwave** overlay that **auto-fades** and removes itself
- **3D tectonic plates** visualization with trench, ridge, slab, and labels

## Run
```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# macOS/Linux
# source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
Open http://127.0.0.1:8000 and click on the map to set an epicenter.

## Data
You can replace `overlays/cities.csv` and `overlays/towns.csv` with your full datasets.
Headers required: `name,province,lat,lon` (UTF-8, no BOM). The app includes small fallback lists.
