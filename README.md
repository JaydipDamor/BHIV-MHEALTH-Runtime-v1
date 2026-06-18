# BHIV MHEALTH Runtime — Task 3

> NOT a medical decision engine. For research and intelligence participation only.

## Quick Start (< 5 minutes)

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Then open:
- **Dashboard**: http://localhost:8000/dashboard
- **API Docs**: http://localhost:8000/docs

## Run Tests

```bash
python -m pytest tests/ -v
# 25 passed
```

## Upload a Dataset

```bash
curl -X POST http://localhost:8000/dataset/upload \
  -F "file=@your_data.csv" \
  -F "dataset_name=My Dataset" \
  -F "dataset_license=MIT" \
  -F "default_source=wearable"
```

Supported CSV columns (auto-detected):
- `signal_type` — heart_rate / spo2 / glucose / blood_pressure / temperature / respiratory / lab_result / activity / mobility / research_signal
- `source` — wearable / clinical / citizen / laboratory / research / ehr
- `bpm` / `mg_dl` / `celsius` / `percentage` / `systolic` / `diastolic` / `value`
- `recorded_at` / `timestamp` — ISO-8601 datetime
- `subject_id` / `patient_id`

## Key Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/dataset/upload` | Upload CSV/JSON dataset |
| GET | `/dataset/list` | List all datasets |
| GET | `/signal/search` | Search signals (type/outcome/severity/dataset) |
| GET | `/trace/{id}` | Full signal + classification |
| POST | `/replay/{id}` | Replay single signal |
| POST | `/replay/dataset/{id}` | Replay entire dataset |
| GET | `/replay/log` | Replay history |
| GET | `/dashboard` | Live HTML dashboard |
| GET | `/dashboard/summary` | Dashboard JSON |

## Project Structure

```
bhiv_mhealth/
├── app/
│   ├── main.py              # FastAPI entry point
│   ├── classifier/engine.py # Deterministic classifier (from Task 2)
│   ├── database/db.py       # SQLite persistence layer
│   ├── ingestion/ingest.py  # CSV/JSON ingestion engine
│   ├── replay/service.py    # Replay service
│   ├── dashboard/template.py # HTML dashboard renderer
│   └── schemas/             # Pydantic models + enums
├── configs/thresholds.json  # All classifier thresholds
├── tests/test_runtime.py    # 25 tests
└── bhiv_mhealth.db          # SQLite DB (auto-created on startup)
```
