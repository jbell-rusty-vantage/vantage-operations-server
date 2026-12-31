# Release and rollback

## Set up the collections

`pnpm pricing:setup --database=<name>` reports what it would create. Add `--apply` to create the four `moving_pricing_*` collections and their indexes. It never adds a rate and never switches pricing on. Production is already set up.

## Test against a real local replica

Start `pnpm dev:stack`, then in another terminal:

```powershell
node tests/integration/local-replica-preflight.mjs
$env:PRICING_LOCAL_INTEGRATION = '1'
try {
  node --import tsx --test tests/integration/transactions.test.ts
} finally {
  Remove-Item Env:PRICING_LOCAL_INTEGRATION
}
```

The tests refuse any database but the local one, and remove what they create.

## Before switching pricing on

1. The Owner approves all 56 base rates and every surcharge group, including intentional zeros. Example rates are for tests only.
2. The Owner confirms which moves, states, carriers and seasons the rates cover.
3. Compare real moves with the Owner's own answers. Look for a larger move that comes out cheaper at a volume boundary.
4. Publish the rates while pricing is off, then switch it on for the agreed people.

## Switch off or roll back

- **Switch off:** Admin → Setup → Transportation pricing. New calculations stop at once. Prices already shown cannot be recalled.
- **Restore older rates:** choose them in the history. Restoring keeps the on/off switch as it was.
- **Code:** redeploy the previous version. No main-server data is involved.
