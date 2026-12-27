# Trident Investing

AI-first financial intelligence platform. B2C, phase one. Separate product from
Trident Trips — separate folder, separate database, no shared code.

The spec is `investing app prompt.md` (the build brief). Read it before changing
anything structural. The rules below are the ones that are easy to break by
accident.

## Rules the code is built around

1. **No LLM does arithmetic.** DCF, ratios and every other number come from the
   deterministic engine. Groq only turns finished numbers into sentences, and
   only for a run that already exists (`valuation_explanations` hangs off
   `valuation_runs`).
2. **No bullish / bearish / buy / sell / price targets.** Ratings describe what
   is measurable — news tone, trend, financial health, volatility, valuation
   against the company's own history — and each carries the numbers it came
   from. See `company_ratings`.
3. **Never invent a number.** No data means no row, and the UI says "not enough
   data". Never a zero, never an estimate.
4. **One brief per event, not per user.** `ai_briefs.event_id` is unique.
   Everyone the event matters to reads the same cached row.
5. **The browser never talks to a provider.** All keys stay server-side.
6. **The three layers stay separate.** Layer A is `companies.in_market_universe`,
   Layer B is every row in `companies`, Layer C is a row in `layer_c_companies` —
   and deep-modelling tables reference Layer C, so they cannot hold data for a
   company that is not in it.
7. **No vendor names in shared shapes.** Especially Indian statements, where the
   source is still undecided. Adapters translate into the canonical shapes in
   `src/providers/types.ts`.

## Running it

On Windows, double-click **Start Trident.bat**. It pulls the latest code,
installs packages, creates `.env` on the first run, applies any new database
migrations and opens http://localhost:4000. **Stop Trident.bat** stops it.

By hand, on any machine:

```bash
npm install
cp .env.example .env     # fill in keys as they arrive
npm run db:migrate       # needs DATABASE_URL
npm run check:providers  # what is wired up, what is still waiting
npm run dev              # http://localhost:4000
```

Nothing is required to boot. Missing keys show as "waiting" rather than crashing,
so the server runs from day one and providers light up as their keys land.

**No database of your own?** A local Postgres works as well as Supabase:
`createdb trident`, then `DATABASE_URL=postgres://postgres:postgres@localhost:5432/trident`
in `.env` and `npm run db:migrate`. It starts empty — companies arrive with
`npm run seed:us` and `npm run backfill:all`.

**No price key yet?** Set `MARKETS_DEMO=1` to fill Markets, the Asset Dictionary
and the market modules with made-up prices. Every page says DEMO while it is on,
and the demo rows are deleted the moment a real key is set.

- `GET /health` — liveness.
- `GET /api/status` — every provider, whether it is configured, and what is
  blocking it (admins only in production).

### Going live

```bash
npm ci
npm run build            # type-checks everything; the server runs from source
npm run db:migrate
NODE_ENV=production npm start
```

In production the server **refuses to start** without `DATABASE_URL` and a
`SESSION_SECRET` of 32+ characters, and prints a warning for anything else that
is missing (see `src/config/productionCheck.ts`). Also set:

- `ALLOWED_ORIGINS` — the site's real address.
- `TRUST_PROXY` — proxies in front of the server (defaults to 1 in production).
- `ADMIN_EMAILS` — who sees the admin page and `/api/status`.
- `REDIS_URL` — before running more than one copy of the server.
- Run **one** copy against the price stream: each copy opens its own live
  connection and spends its own credits.

## Markets beyond companies

- **Asset Dictionary** (`#assets`, `GET /api/assets`) — every asset followed:
  companies, 50 currency pairs, 30 coins, 15 commodities, 30 ETFs, Treasury
  yields and bond funds. Each has a page (`#asset/<symbol>`) with what it is,
  a quote held back by `ASSET_DELAY_MINUTES` (15), up to five years of daily
  history and every reading. Delayed on purpose: it is shown to everyone.
- **88 market modules** (`#mm`, `GET /api/assets/modules`, `/api/assets/run/:slug`)
  — forex, crypto, commodities, bonds, ETFs, cross-market, explain-everything
  and Trident tools. The catalogue is `src/markets/assetModules.ts`; the
  arithmetic is `src/markets/assetMath.ts` and `src/markets/bondMath.ts`; each
  kind of module runs in `src/markets/assetRun.ts`. The same rules hold: the
  engine does the numbers, the AI only words them, news modules wait for the
  Marketaux key, and no cause is given that a stored headline does not state.
- **Compare** (`#compare`) takes any mix of up to six — companies get their filed
  accounts side by side as well.

## Layout

```
db/migrations/     schema, applied in filename order by scripts/migrate.ts
src/config/        env loading; nothing else reads process.env
src/db/            pg pool
src/cache/         CacheStore: Redis in production, in-process map in dev
src/providers/     one adapter per provider, all behind the interfaces in types.ts
src/server.ts      Express app
scripts/           migrate, checkProviders
```

## Open items (do not treat as decided)

- **Upstox** — two unanswered questions, both blocking India live prices:
  redistribution rights for showing prices to paying subscribers, and how a
  24/7 server keeps a short-lived access token alive. `src/providers/upstox.ts`
  is an interface with no connection behind it until these are answered.
- **Indian fundamentals** — no vendor. `INDIA_FUNDAMENTALS_ADAPTER=stub`
  returns no periods. TrueData quote pending; BSE/NSE filings are the free
  fallback.
- **Provider limits** — unverified: how many symbols one Twelve Data WebSocket
  may stream, and Marketaux's daily request cap against the planned poll rate.
- **SEBI** — the user is handling this with a disclaimer. Rule 2 above exists
  partly for this reason: keep every rating and brief descriptive, never advisory.
- **Hosting** — WebSocket ingestion needs an always-on machine, not serverless.
