# autoheal

Python agent (`autoheal.py`) that monitors Coolify-hosted apps on a timer, diagnoses crashes with the Claude API, and tries fixes (dry-run first when enabled).

## How to run

`pip install -r requirements.txt`, then `python autoheal.py`. The `Dockerfile` runs the same command.

## Environment variables

- `ANTHROPIC_API_KEY`
- `CHECK_INTERVAL`
- `COOLIFY_TOKEN`
- `COOLIFY_URL`
- `DRY_RUN`
- `GITHUB_TOKEN`
- `GITHUB_USER`
- `SUPABASE_KEY`
- `SUPABASE_URL`
