# scheduled-tasks

Shared public GitHub Actions runner repository. It contains Pandra's CI workflows
and historical Player Search (PS) workflow copies. Project source code and
application data remain in their own repositories.

## Workflow index

The labels below are the names shown in the GitHub Actions page. Workflow file
names are intentionally kept stable so existing dispatch references and run
history are not disrupted.

| Project | Actions display name | Workflow file | Trigger (UTC) | Purpose |
|---|---|---|---|---|
| Pandra | **Pandra \| Cross-platform CI mirror (Linux + Windows)** | `.github/workflows/pandra-ci.yml` | Every 15 minutes; manual; `repository_dispatch` (`pandra-ci`) | Detect untested Pandra `main` and open same-repository PR merge SHAs, run the full Linux and Windows test suites on public runners, then record successful SHAs on the `pandra-tested` ledger branch. |
| Pandra | **Pandra \| Windows B1-B3 browser-budget measurements** | `.github/workflows/pandra-b-budget.yml` | Manual only | Run the Windows B1-B3 browser-budget measurement driver. The operator selects dry-run, formal measurement, or smoke-test and may choose browser-layer combinations. Evidence is uploaded as an artifact; the workflow does not commit it to a repository. |
| Bloxd Player Search (PS) — legacy copy | **Bloxd Player Search (PS) \| Legacy fallback \| Player ID census** | `.github/workflows/census.yml` | Hourly at :17 and :47; manual | Discover newly available player IDs by scanning a moving ID frontier. A run plans one bounded range, scans it with four parallel workers, validates their receipts, and only then advances the shared frontier. This is a database writer. |
| Bloxd Player Search (PS) — legacy copy | **Bloxd Player Search (PS) \| Legacy fallback \| Social profile sweep** | `.github/workflows/sweep.yml` | Every 30 minutes at :13 and :43; manual | Run five parallel social-profile/rank recovery shards. This is a database writer. |
| Bloxd Player Search (PS) — legacy copy | **Bloxd Player Search (PS) \| Legacy fallback \| Full-profile enrichment** | `.github/workflows/enrich.yml` | Daily at 01:37; manual (optional forced player IDs) | Refresh player profiles with the enrichment cursor. A manual `force_ids` input targets only the supplied IDs and does not move the normal cursor. This is a database writer. |
| Bloxd Player Search (PS) — legacy copy | **Bloxd Player Search (PS) \| Legacy fallback \| 4-character name scan** | `.github/workflows/name-scan.yml` | Manual only | Scan four-character name availability, send the configured notification, and upload any generated name lists as workflow artifacts. |

Times in the trigger column are UTC. In Japan Standard Time (JST), add nine
hours. For example, the legacy PS enrichment cron at 01:37 UTC corresponds to
10:37 JST.

### Important: Player Search workflow ownership

The current dedicated Player Search runner repository is
[`bloxd-player-search-tasks`](https://github.com/imu31465/bloxd-player-search-tasks).
The four Player Search workflows in this repository are retained historical /
rollback copies; the dedicated repository is the place to inspect the current
PS workflow definitions and their operational documentation.

**The "legacy fallback" label is descriptive, not an enable/disable switch.**
The four workflow files here still contain their original cron or manual
triggers. Renaming their Actions display labels does not disable those
triggers, cancel queued runs, or prove that scheduled runs are currently
firing. Check the Actions run history and the dedicated repository's cutover
state before changing or removing any legacy workflow. Do not assume these
copies are inert merely because they are marked legacy.

Before disabling or deleting a PS workflow here, independently verify that
the dedicated repository has the intended source `runner` revision, all
required deployment/database/notification secrets, the verified database
migration and Altare reader, and a successful representative manual run.
Also confirm that no old or new census/enrichment/sweep writer is active or
queued. Retire the fallback definitions in a separate reviewed change; never
treat a label change as a cutover or stop operation.

## Project separation

Pandra and Player Search workflows execute independently; sharing this
orchestration repository does not serialize them. Their concurrency groups are
separate. The trade-off is that GitHub repository secrets share one
repository-level namespace, so every workflow maintainer must be trusted with
the repository's automation configuration.

Keep each project's workflows separate from the other project's files. Do not
create one repository per matrix shard: parallel workers belong inside their
project's workflow. A future split into dedicated Pandra and Player Search
runner repositories is appropriate if stronger secret/permission isolation is
needed. Player Search already has its dedicated runner repository; Pandra's
workflows remain here.
