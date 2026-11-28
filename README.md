# ChaosPilot demo checkout API

A small FastAPI checkout service for trying [ChaosPilot](https://github.com/AishikMondal/DropTest). It takes an order, calls a payment service and an inventory service, and says whether the order completed.

| Branch | What it does under a payment failure |
| --- | --- |
| `main` | No timeout and no fallback. When payment is slow or down, every order is slow or fails. |
| `fix/payment-timeout` | Gives payment 1.5 seconds. If payment is slow or down, the order is still accepted and the charge is queued to retry. Inventory stays required. |

## Try it in ChaosPilot

1. Sign in with GitHub and open the workspace.
2. Pick this repository and branch `main`, import the commit, and run a **Timeout** fault on **Payment**. Orders fail during the fault.
3. Pick `fix/payment-timeout`, import it, and run the same fault. Orders keep completing.

## What ChaosPilot expects

- `main.py` at the top, exposing a FastAPI `app`.
- `GET /health` and `POST /api/v1/transactions` taking `{"transaction_id": "..."}` and answering `{"status": "completed" | "failed"}`.
- Dependency addresses from the `PAYMENT_URL` and `INVENTORY_URL` environment variables.
- Only `fastapi`, `httpx`, `uvicorn`, `pydantic`, `starlette` and `anyio` in `requirements.txt`.

## Run it locally

```bash
pip install -r requirements.txt
PAYMENT_URL=http://localhost:9001 INVENTORY_URL=http://localhost:9002 uvicorn main:app --port 8100
```
