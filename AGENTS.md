# Vantage operations server

Express API on Vercel for transportation pricing and Mongo Health. Start with the [README](README.md), then the [implementation map](docs/code-map.md) to find routes, access, storage and tests. Business words are in the [glossary](https://github.com/jbell-rusty-vantage/vantage-movers-server/blob/main/docs/operations/shared-glossary.md).

- New transportation pricing behavior belongs here, not in the main server.
- Production remains on the existing `vantagemovers` database and Atlas deployment. Do not create a second production database or move existing functionality here.
- Own new feature collections explicitly; do not mutate existing Lead, Booking, Cancellation, Extension User, or main-server configuration collections. Shared database access does not transfer ownership.
- Keep entrypoints and routes thin. Implement business behavior once in local services. Do not copy pricing rules into the browser extension or import runtime code from sibling repos.
- Never read, print, copy or commit credentials. Setting names are in [docs/environment.md](docs/environment.md).
- Never send a server secret to the extension or a browser. Each pricing request checks the user with the main server.
- Run `pnpm check` after runtime changes. Tests must remain offline by default; do not load `.env` or call production dependencies in the test runner.
- Use explicit collection/index setup when a persistence feature is added. Connection bootstrap disables automatic creation and index synchronization across this shared database.
- This service does not inherit the main server's crons, queues, sheet synchronization, or legacy services. Add infrastructure only when required by a new approved feature.
