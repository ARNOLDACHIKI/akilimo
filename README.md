# Akilimo — Local Development & API Reference

This README describes how to run the backend and frontend locally and documents the main API endpoints used by the frontend. The project uses the dataset `Market Prices.xlsx` (in the `backend/` folder) as the single source of truth for market data and analysis.

## Prerequisites

- Python 3.8+ and pip
- Node.js 18+ and a package manager (pnpm recommended, npm supported)
- For backend dataset handling: `pandas`, `numpy`, `openpyxl` (or see quick install below)

## Backend — Run locally

1. Open a terminal and go to the backend folder:

```bash
cd /home/lod/Downloads/akilimo/backend
```

2. (Optional) Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

3. Install Python dependencies. If `requirements.txt` is not present you can install the minimal set directly:

```bash
pip install flask pandas numpy openpyxl flask-cors
```

- `flask-cors` is optional but recommended during frontend development when the frontend runs on a different origin.
- If you plan to enable more advanced forecasting, install Prophet (optional):

```bash
pip install prophet
```

4. Start the backend (example uses port `5000`):

```bash
FLASK_PORT=5000 FLASK_ENV=development FLASK_HOST=127.0.0.1 python3 wsgi.py
```

- The backend will try to register `app.routes.market_intelligence` if present and expose the `/api/v1/market` endpoints.
- If you need a different port, change `FLASK_PORT` accordingly.

## Frontend — Run locally

1. Open a second terminal and go to the frontend folder:

```bash
cd /home/lod/Downloads/akilimo/frontend
```

2. Install dependencies (pnpm preferred if lockfile present):

```bash
pnpm install    # or `npm install` if you use npm
```

3. Set the backend URL env var and start the dev server:

```bash
export NEXT_PUBLIC_BACKEND_URL=http://127.0.0.1:5000
pnpm dev         # or `npm run dev`
```

- The frontend reads `NEXT_PUBLIC_BACKEND_URL` and calls the API endpoints listed below.

## Quick smoke-test (curl)

Replace host/port if you used different values:

```bash
# List available crops (values come from Market Prices.xlsx)
curl -s "http://127.0.0.1:5000/api/v1/market/available_crops" | jq

# List locations (counties -> markets, markets -> crops)
curl -s "http://127.0.0.1:5000/api/v1/market/locations" | jq

# Calculate market net values (POST) - supply a crop name exactly as returned by available_crops and an origin county from locations
curl -s -X POST "http://127.0.0.1:5000/api/v1/market/net_value" \
  -H 'Content-Type: application/json' \
  -d '{"crop_name":"Tomatoes","origin_county":"Nakuru"}' | jq

# Fetch dataset summary
curl -s "http://127.0.0.1:5000/api/v1/market/summary" | jq
```

## API Endpoints (summary)

All endpoints return JSON. The frontend depends on the endpoints below.

- GET `/api/v1/market/available_crops`
  - Description: Returns an array of crop names present in `Market Prices.xlsx`.
  - Response: `[{"crop_name": "Tomatoes"}, ...]` or simply an array of strings.

- GET `/api/v1/market/locations`
  - Description: Returns mappings derived from the dataset: `counties`, `markets_by_county`, `crops_by_market`.
  - Response example:
    {
      "counties": ["Nakuru","Kisii",...],
      "markets_by_county": {"Kisii": ["Nyakoe","Suneka"], ...},
      "crops_by_market": {"Nyakoe": ["Tomatoes","Cabbages"], ...}
    }

- GET `/api/v1/market/summary` (optional query `?crop_name=...`)
  - Description: Returns dataset-level summary metrics used by the UI: `total_records`, `unique_crops_count`, `latest_date`, `top_crops`, `volatility_by_crop`, `top_markets`.
  - Query params: `crop_name` (optional) — returns summary filtered by the crop.
  - Response example:
    {
      "total_records": 12345,
      "unique_crops_count": 48,
      "latest_date": "2025-11-30",
      "top_crops": [{"crop_name":"Tomatoes","count":3450}, ...],
      "volatility_by_crop": {"Tomatoes": 0.25, ...},
      "top_markets": [{"market":"Nyakoe","avg_price":120.5}, ...]
    }

- POST `/api/v1/market/net_value`
  - Description: Core endpoint used by the Market search form. Computes per-market average prices, transport heuristics, trend signals, oversupply risk and a conservative `net_value_per_kg` for each market.
  - Request body (JSON):
    - `crop_name` (string, required) — must exactly match a value from `/available_crops`
    - `origin_county` (string, required) — must be one of the counties returned in `/locations`
    - `origin_market` (string, optional) — if provided, the endpoint may compute more precise transport costs
  - Response example:
    {
      "markets": [
        {
          "market": "Nyakoe",
          "avg_price_per_kg": 120.0,
          "net_value_per_kg": 96.0,
          "price_range": "80.0-120.0 KES/kg",
          "trend": "rising",
          "oversupply_risk": "Medium",
          "expected_harvest": 5000,
          "farmers_in_area_est": 120
        },
        ...
      ],
      "best_market": { ... }
    }

- POST `/api/v1/market/forecast_price`
  - Description: Lightweight forecast endpoint used for expected future price/havest estimate. It uses dataset price history. Forecasting is intentionally lightweight; for heavier models install Prophet and enable it.
  - Request body: `{ "crop_name": "Tomatoes", "market": "Nyakoe" }`

- GET `/api/v1/market/diagnostic`
  - Description: (If present) returns basic diagnostic data about dataset loading and cache state.

- GET `/api/v1/farmer/profile`
  - Description: (Optional) Returns mock or stored farmer profile data for authenticated users. Frontend will try to fetch this after login if available.

- GET `/api/v1/farmer/inbox`
  - Description: (Optional) Returns farmer messages/notifications used for UI enrichment.

## Important Notes & Constraints

- The UI restricts inputs (crop names, counties, markets) to values returned by the dataset-driven endpoints. Provide exact crop names (watch pluralization/casing).
- All dataset-derived signals (trend, oversupply risk, expected harvest) are computed from `Market Prices.xlsx` on demand. This keeps computations light and reproducible.
- If the frontend is running from a different machine or port, ensure `FRONTEND_URL` in the backend config or `flask-cors` origins allow your frontend origin.

## Troubleshooting

- If you see "No price data found for crop: <name>", verify the crop name by calling `/api/v1/market/available_crops` and use that exact value.
- If CORS errors occur in the browser, install `flask-cors` in the backend virtualenv and restart the backend.
- If startup fails due to an occupied port, set `FLASK_PORT` to an available port.

## Next steps (suggested)

- Add a `requirements.txt` with pinned backend dependencies and a `README-frontend.md` with common troubleshooting steps for the frontend environment.
- Optionally add detailed integration tests that start both backend and frontend for end-to-end checks.

---

If you want, I can now start the backend and frontend here and run a quick smoke test (I will use port `5000` for the backend). Which package manager do you prefer for the frontend? (pnpm or npm)# akilimo
