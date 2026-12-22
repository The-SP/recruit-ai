---
name: prod-config
description: Change Recruit AI's production configuration. Use when adding, changing or retiring a production env var, when a setting works locally but not in production, or when changing the nginx vhost.
---

# Production config

Production reads its env from AWS SSM Parameter Store (`/recruit-ai/prod/`, region `ap-south-1`). Every deploy renders `.env.prod` on the host from there. Background and host commands: `backend/deploy/README.md`.

Commands that write to SSM, deploy, or touch the host change production. Give them to the user to run, or run one only after they approve that exact command. The local `.env.prod` holds production secrets: don't open it or print its values; ask the user to edit it.

## Add or change a variable

1. For a new variable, add it to `Config` in `backend/app/config.py` and to `backend/.env.example`. If it is a secret, also add its name to `SECRET_KEYS` in `backend/scripts/seed_ssm_params.py`, or it is stored as plain text.
2. Put the value in SSM **before** deploying. An unseeded variable silently runs the code default.

   One variable (use `--type String` for a non-secret):

   ```bash
   aws ssm put-parameter --region ap-south-1 --name /recruit-ai/prod/<NAME> --type SecureString --value '<value>' --overwrite
   ```

   Or everything in `backend/.env.prod`, from `backend/`. This overwrites existing parameters, so preview it first:

   ```bash
   make seed-ssm DRY_RUN=1
   ```

   ```bash
   make seed-ssm
   ```

   Empty values are skipped, so blanking a variable in the file does not clear it in SSM.
3. Deploy, which renders the new value and restarts the containers:

   ```bash
   gh workflow run deploy.yml -f ref=main
   ```

   For a config-only change, the README's `render-env.sh` steps on the host avoid a full deploy.

## Retire a variable

Removing it from the code is not enough. The render has no allowlist, so the parameter keeps landing in `.env.prod` until it is deleted from SSM.

1. Remove it from `config.py`, `.env.example`, `SECRET_KEYS` if listed, and the local `backend/.env.prod`.
2. List the leftovers (read-only), from `backend/`:

   ```bash
   make seed-ssm-prune
   ```

3. The user deletes them. This command seeds the whole file first, then prompts before deleting. The prompt has no bypass flag on purpose, so don't script around it:

   ```bash
   uv run -m scripts.seed_ssm_params --file .env.prod --prune
   ```

## Change nginx

`backend/deploy/nginx/recruitai.conf` is a reference copy that no deploy ships. The live vhost is managed by certbot and edited by hand on the host.

1. Update the reference copy.
2. The user makes the same change on the host, inside the **443** server block, following "TLS and nginx" in the README. Never copy the reference file over the live one: that drops the TLS config.
