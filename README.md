# AgriChain

AgriChain is an agricultural supply chain and freight workflow application for six roles: admin, farmer, warehouse manager, buyer, transporter, and driver. It tracks a produce batch from warehouse receipt through order reservation, freight booking, shipment, and buyer delivery decision, and includes on-demand simulated sensor readings and a simulated hash-chained audit ledger.

## Run locally

MongoDB should run as a replica set (`rs0`) so business writes and ledger records commit in the same transaction. (For local development without a replica set, you can set `ALLOW_STANDALONE_DEV=true`, though writes will not be transactional.)

### Backend

```bash
cd backend
python -m pip install -r requirements.txt
cp .env.example .env
python -m uvicorn app.main:app --reload
```

Optional admin setup via CLI:

```bash
cd backend
python -m app.cli create-admin
```

### Frontend

```bash
cd frontend
npm ci
npm run dev
```

The API runs at `http://localhost:8000/api/v1`, Swagger UI at `http://localhost:8000/docs` (in `development`), and the Vite frontend at `http://localhost:5173`.

## Workflow

1. **Batch & Receipt**: A farmer creates a batch, and a warehouse manager records receipt (`received = accepted + damaged + rejected`). Inventory tracks `accepted_kg` and `available_kg`.
2. **Orders**: A buyer creates an order. Accepting it atomically reserves `available_kg`; rejecting or cancelling an accepted order releases the reservation.
3. **Freight & Shipment**: A buyer creates a freight booking, a transporter quotes, and the buyer or farmer accepts. The transporter creates a shipment and assigns an available vehicle and driver in one transaction.
4. **Transit**: Loading, dispatch, transit, arrival, and out-for-delivery follow the shipment state machine. The assigned driver can append checkpoints while in transit.
5. **Delivery Decision**: The buyer confirms or rejects delivery. Confirmation records delivered, damaged, and missing quantities matching loaded weight, finalizes the shipment and order, releases vehicle and driver, and appends a ledger block in one transaction.

## Authentication

Each browser tab can sign in independently. A non-secret session selector in `sessionStorage` identifies a server session backed by a session-specific `HttpOnly` credential, while short-lived access JWTs stay in memory and renew automatically (15-minute access token, 2-hour idle timeout, 12-hour absolute timeout by default).
