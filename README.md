# Mycelium Growth

Computer-vision system for tracking mycelium growth in DDSS buckets. Two projects in one repo: Flask/Python backend serving ML pipelines, Svelte/TypeScript frontend for visualization.

## What it does

Cameras capture timestamped images of mycelium buckets. Backend runs three CV stages on each image:

1. **Segmentation** — YOLO model isolates mycelium from background.
2. **Growth classification** — hybrid VGG16 + custom encoder predicts growth stage (day 0–13).
3. **Clustering** — HDBSCAN over PCA-reduced encoder features groups similar growth states.

Frontend reads run history from PocketBase, calls backend `/predict` and `/cluster`, and renders timelines + cluster donuts with D3.

## Layout

```
.
├── project-mycelium-be-main/   # Flask + Gunicorn + Nginx, ML pipeline
│   ├── flask/                  # app code, tests
│   ├── models/                 # default model weights (.keras / .pkl / .pt)
│   ├── nginx/                  # reverse proxy config
│   └── docker-compose.yaml
└── project-mycelium-fe-main/   # Svelte 5 + Vite + TypeScript
    └── src/
        ├── views/              # routed pages
        ├── components/         # charts, search, run cards
        ├── core/               # PB client, types, D3, utils
        └── stores/             # router, runs store
```

## Backend

Python 3.11. Setup:

```bash
cd project-mycelium-be-main
python3.11 -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r flask/requirements.txt
```

Run dev:
```bash
cd flask && python app.py    # 0.0.0.0:8000
```

Run prod-like (matches Docker):
```bash
cd flask && gunicorn -w 3 -t 60 -b 0.0.0.0:8000 app:app
```

Full stack with Nginx on port 80:
```bash
docker-compose up --build
```

Tests:
```bash
cd flask && pytest
```

### Endpoints

| Method | Path                    | Purpose                              |
|--------|-------------------------|--------------------------------------|
| POST   | `/predict`              | Predict growth stage for one image   |
| POST   | `/cluster`              | Assign image to cluster              |
| POST   | `/upload-data`          | ZIP of experiment images → PocketBase |
| POST   | `/retrain`              | Retrain models from DB training data |
| GET    | `/jobs`                 | List training + upload jobs          |
| GET    | `/retrain/status/<id>`  | Training job status                  |
| GET    | `/upload/status/<id>`   | Upload job status                    |
| GET    | `/health`               | Health + model availability          |
| GET    | `/metadata`             | Project + endpoint metadata          |

Long-running work runs in background threads. Job state lives in process-local dicts — multi-worker Gunicorn means jobs are not shared across workers.

### Model versioning

Default models live in `models/`. Retrains write to `flask/model_versions/<version>/` with `hybrid_model.keras`, `encoder_model.keras`, `hdbscan_clusterer.pkl`, `pca_model.pkl`. Endpoints accept a `version` form field; defaults to `default`.

## Frontend

Node 16+. Setup:

```bash
cd project-mycelium-fe-main
npm install
npm run dev      # Vite on :5173
npm run build
npm run check    # svelte-check + tsc
```

Set `VITE_PB_URL` to PocketBase instance URL (`.env` file).

### Routing

Custom query-string router (not SvelteKit). Routes mapped in `src/stores/router.ts`:

- `?route=home` — run overview
- `?route=detail&...` — single run drill-down
- `?route=predict` — manual image prediction
- `?route=zip` — ZIP upload
- `?route=404` — fallback

### Data

`src/core/pb.ts` — PocketBase singleton. Subscribes to `mycelium` collection for realtime updates.
`src/stores/runs.ts` — runs store + `updateAvailable` flag.
Backend HTTP calls go directly to Flask endpoints.

## Persistence

PocketBase hosted at `mycelium-pb-g4c8fsf0bvetfacm.westeurope-01.azurewebsites.net`, collection `mycelium`. Each record: image file, run index, hour offset, camera angle, predicted day, training-data flag.

## CORS

Backend allowlist hardcoded in `flask/app.py`: `https://OmarSayas.github.io`, `http://localhost:5173`. Add origins there if deploying elsewhere.
