# CLAUDE.md

Recruit AI screens resumes: users upload PDFs and a job description, an LLM scores the candidates, and signed-in recruiters can send AI interviews. `backend/` is FastAPI plus a Celery worker; `frontend/` is Next.js. Each has its own `CLAUDE.md` with the rules for that side.

## Setup

```bash
# from backend/
uv sync
cp .env.example .env                  # set SECRET_KEY (the app won't start without it) and GOOGLE_API_KEY
docker compose up -d postgres redis   # host ports 5433 and 6380
make migrate

# from frontend/
pnpm install
cp .env.example .env.local
```

A bare `docker compose up` also starts the API on port 8000, which collides with `make dev`.

## Commands

```bash
# from backend/ (`make help` lists the rest, except the migrate targets)
make dev              # API with hot reload
make worker           # Celery worker; evaluations don't run without it
make test
make lint
make format           # run before pushing: CI fails on `ruff format --check`
uv run mypy app       # CI runs this; no make target or hook does

# from frontend/
pnpm dev
pnpm lint
pnpm typecheck
pnpm build            # CI does not run a build
```

Git hooks are split: husky at the repo root lints staged frontend files, while ruff needs a separate `uv run pre-commit install` inside `backend/`.

## Decisions that span both sides

- **The anonymous flow (`/demo`, `/batch/*`) is a trial, not a workspace.** It is capped at 5 resumes per run and cannot create interviews, because each interview spends model quota with no account to attribute or throttle it against. Signing in does not carry an anonymous run over. Don't add interview routes or UI to it for symmetry with the signed-in flow.
- **Backend `detail` strings are user-facing copy.** The frontend renders `err.message` from them as written.

## Deployment

Deploys are manual only, through the **Deploy to EC2** GitHub Actions workflow. A deploy does **not** carry new env vars (an unseeded one silently runs the code default) or nginx changes. Use the `prod-config` skill for either.

## Reference docs

- [backend/docs/resume-evaluation.md](backend/docs/resume-evaluation.md): scoring weights, tiers and thresholds
- [backend/docs/rate-limiting.md](backend/docs/rate-limiting.md): LLM budget, cooldowns, circuit breaker
- [backend/docs/ai-interviewer.md](backend/docs/ai-interviewer.md): interview lifecycle, SSE protocol, speech
- [backend/deploy/README.md](backend/deploy/README.md): deploy pipeline, SSM, TLS
