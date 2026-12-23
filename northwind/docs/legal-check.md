# Legal check: Northwind

This page checks that everything this repository publishes for the Northwind demo may be published: each path is our own work, derived from Microsoft's Northwind 2.0 names and structure only, third-party material under a licence that allows it and credited in [NOTICE.md](../NOTICE.md), or synthetic data. The plan was for the repository `thomas-sodon/access-excel-to-django` to stay private until the S6 demo gate and become public after it. At the gate the operator decided not to publish; the repository was made public later (see Decision). The S6 handover wrote the first three sections and the Pre-flip checks table; the operator fills that table's Date, Commit and Result columns and the Decision.

## What is published

| Path | What it is | Class | Note |
|---|---|---|---|
| `northwind/README.md` | The app README: what it does, screens, how to run, test and verify it | own work | |
| `northwind/NOTICE.md` | Packages, bundled third-party files, THIRD_PARTY.md texts, template licence, source credit | own work | quotes third-party licence texts as their licences require |
| `northwind/.gitignore` | Ignore rules | own work | |
| `northwind/analysis/` | Business rules (`rules.json`, `rules.md`), keep/drop list, interfaces | derived from third-party names and structure | rules paraphrased from the scrubbed design; object, table and column names used as identifiers; no data, VBA, query or macro text |
| `northwind/app/` | The Django app, its tests and fixtures | own work | generated from cookiecutter-django (third-party licensed, BSD-3-Clause, credited in NOTICE.md); `legacy/` models carry the original's table and column names (derived from third-party names and structure); `core/vbacompat.py` follows Jackcess's documented behaviour, no Jackcess code (Apache-2.0, credited); Chart.js 4.5.1 vendored unchanged in `reports/static/reports/vendor/` (third-party licensed, MIT, credited); test fixtures hand-written or synthetic |
| `northwind/docs/` | Runbook, deploy checklist, data policy, access, retention, Stage 1 documents, health check, equivalence report, this page, the walkthrough script | own work | `img/after/` screenshots of the new app on synthetic seed 1 (own work, synthetic data); `img/before/` wireframes reconstructed from the form definitions (derived from third-party names and structure; no data, no screenshot of Access); `health-check.md` and the report hold counts and names only |
| `northwind/equivalence/` | The vendored equivalence harness and `results.json` | own work | `results.json` holds counts and unit names only |
| `northwind/goldens/` | Synthetic datasets `seed-1` to `seed-3` with their expected outputs; `manifest.json`; `params.json`; `reference/functions/` | synthetic data | the seeds are invented rows generated from the data model; the manifest holds unit names, statuses and HMAC-SHA256 digests of the outputs on the original data, not the outputs; `params.json` holds parameter names and seed values only; `reference/functions/` are our own rewrites of the original's stock functions as queries over its table and column names (derived from third-party names and structure) |
| `README.md` (root) | Repository README: shared header and one section per engagement | own work | the Northwind section embeds pictures from `northwind/docs/img/`; this engagement does not write the header or other engagements' sections |
| `NOTICE.md` (root) | Shared one-line header and one section per engagement | own work | the Northwind section credits the source, the trademarks and the Northwind app's third-party material; this engagement does not write the header or other engagements' sections |
| `LICENSE` (root) | MIT licence for our own code | own work | |
| `.gitignore`, `.gitattributes` (root) | Git settings | own work | |
| `.pre-commit-config.yaml` (root) | Hooks that forbid source and sample file types, ruff and djLint | own work | uses third-party hooks by reference (pre-commit-hooks, ruff, djLint), not copied |
| `.github/` (root) | CI workflows: the guard and the Northwind app CI | own work | uses third-party GitHub Actions by reference |

Not published: the source template (`northwind.accdt`), its data, exports, VBA, queries, macros and images, the goldens and results on the original data, the walkthrough video and every other file of the private directory. The guard and the pre-commit hooks check every commit for them.

## Derived from third-party material

The original is Microsoft's Northwind 2.0 Developer Edition, an Access database template (.accdt) that is Microsoft's copyright and is offered for download under Microsoft's terms, not an open-source licence. From it we derived, and publish:

- **Names.** Table, column, query, form, report and code-list names, used as identifiers in the rules, the Django models (`legacy/`), the URL names (`form_<form>`, `report_<report>`), the equivalence units and the goldens' parameter names.
- **Structure.** The table layout and relations (as Django models and migrations), the workflows and screens (as Django views), and the before wireframes, which `toolkit wireframe` reconstructed from the form definitions' sections, control types, positions and captions, without data, row sources, expressions or code.
- **Behaviour, paraphrased.** Every business rule in `analysis/rules.md` is written in our own words from the scrubbed design. The app implements those statements in new code. `goldens/reference/functions/` restates four stock functions and two report-period functions as our own queries over the original's names.
- **Behaviour, checked.** The goldens on the original data were recorded on our side with UCanAccess 5.1.8 (Jackcess 5.1.7, HSQLDB 2.7.4) running the original's queries, not with Microsoft Access; only their digests are published. 7 of the 54 kept units are flagged `needs_access_confirmation` and were not confirmed on Microsoft Access (no Windows + Access run for this demo); the public README, app README and walkthrough say so and point to the report's Known differences.

Never copied or published: data values, VBA, query SQL, macro text, images, report layouts as files, the template file or any export of it. The tools that read the template (the pipeline's `mp-data` and toolkit) are not part of this repository.

## Licences

- **Our code:** MIT, in the root [LICENSE](../../LICENSE), for our own work only. `app/pyproject.toml` declares `license = "MIT"` to match (corrected 2026-12-23; it had kept the project generator's default).
- **The source:** Northwind 2.0 is Microsoft's copyright and is offered under Microsoft's terms, not an open-source licence, so we use only its names and structure, as above, and never redistribute the file, its data or its VBA. Microsoft, Access and Northwind are Microsoft trademarks; the demo states it is not affiliated with Microsoft.
- **cookiecutter-django** (tag 2026.03.09): BSD-3-Clause; its full licence text is in [NOTICE.md](../NOTICE.md).
- **Jackcess** 5.1.7: Apache-2.0; behaviour reference only, its notice reproduced in `app/northwind/core/THIRD_PARTY.md` and NOTICE.md.
- **Chart.js** 4.5.1: MIT; vendored unchanged with its licence header, sha256 recorded in `app/northwind/reports/THIRD_PARTY.md` and NOTICE.md.
- **htmx** 2.0.10: 0BSD, inside django-htmx (MIT), installed from PyPI.
- **Microsoft ODBC Driver 18 for SQL Server** 18.6.2.2: Microsoft's proprietary licence, bundled by mssql-python through mssql-python-odbc, installed from PyPI at deploy time and never committed.
- **Runtime packages:** 65 packages listed in NOTICE.md with their licences: permissive (MIT, BSD, Apache-2.0, MPL-2.0, PSF-2.0, MIT-CMU, MIT-0), plus psycopg (LGPL-3.0-only), pyphen (GPL-2.0-or-later OR LGPL-2.1-or-later OR MPL-1.1) and text-unidecode (Artistic-1.0 OR GPL-2.0-or-later). None is in the repository; they are installed unmodified from PyPI, which their licences allow alongside MIT code.
- **Bootstrap** 5.2.3 (MIT) is loaded from cdnjs at run time and not bundled.

## Pre-flip checks

Run at the S6 demo gate in the target repository, on the merged main, with the commands of the orchestrator runbook (pipeline `docs/runbook.md` section 6, steps 3 to 9). Every check must pass before the repository is made public. The operator fills Date, Commit (`origin/main`) and Result. The rows dated 2026-10-17 are the S6 gate's run. The rows dated 2026-12-23 are a re-check made after the repository was public, on a fresh mirror clone that holds every branch and pull-request ref; they do not replace the gate's results.

| # | Check | Command | Date | Commit | Result |
|---|---|---|---|---|---|
| 1 | Fetch everything | `git -C <target repo> fetch --all --prune --tags` | 2026-10-17 | 033b23a | pass |
| 2 | Delete every remote stage branch whose pull request was merged | for each remote branch other than main: `gh pr list -R thomas-sodon/access-excel-to-django --head <branch> --state merged --json number --jq length` is at least 1, then `git -C <target repo> push origin --delete <branch>` | 2026-10-17 | 033b23a | pass: no remote stage branch left (each merge deleted its branch) |
| 3 | No unmerged branch is left | `git -C <target repo> fetch --prune && test -z "$(git -C <target repo> branch -r --no-merged origin/main)"` | 2026-10-17 | 033b23a | pass: prints nothing |
| 4 | No copied source anywhere in history | `mp-data guard $HOME/sourcecode/modernization-pipeline/engagements/northwind-demo/engagement.json --repo $HOME/sourcecode/modernization-pipeline --repo $HOME/sourcecode/access-excel-to-django --history` | 2026-10-17 | 033b23a | pass: 1,540 files, 0 failures |
| 5 | No forbidden file name ever committed | `git -C <target repo> log --all --name-only --format= \| sort -u \| grep -Ei '[.](accdt\|accdb\|accde\|mdb\|mde\|laccdb\|ldb\|mdw\|xlsm\|xlsb\|xls\|xlam\|bas\|cls\|frm\|frx\|msg\|bak\|pdf\|eml\|xlsx)$\|^(private\|data\|vendor)/'; test $? -eq 1` | 2026-10-17 | 033b23a | pass: prints nothing |
| 6 | Every GitHub Actions run of the private period deleted | `gh run list -R thomas-sodon/access-excel-to-django --limit 1000 --json databaseId --jq '.[].databaseId'`, then `gh run delete <id> -R thomas-sodon/access-excel-to-django` for each | 2026-10-17 | 033b23a | not run: the repository stays private (see Decision); run it before any future flip |
| 7 | Every pull request title, body and comment read; none mentions client material, private paths or internal notes | `gh pr list -R thomas-sodon/access-excel-to-django --state all --limit 200 --json number,title,body,comments`, fixing any with `gh pr edit <number> --body-file <file>` | 2026-10-17 | 033b23a | pass after fixes: 19 edits over PRs #1 to #7 (absolute and private paths, two possible data values, internal run notes), applied through the REST API (`gh api -X PATCH repos/thomas-sodon/access-excel-to-django/pulls/<n> -F body=@<file>`) because `gh pr edit` fails on the Projects (classic) deprecation; main commit messages carry no PR bodies |
| 1 | Fetch everything | `git clone --mirror https://github.com/thomas-sodon/access-excel-to-django.git <mirror>` | 2026-12-23 | 43a78b4 | pass |
| 2 | Delete every remote stage branch whose pull request was merged | `git -C <mirror> branch` | 2026-12-23 | 43a78b4 | pass: `main` is the only branch |
| 3 | No unmerged branch is left | `test -z "$(git -C <mirror> branch --no-merged main)"` | 2026-12-23 | 43a78b4 | pass after fixes: the branches of PRs #9 (`add-answerable-ai-review`) and #10 (`ci/metronome-runners`), both closed without merging, were deleted on 2026-12-23; then prints nothing |
| 4 | No copied source anywhere in history | as in the 2026-10-17 row | 2026-12-23 | 43a78b4 | not re-run: it needs the source file, which stays in the operator's private directory. Since the 2026-10-17 run, main has gained only PR #8 (this page and two end-to-end test files), and the 2026-12-16 history rewrite left every file unchanged (see below) |
| 5 | No forbidden file name ever committed | as in the 2026-10-17 row, with `-C <mirror>`, so it covers every branch and pull-request ref | 2026-12-23 | 43a78b4 | pass: prints nothing |
| 6 | Every GitHub Actions run of the private period deleted | as in the 2026-10-17 row | 2026-12-23 | 43a78b4 | not done, by decision: the 58 runs (2026-10-16 to 2026-12-17) and their 46 test-result artifacts are kept (see Decision) |
| 7 | Every pull request title, body and comment read; none mentions client material, private paths or internal notes | `gh api 'repos/thomas-sodon/access-excel-to-django/pulls?state=all'`, plus each pull request's comments and review comments | 2026-12-23 | 43a78b4 | pass: PRs #1 to #10 read; they have no comments or review comments, and no title or body mentions client material or private paths. #7 and #8 say the repository stays private, which was true when they were written (see Decision); #9 and #10 were closed without merging and only propose CI changes |

`<target repo>` is the operator's local clone of `thomas-sodon/access-excel-to-django`, `$HOME/sourcecode/access-excel-to-django`; `<mirror>` is a fresh mirror clone of the repository. `033b23a`, the commit of the 2026-10-17 rows, is main as it was before the 2026-12-16 history rewrite. The rewrite left every file unchanged: `033b23a` and today's `32d1f48` have the same tree, and so do the old and new heads of main (`bd2d5f2` and `43a78b4`). `033b23a` is still reachable through the pull-request refs.

## Decision

**Published.** 2026-12-23, Thomas Sodon (operator): the repository is public and stays public. It was made public by 2026-12-16; the exact date is not recorded, and GitHub's event feed no longer shows it. No re-run of the pre-flip checks before the flip is recorded. They were re-run on 2026-12-23 on `43a78b4` (the rows dated 2026-12-23 above): checks 1, 2, 3, 5 and 7 pass, check 3 after the two branches of the closed, unmerged PRs #9 and #10 were deleted; check 4 was not re-run, because it needs the private source file; since its 2026-10-17 pass, main has gained only PR #8 (see row 4). Check 6: the Actions runs of the private period were kept, not deleted. A 2026-12-23 scan of the logs, artifacts and metadata of all 139 Actions runs of this repository and the pipeline repository (58 of them here, with 46 test-result artifacts) found no credentials, private paths or data values in them. The only exposure it found was commit-author metadata on the old runs and pull-request commits, which the owner reviewed and accepted. The 2026-10-17 entry below is kept as the record of the S6 gate.

**Do not publish.** 2026-10-17, Thomas Sodon (operator): nothing is made public. The repository stays private, there is no visibility flip and no fallback public repository, and the walkthrough video is recorded locally (synthetic seed-1 data only) and not uploaded. Checks 1 to 5 and 7 passed on `033b23a`; check 6 (deleting the Actions runs of the private period) is left for a future publishing decision, which must run every check again first.
