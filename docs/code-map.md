# Operations API implementation map

This repository owns transportation pricing and the Owner's live Mongo Health view. The main server still owns Lead intake, Booking and Cancellation, Granot automation and webhooks, Master Sheets and document retirement. Both APIs use the existing Atlas database in production. Operations owns writes to the four `moving_pricing_*` collections. Mongo Health reads database metadata across the shared database. [Database ownership](DATABASE-DECISION.md)

## HTTP entry points and infrastructure

| Entry point | Implementation |
| --- | --- |
| Vercel and local HTTP | [`api/index.ts`](../api/index.ts) exports the Express app from [`src/app.ts`](../src/app.ts). [`ops/dev-server.ts`](../ops/dev-server.ts) listens locally. [`vercel.json`](../vercel.json) rewrites to one 60-second function and defines no cron or queue triggers. |
| `GET /` and `GET /health` | Public banner and liveness in [`createApp`](../src/app.ts), without a Mongo connection. |
| `GET /api/v1/health/ready` | [`requireApiSecret`](../src/middleware/require-api-secret.ts) handles `x-api-secret`. [`createDatabaseReadinessCheck`](../src/db.ts) connects lazily and pings. A missing configuration or unreachable database returns 503, and a missing or invalid secret returns 401 when configured. |
| Configuration and connection | [`readConfig`](../src/config.ts) chooses the database by `TEST_MODE` and rejects the production database name in test mode. [`createMongoConnection`](../src/db.ts) connects on demand with a five-connection cap, `autoCreate: false` and `autoIndex: false`. See [environment names](environment.md). |

## Transportation pricing

Routes under `/api/v1/pricing` enter [`pricingRouter`](../src/services/pricing/router.ts). [`authenticate`, `verifyAdmin` and `allowedTarget`](../src/services/pricing/auth.ts) bind signed Owner assertions to the `transportation-pricing` scope, method, exact target and raw request bytes. For an Extension User, `extensionActor` calls the configured main server's fixed HTTPS `GET /api/v1/extension/auth/me` for each calculation. The actor needs the Owner or Sales role. The readiness secret does not grant pricing access.

| Route suffix | Access and main implementation |
| --- | --- |
| `POST /calculate` | Eligible Extension User or signed Owner. [`PricingStore.calculate`](../src/services/pricing/store.ts) requires a configured and enabled active revision and loads its immutable configuration. [`normalizeInputs` and `calculate`](../src/services/pricing/domain.ts) validate inputs, select rate bands and round with integer arithmetic. |
| `GET /configuration`, `GET /revisions`, `GET /revisions/:id` | Signed Owner. `configuration`, `revisions` and `getRevision` in [`PricingStore`](../src/services/pricing/store.ts) expose control, history and immutable revisions. |
| `POST /drafts`, `GET /drafts/:id`, `PUT /drafts/:id`, `POST /drafts/:id/preview` | Signed Owner. [`createDraft`, `getDraft`, `saveDraft` and `previewDraft`](../src/services/pricing/store.ts) load or edit the draft. [`preview` and `warnings`](../src/services/pricing/preview.ts) compute differences, sample results and a warning acknowledgement hash. |
| `POST /drafts/:id/publish`, `POST /activate`, `POST /enabled` | Signed Owner. [`PricingStore.command`](../src/services/pricing/store.ts) uses operation ID plus request identity for replay, optimistic version checks and a Mongo transaction for control, change history and any draft/revision changes. Activation selects a saved revision when restoring rates. Publish activates the new revision and preserves the existing calculation-enabled flag. |

[`setupPricing`](../src/services/pricing/setup.ts) defines validators and indexes for `moving_pricing_drafts`, `moving_pricing_revisions`, `moving_pricing_control` and `moving_pricing_changes`. [`ops/pricing-setup.ts`](../ops/pricing-setup.ts) requires an explicit matching database. It reports by default and mutates only with `--apply`. See the [pricing specification](pricing/SPECIFICATION.md), [extension contract](pricing/EXTENSION.md) and [release procedure](pricing/workspace/RELEASE.md).

## Mongo Health

The Admin Systems page reaches [`mongoHealthRouter`](../src/services/mongo-health/router.ts) at `GET /api/v1/mongo-health/summary`, `GET /api/v1/mongo-health/collections` and `GET /api/v1/mongo-health/collections/:name/indexes`. [`requireHealthOwner`](../src/services/mongo-health/auth.ts) verifies a signed Owner assertion in the separate `mongo-health` scope before accessing Mongo. [`MongoHealthService`](../src/services/mongo-health/service.ts) owns `summary`, `collections` and `indexes`, and `HealthCache` coalesces reads in each warm instance. Summary caches for 60 seconds and inventory and index detail for five minutes. Inventory is bounded and index details require a known collection. See the [Mongo Health contract](mongo-health.md) for commands, partial failures, metric interpretation and limits.

## Local proof paths

- `pnpm check` typechecks and runs the default offline suite. [HTTP/readiness tests](../src/app.test.ts) and [Mongo Health tests](../src/services/mongo-health/health.test.ts) cover routing, authorization, caching and read behavior. [Pricing domain acceptance](../tests/integration/domain-acceptance.test.ts) and [auth conformance](../tests/integration/auth-conformance.test.ts) cover calculation and actor boundaries.
- To reproduce a publication failure or concurrent activation against real transactions, use [`tests/integration/transactions.test.ts`](../tests/integration/transactions.test.ts). Start the [Operations local stack](local-development.md) and run `node tests/integration/local-replica-preflight.mjs` first. The [release procedure](pricing/workspace/RELEASE.md) gives the PowerShell command to run the test with `PRICING_LOCAL_INTEGRATION=1` and clear the flag afterwards. The fixture verifies the loopback `pricing-local` replica and uses disposable `vantage_pricing_qa_*` databases.
