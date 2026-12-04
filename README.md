# scheduled-tasks

Shared public GitHub Actions runner repository for Pandra automation.
Project source code and application data remain in their own repositories.

## Workflow index

| Project | Actions display name | Workflow file | Trigger (UTC) | Purpose |
|---|---|---|---|---|
| Pandra | **Pandra \| Cross-platform CI mirror (Linux + Windows)** | `.github/workflows/pandra-ci.yml` | Every 15 minutes; manual; `repository_dispatch` (`pandra-ci`) | Detect untested Pandra `main` and open same-repository PR merge SHAs, run the full Linux and Windows test suites on public runners, then record successful SHAs on the `pandra-tested` ledger branch. |
| Pandra | **Pandra \| Windows B1-B3 browser-budget measurements** | `.github/workflows/pandra-b-budget.yml` | Manual only | Run the Windows B1-B3 browser-budget measurement driver. The operator selects dry-run, formal measurement, or smoke-test and may choose browser-layer combinations. Evidence is uploaded as an artifact; the workflow does not commit it to a repository. |

## Player Search workflow ownership

Player Search (PS) automation is maintained exclusively in
[`imu31465/bloxd-player-search-tasks`](https://github.com/imu31465/bloxd-player-search-tasks).
Its dedicated repository owns the current Census, full-profile Enrich,
continuation controller, social Sweep, 4-character name scan, validation, and
production-availability workflows.

The former PS workflow copies were removed from this repository so their
scheduled triggers cannot write to the retired legacy database or send
conflicting player-count notifications. Historical GitHub Actions run records
remain available, and the PS runner definitions and database history were not
deleted.

## Project separation

Pandra and Player Search use separate repositories and automation ownership.
Keep Pandra workflows here; do not reintroduce PS jobs or credentials into this
repository. Parallel work belongs in each project's own workflow matrix rather
than in one repository per worker.
