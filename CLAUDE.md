# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

Reusable GitHub Actions workflows (`.github/workflows/`) and the Renovate preset (`default.json`) that Sagargupta16's other repos call. Public. A change here reaches those repos without a PR in them.

## Run and check

```
actionlint        # what lint.yml runs on every PR; CONTRIBUTING.md has a go run fallback
```

There are no tests. To exercise a change before it merges, point one caller at `@<branch>` and read that run.

## Outside contracts

- Most callers use `@main`, so a broken merge breaks their CI on the next run: treat a merge as a production deploy. Some (ledger-sync, ai-project-template, instagram-autopilot) pin a commit SHA and see nothing until the pin moves.
- The README tells callers to use `@v1`. A merge does not move that tag, so `v1` can be far behind `main`.
- `default.json` is the preset other repos extend (`github>Sagargupta16/shared-workflows`); `renovate.json` is this repo's own config. The preset opens one grouped minor/patch PR and one grouped major PR on the 1st (IST) and auto-merges them on green; security fixes ignore the schedule.

## Gotchas

- The Trivy and Checkov steps in `security-scan.yml`, `docker-build-scan.yml` and `terraform-ci.yml` never fail their job; in `security-scan.yml` only Dependency Review does. A green run is not a clean scan.

## Rules here

- Never rename or remove a workflow file: callers use its path. Search first with `gh search code "shared-workflows/.github/workflows/<name>" --owner Sagargupta16`.
- A new input defaults to the old behavior, so existing callers keep working.
- Change the preset's schedule or automerge only when asked: it reaches every consumer silently.
- The README workflow table changes in the same commit as `.github/workflows/`.
