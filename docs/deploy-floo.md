# Deploy Lavern on Floo

[Floo](https://getfloo.com) runs production web apps for agents, with hosting,
managed Postgres, sign-in, scheduled jobs, file storage, secrets, and logs
managed through its MCP server and API. This guide runs the full Lavern app
(API server plus built dashboard, the same shape as the root `Dockerfile`) on
Floo hosting. It is an alternative to the Docker path in
[`docker-compose.yml`](../docker-compose.yml); the `vercel.json` and
`netlify.toml` configs in this repo only publish the marketing site and demo,
not the full app.

## 1. Connect your agent to Floo

Add Floo's remote MCP server to your agent's MCP configuration. It speaks
Streamable HTTP and accepts OAuth, or an `Authorization: Bearer` header with
your Floo API key:

```json
{
  "mcpServers": {
    "floo": {
      "type": "http",
      "url": "https://api.getfloo.com/mcp",
      "headers": {
        "Authorization": "Bearer ${FLOO_KEY}"
      }
    }
  }
}
```

See the [Floo MCP guide](https://getfloo.com/docs/guides/mcp) for client
specific setup. Keep `FLOO_KEY` in your agent's environment, never in this
repo.

## 2. Build and start commands

Lavern has no compile step for the backend (it runs TypeScript via `tsx`, as
in the `Dockerfile`), but the dashboard must be built first:

```bash
npm ci
(cd viz && npm ci && npm run build)
```

Start command, matching the `Dockerfile` runtime stage:

```bash
npx tsx src/index.ts --serve
```

The server listens on `SHEM_HOST`:`SHEM_PORT` (defaults `0.0.0.0:3000`) and
exposes `GET /health`, which the Docker healthcheck already uses. Point
Floo's health check at `/health` and route public traffic to port `3000`, or
set `SHEM_PORT` to the port your Floo app is assigned.

## 3. Environment variables

Set these as Floo secrets/env vars, modeled on
[`.env.example`](../.env.example) and the `Dockerfile` defaults. Do not commit
a real `.env`.

| Variable | Value | Notes |
|---|---|---|
| `NODE_ENV` | `production` | Same as the Docker runtime stage. |
| `LAVERN_PROVIDER` | `anthropic` or `mistral` | Pick one inference provider. `local` (Ollama) needs a reachable Ollama host, so it does not fit a hosted deploy unless you run one separately. |
| `ANTHROPIC_API_KEY` | your key | Required for the default Anthropic provider. |
| `MISTRAL_API_KEY` | your key | Required instead when `LAVERN_PROVIDER=mistral` (EU mode). |
| `SHEM_HOST` | `0.0.0.0` | Bind beyond localhost. |
| `SHEM_PORT` | `3000` | Or the port Floo assigns the app. |
| `SHEM_BASE_URL` | `https://<your-app-domain>` | Public URL of the deployed app. |
| `SHEM_CORS_ORIGINS` | `https://<your-app-domain>` | Tighten this from the Docker default of `*` for a public deploy. |
| `SHEM_TRUST_PROXY` | `true` | Set when Floo terminates TLS in front of the app, as `docker-compose.yml` does. |
| `SHEM_DB_PATH` | `/app/data/lavern.db` | SQLite database path, see the persistence note below. |
| `SHEM_AUDIT_DIR` | `/app/audit-logs` | Audit bundle output, see below. |

Optional, only if you enable them: `STRIPE_SECRET_KEY`,
`STRIPE_WEBHOOK_SECRET`, `STRIPE_SUCCESS_URL`, `STRIPE_CANCEL_URL`,
`RESEND_API_KEY`, and `SENTRY_DSN`. See `.env.example` for the full list.

## 4. Auth: do not expose LOCAL MODE publicly

Out of the box Lavern runs in single-user LOCAL MODE with no login: every
request is the synthetic `local-user`. That is right for a laptop and wrong
for a public URL. Before sharing a Floo deployment with a team, set
`LAVERN_AUTH_ENABLED=true` so cookie auth, Google OAuth, email verification,
and Stripe billing register at startup, and configure the matching variables
from `.env.example`. If you keep LOCAL MODE, keep the deployment private.

## 5. Persistence note (SQLite and audit logs)

Lavern persists state in a local SQLite file (`SHEM_DB_PATH`) plus audit logs
(`SHEM_AUDIT_DIR`); the Docker path keeps both on named volumes
(`lavern-data`, `lavern-logs`). Floo offers managed Postgres and file
storage, but Lavern does not use Postgres today, so there is no
`DATABASE_URL` to set. Before relying on a Floo deployment for real matters,
confirm the app's persistent storage covers the `SHEM_DB_PATH` and
`SHEM_AUDIT_DIR` directories so the database and audit bundles survive
redeploys, and back both up. Without persistent storage, treat the deployment
as an ephemeral demo.

## 6. Verify

```bash
curl https://<your-app-domain>/health
curl https://<your-app-domain>/api/capabilities
```

`/api/capabilities` reports auth state, billing state, provider, and version,
so it confirms the provider and auth settings above took effect. Then open
the dashboard, run one engagement against a sample document from `samples/`,
and confirm the deliverable and audit bundle land as expected.
