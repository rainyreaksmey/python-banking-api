# Python Financial API

Final project recreated from the supplied tutorial video. It uses Flask and
SQLite to provide a persistent account balance, safe deposits and withdrawals,
and a complete transaction history.

## Setup on macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
python3 app.py
```

Open <http://127.0.0.1:5000> after the server starts.

> The activation filename is `activate`, not `active`.

## API routes

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/` | API information |
| `GET` | `/api/account` | Read the account and balance |
| `POST` | `/api/deposit` | Add money to the balance |
| `POST` | `/api/withdraw` | Withdraw money safely |
| `GET` | `/api/transactions` | List newest transactions first |

The demo account is `ACC-1001`, belongs to `Rainy Reaksmey`, uses USD, and
starts with a balance of `1000.00`.

## Example requests

```bash
curl http://127.0.0.1:5000/api/account

curl -X POST http://127.0.0.1:5000/api/deposit \
  -H "Content-Type: application/json" \
  -d '{"amount":"250.00"}'

curl -X POST http://127.0.0.1:5000/api/withdraw \
  -H "Content-Type: application/json" \
  -d '{"amount":"33.50"}'

curl http://127.0.0.1:5000/api/transactions
```

## Run the tests

```bash
python3 -m unittest -v
```

The `finance.db` SQLite file is created automatically beside `app.py`. Delete
that file only when you intentionally want to reset the demo account.
# python-banking-api
