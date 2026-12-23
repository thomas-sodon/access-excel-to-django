# access-excel-to-django

Demo engagements of [modernization-pipeline](https://github.com/thomas-sodon/modernization-pipeline), a set of Claude Code workflows and tools that rebuild an MS Access app as a Django app and test the new app against the original. One demo is finished: Northwind, below. It rebuilds one Microsoft sample database (611 rows of data), not a client project: there was no real client, the operator answered the open questions and approved the gates, and the quote was simulated, so "the client" below is a simulated one. The pipeline's Excel VBA path has never been run, so the Excel VBA demo (`invoicegen-demo`) has not started and its section is empty. Each engagement section is written at that engagement's S6 stage. What is not done yet is listed under [Status and remaining work](#status-and-remaining-work).

<!-- engagement:northwind-demo -->
## Northwind: an Access database rebuilt in Django

The original is Microsoft's Northwind 2.0 Developer Edition, an Access database template (.accdt) for a small trading company. Its design holds 28 tables, 65 saved queries, 40 forms, 15 reports, 18 VBA modules (6,886 non-blank lines of VBA), 1 macro and 20 data macros. The Django app in [northwind/](northwind/) keeps its four core areas (orders, inventory, purchasing and reports) and the four workflows the client had to keep: order entry to a printable PDF invoice to shipping, inventory levels and restocking, purchase order to receiving to stock update, and the invoice plus four sales and catalog reports. It runs on PostgreSQL and SQL Server.

### Before and after

| Before: the Access order form, reconstructed from its definition | After: the same screen in the Django app |
|---|---|
| ![Access order form, reconstructed](northwind/docs/img/before/frmorderdetails.svg) | ![Django order screen with its invoice](northwind/docs/img/after/order_to_ship-05-invoice.png) |

The before pictures are wireframes drawn from the form definitions, not screenshots, and show no data ([all of them](northwind/docs/img/before/index.md)). The after pictures are screenshots of the new app on synthetic data only: [orders](northwind/docs/img/after/orders-main.png), [inventory](northwind/docs/img/after/inventory-main.png), [purchasing](northwind/docs/img/after/purchasing-main.png), [reports](northwind/docs/img/after/reports-main.png), and every workflow step in the [app README](northwind/README.md#screens).

### Equivalence checks

Each of the 54 kept saved queries of the original is a unit of an equivalence harness. Its reference outputs (the goldens) were recorded by UCanAccess 5.1.8, an open-source engine that reads Access files, running the original's queries on the original data and on three synthetic datasets; they were not recorded by Microsoft Access. The Django app's outputs were compared with them on PostgreSQL and on SQL Server: **the lowest of the 8 cells passed at 1.0** (428 of 428 unit tests; the gate is 0.9 in every cell). 7 of the 54 units use date, formatting or app functions that UCanAccess may evaluate differently from Access, and no confirmation run on Microsoft Access was made for this demo, so for those 7 a pass shows agreement with UCanAccess, not with Access. The rule tests passed 157 of 157 on each database and the end-to-end browser tests 5 of 5. The checks cover the compared query outputs, the written rules and the four workflows, not every behaviour of the original. The full report, with its method and limits: [northwind/docs/equivalence-report.md](northwind/docs/equivalence-report.md).

### Check it yourself

The synthetic-seed checks run on any machine without our tools. With [uv](https://docs.astral.sh/uv/) and a PostgreSQL 16 server:

```sh
cd northwind/app && uv sync
export PG_URL=postgresql://<user>:<password>@127.0.0.1:5432
uv run python -m pytest -c pyproject.toml --rootdir . ../equivalence/tests -p equivalence.plugin \
  --create-db --eq-adapter ../equivalence/adapter.toml --eq-dataset seed-1 --eq-db postgresql \
  --junitxml junit-equivalence-seed-1-postgresql.xml -p no:cacheprovider
DATABASE_URL="$PG_URL/northwind_demo" uv run pytest -q --create-db --ignore=tests/e2e
```

Use `--eq-dataset seed-2` or `seed-3` for the other seeds; [northwind/equivalence/README.md](northwind/equivalence/README.md) and the [app README](northwind/README.md) have the rest, including the end-to-end tests.

### Walkthrough

The narration script is [northwind/docs/walkthrough.md](northwind/docs/walkthrough.md). Licences and credits: [northwind/NOTICE.md](northwind/NOTICE.md).
<!-- /engagement:northwind-demo -->

<!-- engagement:invoicegen-demo -->
<!-- /engagement:invoicegen-demo -->

## Status and remaining work

_As of 2026-12-23._

**Done**

- **The Northwind demo is complete.** It passed all seven stage gates, S0 to S6, on 2026-10-16 and 2026-10-17, in the pipeline's demo mode (the [gates](https://github.com/thomas-sodon/modernization-pipeline/blob/main/engagements/northwind-demo/gates.json) and the [run log](https://github.com/thomas-sodon/modernization-pipeline/blob/main/engagements/northwind-demo/log.md) are in the pipeline repo). The app in [northwind/](northwind/) keeps four areas (orders, inventory, purchasing, reports) and the four workflows described above. It runs on PostgreSQL and SQL Server.
- **Equivalence.** The 54 kept saved queries were compared in 8 cells: 4 datasets (the original data and three synthetic seeds) on each of the 2 databases.
  - 428 of 428 checks passed, 214 per database. On seed 1, 2 report queries return no rows, so that seed has 52 checks per database.
  - The reference outputs were recorded with UCanAccess 5.1.8, not with Microsoft Access.
  - Anyone can re-run the synthetic seeds. The original-data cells ran on the operator's machine and are committed only as digests ([equivalence report](northwind/docs/equivalence-report.md)).
- **Tests.** The rule tests passed 157 of 157 on each database. The browser tests passed 5 of 5; they ran on PostgreSQL only.
- **Stage 1 data move.** All 28 tables (611 rows) were loaded into PostgreSQL and SQL Server. Row counts and per-table digests match the source, with no orphaned foreign-key rows ([Stage 1 report](northwind/docs/stage1-report.md)).
- **CI** passes on `main`: the file guard, and the app workflow (lint, tests on both databases, the harness on the three seeds on both databases, the browser tests).

**Remaining work**, most important first. Size: S is under a day, M a few days, L a week or more. Owner: **operator** means it needs a person (a Windows machine with Microsoft Access, a real client, or a decision); **pipeline** means a change or a run in modernization-pipeline or in this repository.

| # | Remaining | Why it matters | Size | Owner |
|---|---|---|---|---|
| 1 | **The Excel VBA path has never run.** The pipeline's Excel parts (the reference engine for `.xlsm` workbooks, their wireframes, the document renderers) are not built, so `invoicegen-demo` has not started and its README and NOTICE sections are empty. In the pipeline, [`engagements/invoicegen-demo/`](https://github.com/thomas-sodon/modernization-pipeline/tree/main/engagements/invoicegen-demo) holds only `engagement.json`, and [`toolkit/commands/reference.py`](https://github.com/thomas-sodon/modernization-pipeline/blob/main/toolkit/commands/reference.py) points `.xlsm` at `toolkit.reference_xlsm`, which does not exist yet. | The repository is meant to show an Excel VBA rebuild too, and a workbook has no proven path. | L | pipeline (operator at each gate) |
| 2 | **Never run with a real client.** Every Northwind stage ran in demo mode ([run log](https://github.com/thomas-sodon/modernization-pipeline/blob/main/engagements/northwind-demo/log.md)). The operator answered all 35 open questions ([answers.md](https://github.com/thomas-sodon/modernization-pipeline/blob/main/engagements/northwind-demo/answers.md)) and approved the gates, and the [quote](https://github.com/thomas-sodon/modernization-pipeline/blob/main/engagements/northwind-demo/quote.md) was simulated. The client-only steps of the [runbook](https://github.com/thomas-sodon/modernization-pipeline/blob/main/docs/runbook.md) have never run: delivery mode, the consent and AI-terms checks, a client's answers and sign-off, the go-live load and a real purge (the demo ran the purge as a dry run only, [data-retention.md](northwind/docs/data-retention.md)). | This is the path that handles client data. It has never run end to end; only automated tests cover it. | L | operator |
| 3 | **Confirm 7 query outputs on Microsoft Access.** The 7 units listed under Known differences in the [equivalence report](northwind/docs/equivalence-report.md) are qryOrderList, qryProductList, qryProductList_Export, qryPurchaseOrderList, qryrptSalesByEmployee, qryrptSalesByProduct_ByMonth and qryrptSalesByProduct_ByQuarter. Also check in Access that `Nz` on a Null inside arithmetic counts as 0 (TotalCost in qryPurchaseOrderList). | For these 7, a pass shows agreement with UCanAccess, not with Access. | M | operator (needs Windows and Access) |
| 4 | **Rehearse the Stage 1 relink.** Link the Access front end to the PostgreSQL or SQL Server tables, make the front-end changes and run the smoke checklist ([stage1-runbook.md](northwind/docs/stage1-runbook.md), [stage1-frontend-changes.md](northwind/docs/stage1-frontend-changes.md), [stage1-cutover.md](northwind/docs/stage1-cutover.md)). | The data move is proven; the relinked Access app is not. | M | operator (needs Windows and Access) |
| 5 | **The other Windows and Access checks.** Check that current Access can still save an app as a template (`.accdt`), the pipeline's preferred intake (pipeline [proposal.md](https://github.com/thomas-sodon/modernization-pipeline/blob/main/docs/proposal.md), "Client intake"). Run the vcs-export reader on a real msaccess-vcs-addin export: it has read only hand-written fixtures ([`toolkit/tests/fixtures/parse/vcs/`](https://github.com/thomas-sodon/modernization-pipeline/tree/main/toolkit/tests/fixtures/parse/vcs)). | The preferred intake is unverified. Without it, a vcs-export is the only way to get forms, reports and VBA out of a client's `.accdb`. | M | operator (needs Windows and Access), pipeline for fixes |
| 6 | **Real client file types are only partly supported.** A bare `.accdb` or `.mdb` gives tables, data and query SQL only; forms, reports and VBA need a vcs-export made on Windows with Access. Encrypted or password-protected files, and databases with more than one data back end, are a custom quote: no codec is pinned and no password is passed. `.accde` and `.mde` files are refused. See pipeline [proposal.md](https://github.com/thomas-sodon/modernization-pipeline/blob/main/docs/proposal.md) ("Client intake") and [`toolkit/sources/accdb.py`](https://github.com/thomas-sodon/modernization-pipeline/blob/main/toolkit/sources/accdb.py). | The demo started from a template (`.accdt`). None of these cases has been run on a real file. | M | pipeline (operator obtains real files) |
| 7 | **The pipeline needs a Linux host and Claude Code.** Its driver is a Claude Code Workflow-tool script ([`.claude/workflows/run-stage.js`](https://github.com/thomas-sodon/modernization-pipeline/blob/main/.claude/workflows/run-stage.js)) that an orchestrating Claude Code session runs ([runbook](https://github.com/thomas-sodon/modernization-pipeline/blob/main/docs/runbook.md)). Every stage needs bubblewrap, and the environment fixes in [`pipeline.json`](https://github.com/thomas-sodon/modernization-pipeline/blob/main/pipeline.json) assume Ubuntu on x86-64 (`apt-get`, `jq-linux-amd64`, `x86_64-linux-gnu`). The runbook covers no macOS or Windows host. | Someone on a Mac or on Windows can't run the pipeline, and its stages run only from Claude Code. The checks in this repository need neither. | M to document and test on a second machine, L to port | pipeline |
| 8 | **Compare report layouts and report totals with the Access reports.** Today only the app's own view, rule and browser tests check them; the Access reference adapter can't render documents yet (Coverage in the [equivalence report](northwind/docs/equivalence-report.md)). | Report fidelity is not proven. | L | pipeline (operator for the Access side) |
| 9 | **Fix the Stage 1 docs.** They disagree about the `Orders.OrderDate` default: [stage1-frontend-changes.md](northwind/docs/stage1-frontend-changes.md) says it is not carried over, while [stage1-runbook.md](northwind/docs/stage1-runbook.md) says `stage1` creates it. Also, the smoke checklist in [stage1-cutover.md](northwind/docs/stage1-cutover.md) runs real transactions on the live database, with no test-record or cleanup step. | A database administrator following them could add a second default, or change live stock levels. | S | pipeline |
| 10 | **Link demo users to employees.** Users made by `create_demo_users` have no linked employee, so they can't submit or approve purchase orders until an employee gets the same e-mail address ([staging.md](northwind/docs/staging.md), steps 5 and 6). The [app README](northwind/README.md) quick start doesn't say so. | Someone trying the app gets a refusal in purchasing. | S | pipeline |
| 11 | **Retake two screenshots.** The [sales-by-employee screenshot](northwind/docs/img/after/kept_reports-03-sales-by-employee.png) shows an empty chart, because the browser test picks a salesperson with no order totals on seed 1. The [purchase-order "submitted" screenshot](northwind/docs/img/after/purchase_order_to_stock-04-submitted.png) has a cut-off menu. | The showcase images should show data. | S-M | pipeline |
| 12 | **Stop allowing not-implemented units in CI.** CI runs the harness with `--eq-allow-not-implemented` ([northwind.yml](.github/workflows/northwind.yml)). The file is generated, so the fix belongs in the pipeline's template. | CI would still pass if a unit's implementation were removed. | S | pipeline |
| 13 | **UI and model polish from the S4 and S5 reviews.** The tax rate shows as a whole percent. Inventory shows money with 4 decimals, and its Discontinued filter shows "Unknown". Inventory and purchasing show Django's generic validation messages, and purchasing uses default date formats. Two plain indexes (Orders.OrderDate, PurchaseOrders.SubmittedDate) are not modelled. | These are visible inconsistencies in the demo. | S-M | pipeline |
| 14 | **Not deployed.** There is no live demo, the [deploy guide](northwind/docs/deploy/README.md) has not been tried, and there has been no backup-restore drill. | Visitors have to install the app to try it. | S-M | operator decides |
| 15 | **Frozen dependencies.** They are frozen at 2026-10-16 (Django 5.2.18; `exclude-newer` in [pyproject.toml](northwind/app/pyproject.toml)), with no update process. | Security fixes released after that date are not picked up. | S | operator decides |
| 16 | **Bring the pipeline's templates in line with this repository's doc fixes.** A new S0 or S6 run would write back the generator's "Not open source" licence answer, the old "without a licence" wording about Northwind, absolute host paths in the handover docs, and a health check without its example-defaults note. | Regenerating a document would undo fixes made by hand here. | S | pipeline |

## Licence and contact

Our code and documents are under the MIT licence in [LICENSE](LICENSE); third-party material keeps its own licence, credited in [NOTICE.md](NOTICE.md). Microsoft, Access and Northwind are trademarks of the Microsoft group of companies; this demo is not affiliated with or endorsed by Microsoft.

Built by Thomas Sodon: [thomassodon.com](https://thomassodon.com).
