# elc-trade

## What this is
Agent-facing service layer of engineeringleaders.io (elc stream): MCP at `https://www.engineeringleaders.io/mcp/trade` and A2A v1.0 at `/a2a/v1`, over one service core. Tools: meetup topic and speaker scoring, leadership benchmark, community launch, partnership case, `buy_reach` quotes.
Public repo: no member names, CRM ids or private prices in any file. Tool list and connect steps: `README.md`.

## Stack
TypeScript Cloudflare Worker `elc-trade` (Durable Object `ElcTrade`, KV `MCP_SESSIONS`, R2 `elc-trade-snapshots`, cron `15 3 * * *` UTC), vitest, npm. Bridges to `elc-toolkit` and `elc-partnership-builder` by service binding, never `fetch()` on the public hostname (403 at the edge).

## Run / build / deploy / test
```bash
npm run dev
npm test && npm run type-check          # `npm run cf-typegen` first on a fresh clone
npm run card                            # regenerate the agent card after a service change
npm run data-points                     # re-vendor the citable Data Points slice
set -a && source ~/.env && set +a && npm run deploy   # secret sync + card/jwks/data-points drift checks
npx vite-node scripts/dry-run.ts        # dry run of the nightly snapshot
```
A push to `main` also deploys (`.github/workflows/deploy.yml`): no secret sync, no drift checks there.

## Sources of truth
| Data | Lives in |
|---|---|
| Service registry, dispatch | `src/core/services.ts`, `src/core/dispatch.ts` |
| Numbers | `src/data/data-points.json`, vendored from elc-web `src/data/data-points.generated.json`, ids in `src/data/citable-ids.json` |
| Agent card, signing public key set | `../../web/elc-web/public/.well-known/` (`agent-card.json`, `jwks.json`) |
| Prices | partnership REST API of `elc-partnership-builder`, never a copy here |
| Nightly snapshots (hash-chained) | R2 `elc-trade-snapshots`, from Attio + Luma (`src/data/sources.ts`) |
| Secrets (names) | `.op-secrets` (1Password → Cloudflare) |
| Job registry, runbook | `job.yaml` |

## Definition of done
- [ ] `npm test` and `npm run type-check` pass; deploy (local or CI) is green
- [ ] MCP `initialize` + `tools/list` lists `evaluate_meetup_topic`, A2A `SendMessage` returns `TASK_STATE_COMPLETED` (commands in `deploy.yml`)
- [ ] `npx wrangler tail elc-trade --format json` for 60s: zero `console.error`, zero exceptions

## Gotchas
- A new signing key means a new `SIGNING_KID`, never an in-place swap.
