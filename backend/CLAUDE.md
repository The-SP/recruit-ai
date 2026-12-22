# Backend rules

Loaded alongside the root `CLAUDE.md` when working in `backend/`. Run every command from here.

## Commands

```bash
make migrate-create m="description"       # autogenerate a migration
make migrate-down                         # undo the last one

make budget-status                        # today's LLM budget usage
make budget-reset                         # clear today's counter (unblocks a demo)
make circuit-status
make circuit-reset                        # after a provider quota error blocks the worker
make rate-limit-status                    # budget key plus active cooldowns
make rate-limit-clear KEY=retry:<run-id>  # release a stuck cooldown

make audit-log                            # recent deletions (LIMIT=50)
make audit-run RUN=<run-id>               # one run's deletion history
```

Admin access is granted by hand; no endpoint sets it: `UPDATE users SET is_admin = true WHERE email = '...';`

## Tests

- `make test` needs Postgres on `localhost:5432` (set in `.env.test`). The Compose Postgres is on 5433, so it does not serve the tests.
- `tests/` is a small, fixed suite of core invariants: scoring math, the rate limiter, auth and ownership boundaries, the anonymous resume cap, and interview redaction. New features do not add tests unless they change one of those invariants.

## LLM calls

- Every call site goes through `build_model()` in `core/model_factory.py`, never `init_chat_model`. Every structured call goes through `invoke_structured()`, never `create_agent`. That is what keeps key rotation and per-provider output handling in one place.
- A route that spends LLM quota calls `enforce_budget(cost)` after cheap validation and before any model call or Celery dispatch, so a rejected request costs nothing. In `_precheck_answer` (`api/routes/interview.py`) it stays last, so a throttled answer is a real 429 and not an SSE `error` frame.
- For Muse Spark, use `reasoning_effort` `low` by default and `minimal` where someone is waiting (question generation, live follow-ups). `medium` measured *less* stable on the interview assessor.

## Security and privacy

- **`POST /batch/submit` is unauthenticated on purpose. Do not add a shared secret.** Any credential the browser sends ships to every visitor in the JS bundle, so it would look like a gate without being one. The LLM budget and the 5-resume cap are the real bounds.
- **Candidate endpoints never expose the rubric:** `question_script`, `grounding`, or a question's `subject` and `good_answer_covers`.
- **Never log** names, email addresses (use `mask_email`), resume filenames or storage paths (they end in the filename), or raw URLs on the token surfaces (`/batch/status/{token}`, `/interviews/{token}`), where the token is the authorization. Log ids and route templates.
- **LangSmith in production:** `LANGSMITH_HIDE_INPUTS` and `LANGSMITH_HIDE_OUTPUTS` must be `true`, because inputs are resumes, candidate answers and interview audio. Never set `LANGSMITH_HIDE_METADATA`: token counts live in run metadata, and `/admin/llm-usage` reads them from there.

## Logging

Messages are a fixed event name plus `key=value` pairs passed as `%s` args: `logger.info("Item completed: run=%s item=%s", run_id, item_id)`. Use `logger.exception` in `except` blocks for unexpected failures.
