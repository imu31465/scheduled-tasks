# Pandra Scheduled Tasks

Public GitHub Actions runner repository for the private
[Pandra](https://github.com/imu31465/Pandra) source repository.

**This repository is Pandra-only.** It contains Pandra CI and browser-budget
measurement workflows. The private Pandra source code remains in the Pandra
repository; this repository contains only the runner/orchestration definitions.

Player Search (PS) has its own dedicated runner repository:
[bloxd-player-search-tasks](https://github.com/imu31465/bloxd-player-search-tasks).
Do not add PS workflows, database jobs, or PS credentials here. Keep the two
projects' workflows, concurrency groups, and repository secrets separate.

## Workflow index

The workflow filenames and workflow IDs are kept stable for existing dispatch
references and run history.

| Workflow | Trigger (UTC) | Purpose |
|---|---|---|
| `pandra-ci.yml` | Every 15 minutes; manual; `repository_dispatch` (`pandra-ci`) | Detect untested Pandra `main` and open same-repository PR merge SHAs, run the full Linux and Windows test suites on public GitHub-hosted runners, then record successful SHAs on the `pandra-tested` ledger branch. |
| `pandra-b-budget.yml` | Manual only | Run the Windows B1-B3 browser-budget measurement driver. The operator selects dry-run, formal measurement, or smoke-test and may choose browser-layer combinations. Evidence is uploaded as an artifact; the workflow does not commit it to a repository. |

## Secrets and isolation

- `PANDRA_DEPLOY_KEY` is the read-only deploy key used to clone Pandra source.
- The CI marker ledger is written with the workflow's GitHub token.
- Do not add Player Search deploy keys, Neon database URLs, Player Search
  notification webhooks, or any other PS-only credentials to this repository.
- Pandra and Player Search run independently in their own repositories.
  Their concurrency groups do not serialize across repositories, by design.

Keep all Pandra runner workflows here. Keep all Player Search runtime,
validation, monitoring, and database workflows in
[bloxd-player-search-tasks](https://github.com/imu31465/bloxd-player-search-tasks).
