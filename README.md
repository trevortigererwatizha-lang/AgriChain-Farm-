# AgriChain Farm Portal

A Django 5.x + PostgreSQL (SQLite fallback) farmer/customer marketplace with an append-only hash-chain ledger and lightweight statistical demand forecasting.

## Quick Start
```bash
python -m venv .venv
.venv\Scripts\activate      # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python scripts/setup_local.py --seed
python manage.py runserver
```

Demo logins (password `demo12345`):
- Admin: `admin`
- Auditor: `auditor1`
- Farmers: `farm_mazowe`, `farm_nyanga`, `farm_gweru`, `farm_marondera`, `farm_chipinge`, `farm_newbie` (pending verification)
- Customers: `tendai`, `rudo`, `chipo`, `nyasha`, `tariro`, `farai`, `blessing`, `grace`

## Commands
- `pytest` — run test suite
- `python manage.py verify_ledger` — verify the hash chain
- `python manage.py anchor_ledger` — append head block hash to `anchors.log`
