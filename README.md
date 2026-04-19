# SmogSense — Dynamic Air Pollution Prediction (Simple: Python + MySQL)

A ready-to-run major project that predicts next-hour PM2.5 and shows a simple dashboard.

## Stack
- Python FastAPI backend
- MySQL (with SQLite fallback for quick start)
- ML model (scikit-learn, Random Forest) trained on sample hourly data
- Plain HTML/JS frontend

## Quick Start (Dev with SQLite)
1. Install Python 3.10+
2. Open in VS Code
3. `python -m venv .venv && . .venv/bin/activate` (Windows: `.venv\Scripts\activate`)
4. `pip install -r requirements.txt`
5. `cp .env.example .env` (optional; by default uses SQLite)
6. Run backend: `uvicorn backend.app:app --reload`
7. Open `frontend/index.html` in Live Server (or any static host). Dashboard will fetch from `http://localhost:8000`.

## MySQL Setup
1. Create DB `smogsense`
2. Set `.env`:
```
DATABASE_URL=mysql+pymysql://user:password@localhost:3306/smogsense
```
3. Run: `uvicorn backend.app:app --reload` (it will auto-create tables)

## Train Model (optional)
- Data at `ml/data/air_hourly_sample.csv`
- Train: `python ml/train_pm25.py`
- Model saved to `ml/models/pm25_model.joblib`

## Endpoints
- `GET /api/health`
- `GET /api/locations`
- `POST /api/locations`
- `GET /api/observations?location_id=&from=&to=`
- `POST /api/predict?horizon=60` (body: last observation fields optional)
- `GET /api/predictions?location_id=&limit=50`

## Submission Files
- `docs/abstract.md`
- `docs/report.md`
- Mermaid diagrams in `docs/diagrams/` (DFD, ERD, UML)

## Notes
- For a clean demo, keep the backend running and open the frontend in a browser.
- You can switch to MySQL anytime by editing `.env`.
