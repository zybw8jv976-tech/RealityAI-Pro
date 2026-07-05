# Reality AI PRO V9 Core

První stabilní základ nové generace Reality AI.

## Obsah
- FastAPI backend
- SQLite databáze
- Plugin scraper architektura
- Mock scraper pro okamžité spuštění
- AI moduly: Ownership, Property condition, Market, Bank, Finance, Investment
- Dashboard
- Excel export
- Railway + Docker konfigurace

## Spuštění

```bash
cd reality_ai_pro_v9_core
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

Otevři:

http://127.0.0.1:8000

Test:

http://127.0.0.1:8000/dashboard?city=Velké Hamry
