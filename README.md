# Vantage operations server

A small Express API with two jobs: the Owner's transportation pricing, and the live Mongo Health view in Admin. It is separate from the main server, `vantage-movers-server`, which owns leads, bookings, cancellations, sheets and Granot.

- **Find the code:** [implementation map](docs/code-map.md).
- **Pricing:** [start here](docs/pricing/README.md).
- **Mongo Health:** [contract and limits](docs/mongo-health.md).
- **Settings:** [environment names](docs/environment.md).

Live at https://vantage-operations-server.vercel.app, Vercel project `vantage-operations-server`.

## Is pricing switched on?

The code and the Admin page are built. The extension screen is in the published extension, but its source is lost ([details](docs/pricing/EXTENSION.md)). Rates and the on/off switch are data, so check them in Admin → Setup → [Transportation pricing](https://vantage-admin-rho.vercel.app/setup/transportation-pricing). It was released switched off with no rates.

## Database

It uses the same Atlas database as the main server, `vantagemovers`. It writes only its own four `moving_pricing_*` collections. Mongo Health reads database statistics, never business records.

## Run it locally

Use Node 22 and pnpm 10.13.1.

```powershell
pnpm install
pnpm dev:stack   # API on port 3001 with its own local MongoDB; reads no .env
pnpm check       # types and offline tests
```

Details: [local stack](docs/local-development.md).

## Routes

| Route | Who | What |
| --- | --- | --- |
| `GET /`, `GET /health` | Anyone | Banner and liveness |
| `GET /api/v1/health/ready` | `x-api-secret` | Connects to MongoDB and pings it |
| `POST /api/v1/pricing/calculate` | Extension User with Owner or Sales, or a signed Owner | One price from the active rates |
| `/api/v1/pricing/*` (the rest) | Signed Owner, through Admin | Rates, drafts, history, on/off |
| `/api/v1/mongo-health/*` | Signed Owner, through Admin | Database statistics |

`x-api-secret` opens the readiness check only. It never opens pricing, and must never reach a browser or the extension.

## Deploy

A Git push does not deploy. With the owner's approval, from a clean checkout of `main`:

1. Note the live deployment's ID, so you can go back: `pnpm exec vercel inspect vantage-operations-server.vercel.app`.
2. Build without switching traffic: `pnpm exec vercel deploy --prod --skip-domain`.
3. Check `/health` on the new address, then switch: `pnpm exec vercel promote <new deployment ID>`.
4. Open Admin → Setup → Transportation pricing. If it loads, the service reaches its database.

To roll back, promote the ID from step 1.
