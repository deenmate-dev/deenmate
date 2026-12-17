# DeenMate — public shell repo. READ THIS FIRST (AI agents included).

This repository is **not** the source code. It is the public build shell for
DeenMate:

- **All source code lives in the private repo** `deenmate-dev/deenmate-source`
  (branch `main`). Never commit source code or history here.
- This repo contains only: the allowlisted `.github/workflows/*` build
  workflows (GitHub-hosted `ubuntu-latest` — no self-hosted/VPS runner),
  `README.md` (public details/downloads) and this file. Its `main` is a
  single orphan commit.
- **Builds run from here**: Actions → pick a build workflow → Run workflow.
  Each workflow checks the private source out with the `SOURCE_PAT` secret
  (fine-grained PAT scoped to `deenmate-source` only) and publishes to
  Cloudflare R2 (`deenmate.com/apps/...`), Telegram and workflow artifacts.
  Check for an already-running run of the same workflow before dispatching.
- **Never dispatch these workflows from the private repo** — the copies
  there are the source of truth for editing, not runnable entry points
  (they need the shell repo's `SOURCE_PAT` secret).
- To change a workflow: edit it in the **source** repo
  (`.github/workflows/...`), commit there, then run
  `bash scripts/sync-shell.sh` in a source checkout. Editing a workflow
  only here is lost at the next sync.
- VPS ops/deploy workflows (web deploys, PHP-FPM reload, DB restore, ...)
  intentionally do NOT exist here. They live only in the private repo.
- Without access to the private repo you can still dispatch builds and
  download artifacts from here; code changes require the private repo.
