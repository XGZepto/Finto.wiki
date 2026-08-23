# Operations

## Environment

| Variable | Purpose |
|---|---|
| `POSTGRES_URL` | Pooled PostgreSQL connection used by the deployed API |
| `POSTGRES_URL_NON_POOLING` | Direct PostgreSQL connection used for schema work |
| `DATABASE_URL` | Local fallback PostgreSQL connection |
| `FINTO_SESSION_SECRET` | Cookie-signing secret; required outside tests |
| `FINTO_AUTH_USERNAME` | Initial owner username when no user exists |
| `FINTO_AUTH_EMAIL` | Initial owner email when no user exists |
| `FINTO_AUTH_PASSWORD` | Initial owner password or CLI password input |
| `ANTHROPIC_API_KEY` | Optional categorisation and adjudication provider |
| `FINTO_LLM_ENABLED` | Deployment override for the optional LLM layer |
| `FINTO_LLM_MODEL` | Optional classification model override |
| `FINTO_LLM_AGENT_MODEL` | Optional Ask analysis model override |

Keep production values in the deployment environment. Do not commit `.env`
files.

Classification and Ask default to Claude Haiku 4.5
(`claude-haiku-4-5-20251001`). Schema init rewrites an existing
`llm_agent_model` of `claude-sonnet-5` to that Haiku default; any other
explicit model is left alone.

Ask (`POST /api/query`) reuses a complete answer while the authenticated user's
ledger revision is unchanged: transaction count and latest `updated_at`,
balance assertions, FX rates, and `finto.user_id`. A ledger write busts that
cache. Prompt-prefix caching remains separate and covers tool definitions,
system instructions, and vocabulary.

## Schema

Initialize an empty database through the application:

```bash
finto init
```

Apply the canonical schema directly:

```bash
export POSTGRES_URL_NON_POOLING='postgresql://...'
scripts/psql.sh --single-transaction -f fin/schema.sql
```

`scripts/psql.sh` enables `ON_ERROR_STOP`. A failed statement terminates the
operation.

## Legacy migration

```bash
export POSTGRES_URL_NON_POOLING='postgresql://...'
python scripts/migrate_sqlite_to_postgres.py /path/to/finto.sqlite --reset
```

The migration creates the PostgreSQL schema, copies tables in dependency order,
adds owner ACL rows, and compares a content digest for every copied table.
`--reset` drops only the selected target schema. Use `--verify-only` to compare
an existing migration without writing.

## Users and access

```bash
FINTO_AUTH_PASSWORD='...' finto users bootstrap \
  --username owner --email owner@example.com

FINTO_AUTH_PASSWORD='...' finto users add \
  --username analyst --email analyst@example.com

finto users grant \
  --user <user-id> \
  --account <account-id> \
  --role viewer

finto users list
```

Roles are `viewer`, `editor`, and `owner`. User creation is not exposed through
the HTTP API.

## Ledger maintenance

```bash
finto import /path/to/statements --dry-run
finto import /path/to/statements
finto reconcile
finto check
finto taxonomy audit --user owner
```

Run the taxonomy audit without `--apply` first. The output separates proposed
updates from conflicts and leaves the database unchanged.

## API keys

Create and revoke API keys from Settings. New keys provide taxonomy and bounded
ledger-maintenance scopes for their owner. The plaintext key is returned once;
PostgreSQL stores its digest and prefix.

Use `GET /api/agent/taxonomy/audit` for a read-only audit. Applying the same
deterministic changes requires `POST /api/agent/taxonomy/apply` and the header
`X-Finto-Confirm: apply-taxonomy`.

Use `POST /api/agent/ledger/rebuild-transfers?month=YYYY-MM&start_day=D&end_day=D`
to recompute automatic links in a narrow date window. The route is audited and
enforces the key owner's account ACL.

Use `GET /api/agent/ledger/transactions?date_from=YYYY-MM-DD&date_to=YYYY-MM-DD`
to verify the affected rows. Reads are limited to 31 days and 100 rows.

## Backup and restore

Create a compressed backup with a direct connection:

```bash
pg_dump "$POSTGRES_URL_NON_POOLING" \
  --format=custom \
  --no-owner \
  --file=finto.dump
```

Restore into an empty target database:

```bash
pg_restore \
  --dbname="$POSTGRES_URL_NON_POOLING" \
  --clean \
  --if-exists \
  --no-owner \
  finto.dump
```

Confirm the target URL before using `--clean`.

## Verification

```bash
pytest -q
npm --prefix web run build
finto check
```

`finto check` validates stored balance assertions and structural ledger
invariants. Test and build commands validate application code only; they do not
replace a production backup or a ledger integrity check.

## Vercel

`vercel.json` pins the serverless function to Tokyo (`hnd1`). Deploy a preview,
check authentication and key routes, then promote a production build:

```bash
vercel deploy
vercel deploy --prod
```

Static assets are cached by Vercel. API routes set their own response caching
policy. The service worker is served with revalidation so client updates are
not held behind a stale worker script.

### Tagged releases

Pushing a semantic version tag in the form `vMAJOR.MINOR.PATCH` runs the
`Release production` GitHub Actions workflow. The workflow checks out the
tagged commit, pulls the Vercel production environment, and runs Vercel's remote
production build. A successful deployment is assigned to
`https://finto.zepto.page`.

The repository must define these GitHub Actions secrets:

- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`

Prepare the application versions and `CHANGELOG.md` on `main`, merge the release
PR, then publish the tag and GitHub release:

```bash
git switch main
git pull --ff-only
git tag v0.3.0
git push origin v0.3.0
gh release create v0.3.0 --generate-notes --verify-tag
```

Confirm that the `Release production` run succeeded and that
`GET https://finto.zepto.page/api/health` returns HTTP 200. A failed workflow
does not replace the current production alias.

### Public demo

Every push to `main` runs the `Deploy demo` workflow and publishes the merged
commit to `https://finto-demo.vercel.app`. The workflow uses the separate
`cimu/finto-demo` Vercel project and verifies its health, public login, and
seeded accounts before completing.

The project shares the managed PostgreSQL service while keeping all demo tables
inside the `finto_demo` schema. Finto uses Vercel's deployment ID and a
PostgreSQL advisory lock to regenerate the invented ledger exactly once for
each deployment. The public `demo` user receives viewer access to every seeded
account, and the demo middleware rejects its write requests.

Public login:

- Username: `demo`
- Password: `finto-demo-2026`

Demo project environment variables:

- `PGOPTIONS`: `-c search_path=finto_demo`
- `FINTO_DEMO_SEED`: `1`
- `FINTO_DEMO_SCHEMA`: `finto_demo`
- `FINTO_DEMO_READ_ONLY`: `1`

Owner and session credentials remain sensitive Vercel values. GitHub Actions
requires `VERCEL_DEMO_PROJECT_ID` and `FINTO_DEMO_PASSWORD` in addition to the
shared Vercel deployment secrets.
