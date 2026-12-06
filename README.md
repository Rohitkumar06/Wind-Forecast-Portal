# Wind Forecast Intelligence — Full Stack 

A pilot dashboard for evaluating UK national wind generation forecasts against actual wind output for January 2026. Built with React + Vite, Python + FastAPI, and Docker Compose.

> **Important methodology note:** The challenge says decisions are made one day before delivery, but does not specify the exact trading decision time. This app makes the assumption explicit and configurable: for each delivery day it selects the latest forecast published before the chosen cutoff on the previous day (default 12:00 UK time). Confirm the cutoff with the trading team before using the results for operational decisions.

## Features

- Elexon FUELHH actual generation and WINDFOR forecast data.
- National wind generation comparison at 30-minute intervals.
- Latest eligible forecast chosen by publication time relative to a day-ahead cutoff.
- MAE, WAPE, mean forecast bias, and matched-interval coverage.
- Time-series charts, forecast publication log, date filters, CSV export.
- Clearly labelled synthetic demo mode for UI exploration if API access is unavailable.
- Docker Compose local environment.

## Run with Docker

Requires Docker Desktop / Docker Engine with Compose.

```bash
docker compose up --build
```

Then open:

- Frontend: http://localhost:5173
- Backend health: http://localhost:8000/api/health
- API docs: http://localhost:8000/docs

To stop: `Ctrl+C`, then `docker compose down`.


## Metrics

- **MAE (MW):** mean of `abs(forecast - actual)` across matched intervals.
- **WAPE (%):** sum of absolute errors divided by sum of actual generation, multiplied by 100.
- **Mean bias (MW):** mean of `forecast - actual`; positive values mean over-forecasting.
- **Coverage (%):** matched forecast/actual intervals divided by requested intervals.

Missing data is kept as missing and excluded from error metrics; it is not silently imputed.

## Data sources

- Elexon FUELHH dataset stream: `https://bmrs.elexon.co.uk/api-documentation/endpoint/datasets/FUELHH/stream`
- Elexon WINDFOR dataset stream: `https://bmrs.elexon.co.uk/api-documentation/endpoint/datasets/WINDFOR/stream`
- API base: `https://data.elexon.co.uk/bmrs/api/v1`

## Deployment

The app is prepared for container-based deployment. The challenge asks for Vercel.

- **Frontend:** deploy `frontend/` to Vercel and set `VITE_API_URL` to the public backend URL.
- **Backend:** deploy the `backend/` Dockerfile to a compatible host (or Heroku container stack) and set `CORS_ORIGINS` to the deployed frontend origin.
- Configure frontend/backend URLs and test `/api/health` plus `/api/analysis` from an incognito browser before submission.


## Known limitations / next steps

1. Confirm the decision cutoff with the customer and align it with the actual day-ahead trading workflow.
2. Validate Elexon query semantics and historical forecast coverage for January 2026 end-to-end.
3. Add automated tests around timezone boundaries, publication-time selection, missing records, and metric calculations.
4. Add caching and pagination / background ingestion for larger date windows.
5. Configure production CORS, HTTPS, monitoring, and deployment environment variables.
