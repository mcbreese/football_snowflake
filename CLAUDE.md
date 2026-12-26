# CLAUDE.md

## Project

`dbt_football_snowflake` — a personal dbt Core project transforming football
transfer/performance data, built to production standards as a job-search
portfolio piece, not a throwaway learning repo. Treat it as if it runs
unattended in CI and is relied on by real stakeholders.

Migrated from Databricks to Snowflake (started 23/07/2026, config removed
25/08/2026 - `databricks.yml`, the local `.databricks/` bundle state, and
the stale `.databricks` `.gitignore` entry are gone). Databricks is not
the active target and never should be reintroduced. The Databricks VS
Code extension's own settings may still linger in `.vscode/settings.json`
- Claude shouldn't touch that file (see Auth), so removing those is on
the user. `README.md`'s dated changelog entries from the Databricks era
are historical record, not config - leave them alone.

## Running dbt

Project root is `dbt_football_snowflake/`, not the repo root. Run all dbt
commands from there, with `--profiles-dir .` (mirrors
`.github/workflows/dbt_test.yml`). Always invoke dbt via `uv run dbt ...`,
never bare `dbt` — a separate dbt Fusion preview binary also lives on this
machine's PATH ahead of the project's tools and will silently shadow the
pinned dbt-core/dbt-snowflake versions in `.venv` if invoked directly:

```
cd dbt_football_snowflake
uv run dbt debug --profiles-dir .
uv run dbt deps --profiles-dir .
uv run dbt test --profiles-dir .
```

This is the general invocation pattern; see "Environment / target safety"
below for which `--target` is actually safe to run autonomously.

## Architecture

Pipeline: raw Kaggle CSV → `extraction/extract_kaggle_to_s3.py` (manual,
Kaggle → S3, overwrites the S3 stage each run) → S3 → Snowflake RAW via
`snowflake/ingestion/load_raw_football_procedure.sql` (manual) → dbt staging
→ intermediate → gold, all within `dbt_football_snowflake/models/`.
`extraction/` and `snowflake/ingestion/` are deliberately separate folders —
Extract (source → landing zone) vs Load (landing zone → warehouse) are
different concerns with different tooling (Python vs Snowflake Scripting).
Neither step is scheduled or chained together yet; both are run by hand.
Per-layer schema, materialization, and tags for the dbt models themselves
are configured in `dbt_football_snowflake/dbt_project.yml`, read that file
rather than assuming layer config.

Model naming maps to layer: `stg_` (staging), `int_` (intermediate),
`dim_`/`fct_` (gold). This isn't linted, so respect it by convention when
adding models.

## Data contracts & sources

Every model enforces its own schema via a one-per-model contract file
(`models/<layer>/<model>.yml`, e.g. `models/staging/stg_clubs.yml`,
`models/marts/facts/fct_player_transfers.yml`) with `contract.enforced:
true` set individually — staging and intermediate models are contracted
too, not just gold. Sources are declared in
`models/staging/sources/stg_sources.yml`, exposures in
`models/exposures.yml`. Check these files for current column/type
definitions rather than inferring schema from model SQL alone.

## Auth

Snowflake key-pair auth via `private_key_path` (`profiles.yml`, defaults to
`rsa_key.p8`). The key is never committed; each GitHub Actions workflow that
needs it (`dbt_test.yml`, `dbt_deploy.yml`, `dbt_ci_teardown.yml`)
materialises it at runtime from `secrets.RSA_KEY_CONTENTS`. Don't create or
commit a real key file locally.

Three separate local credential files, deliberately not shared:
- `.vscode/settings.json` — the user's own personal login (`MCBREESE`),
  holds `DEV_ROLE`/`CI_ROLE`/`PROD_ROLE`. This is for the user's own
  interactive use (VS Code's integrated terminal). Claude should not read
  or use this file.
- `secrets/.env.readonly` — a completely separate Snowflake user
  (`CLAUDE_SERVICE`) that only ever holds `CLAUDE_READONLY_ROLE` (see
  `snowflake/roles/setup_claude_readonly_role.sql`). Despite the
  `CLAUDE_`-prefixed env var names, this isn't Claude-exclusive — it's
  the shared account for anyone's local SQLFluff/ad hoc dbt
  compile/parse tooling too, since it's exactly the right (read-only,
  Snowflake-enforced) privilege level for that job. The prefixed names
  exist so this can never collide with or get accidentally substituted
  for the personal credential's env vars, not to signal exclusivity.

  No manual `source` needed — `uv run`'s `--env-file` flag loads it into
  just that one command's subprocess (nothing persists in the shell
  afterward, and it behaves identically in PowerShell and Git Bash,
  since uv does the parsing, not the shell):
  ```
  cd dbt_football_snowflake
  uv run --env-file ../secrets/.env.readonly sqlfluff lint models/
  uv run --env-file ../secrets/.env.readonly dbt debug --target claude_readonly --profiles-dir .
  ```
  The file also sets `DBT_ENGINE_TARGET=claude_readonly`, which is what
  `sqlfluff` actually needs (its `dbt` templater has no `--target` flag —
  only an env var). `dbt_football_snowflake/.sqlfluff` deliberately does
  **not** hardcode `target` in `[sqlfluff:templater:dbt]` — an explicit
  config value there would always beat the env var, which is exactly
  wrong: CI needs the same file to resolve to `ci` instead (see the
  `lint` job below). If this env var is unset, sqlfluff falls back to
  the profile's own default target (`dev`) and fails loudly on a missing
  `SNOWFLAKE_USER` rather than silently linting against the wrong target
  — verified behavior, not assumed. Because `--env-file` only affects
  the one invocation, there's no risk of `DBT_ENGINE_TARGET` becoming a
  silent ambient default for some unrelated bare `dbt` command later in
  the same shell.
- `secrets/.env.extraction` — Kaggle API credentials
  (`KAGGLE_USERNAME`/`KAGGLE_KEY`) plus AWS access keys for a dedicated,
  least-privilege IAM user (`S3_BUCKET`/`S3_PREFIX`/`AWS_ACCESS_KEY_ID`/
  `AWS_SECRET_ACCESS_KEY`/`AWS_DEFAULT_REGION`) used by
  `extraction/extract_kaggle_to_s3.py`. That IAM user is a genuinely
  different identity from `STORAGE_AWS_ROLE_ARN` in
  `snowflake/ingestion/create_s3_stage.sql` — that's a role Snowflake's
  storage integration assumes to *read* the bucket; this is a local
  script writing to it, so it needs its own credentials with `PutObject`/
  `DeleteObject`/`ListBucket` on just that bucket/prefix. Same
  `--env-file`, never-persists-in-shell pattern as `.env.readonly`:
  ```
  uv run --env-file secrets/.env.extraction python extraction/extract_kaggle_to_s3.py --dry-run
  ```
  See `extraction/README.md` for the one-time IAM/Kaggle-token setup.

## Environment / target safety

Four targets exist in `profiles.yml`: `dev` (`DEV_ROLE`), `ci` (PR builds,
`CI_ROLE`, throwaway per-PR schema in `CI_ANALYTICS`), `prod` (`PROD_ROLE`,
writes to `PRD_ANALYTICS`), and `claude_readonly` (`CLAUDE_READONLY_ROLE`,
read-only). The first three all authenticate as the user's personal login
and are only ever run by the user themselves or by CI (via GitHub
Secrets, a separate credential from the user's personal one) — **never
run `dbt build`, `dbt run`, or `dbt test` locally against `dev`, `ci`, or
`prod` autonomously**, regardless of target. This isn't just a prod-only
rule anymore: rely on GitHub Actions run logs (`gh run view --log`) to
know whether a build/test succeeded or failed, since `dbt_test.yml`/
`dbt_deploy.yml` already run with properly-scoped, non-personal
credentials. If a build genuinely needs to happen locally, ask the user
to run it.

`claude_readonly` is the one target safe to use autonomously for local
investigation — `dbt debug`/`compile`/`parse`/`list`/`show` (including ad
hoc `--inline` queries) all work fine under it, and it's hard-scoped
`SELECT`-only by Snowflake itself (`CLAUDE_READONLY_ROLE` is never granted
`DEV_ROLE`/`CI_ROLE`/`PROD_ROLE`), so there's no write path available
regardless of what's asked of it — a real enforced boundary, not a
followed convention.

## CI

Five workflows. The four dbt ones each have a distinct role/target — see
`snowflake/roles/setup_ci_prod_roles.sql` for the underlying Snowflake role/db
setup:

- `.github/workflows/dbt_test.yml` — PR checks against `--target ci`.
  Builds only `state:modified+` (changed models + downstream dependents),
  deferring unbuilt refs to the last successful prod state via `--defer
  --state`. Falls back to a full build if no prod manifest is available yet
  (first run, or an expired/missing artifact). The manifest it diffs
  against is whichever of `dbt_deploy.yml` or `dbt_scheduled.yml` most
  recently succeeded (picked by comparing both workflows' run histories),
  not always `dbt_deploy.yml` — either can hold the freshest true picture
  of prod state. Each PR gets its own flat scratch schema
  (`CI_ANALYTICS.pr_<n>`, see `macros/generate_schema_name.sql`).
- `.github/workflows/dbt_deploy.yml` — the actual prod deploy, triggered on
  `push: main` (i.e. only after a PR has already merged and passed
  `dbt_test.yml` — this doesn't double the per-merge build cost, it's doing
  a genuinely different thing: writing to `PRD_ANALYTICS` via `--target
  prod`, then publishing `target/manifest.json` as a `prod-manifest`
  artifact for `dbt_test.yml` to diff PRs against). Selective
  (`state:modified+` against its own last successful run) — covers merged
  code changes only, not data freshness for unchanged models. Runs one at
  a time (`concurrency: dbt-prod-deploy`), so back-to-back merges queue
  rather than build prod in parallel; `dbt_scheduled.yml` is deliberately
  outside that group.
- `.github/workflows/dbt_scheduled.yml` — weekly full `dbt build --target
  prod` (Mondays 04:00 UTC, cron `0 4 * * 1`; also `workflow_dispatch` for
  manual runs), independent of merges. This is what refreshes models that
  `dbt_deploy.yml`'s selective build wouldn't reselect just because time
  passed and source data moved — in particular `int_player_appearances`,
  which is incremental. Also publishes its own `prod-manifest` artifact
  (same name as `dbt_deploy.yml`'s), since a full build is, if anything, a
  more complete picture of prod state — this is what `dbt_test.yml`'s
  "most recently succeeded" comparison is for.
- `.github/workflows/dbt_ci_teardown.yml` — drops a PR's `CI_ANALYTICS`
  scratch schema on merge or close (`dbt run-operation drop_ci_schema
  --target ci`).
- `.github/workflows/delete_verify_branches.yml` — deletes a `ci/verify-*`
  branch when its throwaway PR closes unmerged. The repo's "delete head
  branch on merge" setting covers merged PRs only, and cloud sessions
  can't delete branches. No Snowflake access.

`dbt_test.yml` also runs a `lint` job, independent of `run-dbt` (no
`needs:`, so a style failure surfaces without waiting on the build).
Runs `black --check --diff` (no credentials needed) then
`sqlfluff lint models/` against `--target ci` via
`DBT_ENGINE_TARGET: ci`, reusing the same secrets `run-dbt` already has
— no separate credentials for linting. It only checks, never fixes:
`sqlfluff fix`/`black` (no `--check`) stay a local, human-reviewed step
before pushing, same as the workflow already used for the SQLFluff
cleanup PRs.

## Pre-commit hooks

`.pre-commit-config.yaml` runs `black`, `sqlfluff-lint`, and a new
`dbt-parse` check locally before a commit is created — an earlier,
cheaper checkpoint than CI, not a replacement for it; `dbt_test.yml`'s
`lint` job still runs the same `black`/`sqlfluff` checks independently on
every PR. One-time local setup after cloning: `uv run pre-commit install`
(writes to this clone's own `.git/hooks/pre-commit`, not tracked by git —
every clone needs to run it once).

All three hooks are `repo: local` / `language: system`-or-`script` hooks
that shell out via `uv run` to this project's own venv, not the more
common pattern of pointing at an external repo pinned to its own `rev:`.
`sqlfluff`'s dbt templater needs `dbt-snowflake`, `sqlfluff-templater-dbt`,
and this project's installed `dbt_packages/` all present together to
compile a single model — routing through `uv run` means there's exactly
one place versions are pinned (`pyproject.toml`/`uv.lock`), matching what
CI already tests against, instead of a second pinned copy that can drift.
See `.pre-commit-config.yaml` and `dbt_football_snowflake/.hooks/*.sh` for
the full reasoning in comments.

`sqlfluff-lint` and `dbt-parse` both authenticate as `claude_readonly` via
`secrets/.env.readonly` (see Auth) — meaning both need Snowflake reachable
and that credential file present for **every** commit touching dbt files,
not just at PR/CI time. This is a deliberate hard-fail, no offline
fallback: `git commit --no-verify` is the manual escape hatch if genuinely
needed. Both hooks also assume `dbt_packages/` is already installed
(`dbt deps`) rather than re-running it on every commit — if you've just
edited `packages.yml` and forgotten to re-run `dbt deps`, you'll see dbt's
normal missing-package error.

## Conventions (judgement calls the contracts files can't express)

- Surrogate keys via `dbt_utils.generate_surrogate_key`, never natural keys
  alone, source data has had duplicate/inconsistent natural keys before.
- If a change would alter a gold-layer grain, flag it explicitly and
  explain the downstream impact before implementing, don't just update the
  contract file to match.
- New gold-layer columns need a test *and* a contract entry before being
  considered done, not just before commit.
- `meta.owner` values (`"Data Engineering"` on staging/intermediate,
  `"Analytics Department"` on gold dimensions, `"Analytics / Data
  Science"` on gold facts) are illustrative role labels standing in for
  what a real org's ownership model would look like — this is a solo
  project, so all three are currently the same person. Keep the labels
  consistent with this pattern when adding models; don't invent new ones
  without updating this note.

## Review Standard (senior DE lens)

When reviewing or writing code, check for:

- Does this scale? Flag full table scans, unnecessary cross joins, or
  anything that will degrade as source data grows past the current Kaggle
  snapshot size.
- Are nulls being coalesced or defaulted in a way that hides bad source
  data rather than surfacing it?
- Does this follow the layer conventions above, or does it quietly
  introduce a pattern (e.g. snowflaking a dimension) without a stated
  reason?
- Security/governance: no hardcoded credentials, no PII handling without
  flagging it explicitly. The data is public, but player names and dates
  of birth are still personal data under UK GDPR. Those columns carry
  `meta.personal_data: true` and the `personal_data` tag. Keep
  `date_of_birth` in `stg_players` only: intermediate and gold models
  compute ages from it (`age_at_date`) but never output it, so no
  dbt-built table stores it. Tag any new personal-data column the same
  way. No Snowflake masking policy, by decision (26/12/2026): only
  `CLAUDE_READONLY_ROLE` would lose access, so minimisation is the
  control. Revisit if non-public personal data ever lands.

## Comment verbosity

- **SQL scripts:** a header of up to 4 lines (what it does, which role
  runs it, run order). Inline comments only where the *why* isn't obvious
  from the code, one line each. Longer reasoning goes in the commit
  message, a README or Notion, not the script.
- **Object `COMMENT`s** (users, roles, warehouses, policies) live in
  Snowflake and are read in Snowsight without the repo, so they must
  stand alone: purpose and owner, no repo file paths or project jargon.

## Runnable scripts

Every script a person runs by hand gets a "Commands" table at the top of
its README (what you want to do -> exact command, run from the repo root),
and every command-line flag gets a `help=` description, so `--help` is a
complete reference.

## Important Rules

- Never commit `.env`, `profiles.yml` credentials, or Snowflake keys.
- If uncertain whether to proceed or ask, default to asking first. This is
  a solo repo with no one else to catch a wrong turn before it's merged, so
  a blocked question costs less than an unreviewed assumption. Proceeding
  without asking is only acceptable for small, easily-reversible changes
  (e.g. formatting, a missing test on an existing pattern) where the
  correct approach is genuinely unambiguous.