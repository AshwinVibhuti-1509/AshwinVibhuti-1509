# Activity provenance

**Observed GitHub record · AshwinVibhuti-1509**

Reporting period: 2025-12-04 through 2026-12-03, inclusive. Retrieved 2026-12-04T05:32:30Z. Evaluated 2026-12-04T05:32:31Z UTC status: **current at build**.

[Validated snapshot](../data/collections/20261204T053230Z/snapshot.json) · [Collection receipt](../data/collections/20261204T053230Z/provenance.json) · [Schema](../data/snapshot.schema.json)

## Repository activity

Scope: four-showcased-public-repositories. Other owned repositories and third-party collaborations are outside this sample.

| Measure | Raw count | Axis maximum | Definition |
|---|---:|---:|---|
| Commits | 18 | 140 | GitHub-linked author, default-branch history reachable from the captured tip, by UTC author date. Each SHA counts once per repository. |
| Pull requests | 1 | 20 | Pull requests opened by the account, by UTC creation date, including closed requests. |
| Reviews | 0 | 16 | Submitted review objects by the account, by UTC submission date. Subsequent reviews count separately. |
| Issues opened | 0 | 12 | Issues opened by the account, by UTC creation date, excluding pull requests. |
| Repositories contributed to | 4 | 4 | Distinct featured repositories with at least one of the four event types above. |
| Active days | 7 | 365 | Distinct UTC dates with at least one of those four event types across the featured repositories. |

Unavailable measures: none. Each spoke and bar uses raw count divided by the displayed maximum. A scale doubles from its established floor until it contains the observed count. Missing measures suppress the radar polygon.

## Profile calendar

Scope: profile-visible-may-include-restricted. GitHub’s public calendar can include restricted contribution aggregates. Repository event counts and calendar counts have different definitions.

| From | Through | Known dates | Unavailable dates | Known contributions | Known occupied dates | Known peak |
|---|---|---:|---:|---:|---:|---:|
| 2025-12-04 | 2026-12-03 | 365 | 0 | 407 | 46 | 50 |
| 2026-11-06 | 2026-12-03 | 28 | 0 | 64 | 12 | 13 |

Missing dates retain null counts and dashed foundations. Partial totals sum only known dates. If every date is missing, the aggregate is unavailable.

## Retrieval and limits

Read-only anonymous GitHub REST requests enumerated default-branch commits, issues, PRs and their reviews in the four public repositories. Pages contain up to 100 rows and stop on a short page. Duplicate IDs, malformed responses or the page guard invalidate a feed. Rate limits, history changes and API availability can affect later refreshes. UTC dates use the linked account identity. Snapshot consistency across endpoints is best effort.

| Public repository | Captured tip | Successful pages across endpoints | Incomplete feeds |
|---|---|---:|---|
| fraud-first-aid | da0b1d41 | 5 | none |
| alibi-zero | 72ed69ed | 4 | none |
| Lumen-Leap | 1c3eb6ec | 4 | none |
| ghost-data-audit | 8dc4e628 | 4 | none |

The collector joined public calendar tooltips to exact ISO dates in each year fragment. Source fragments: [Calendar 2025](https://github.com/users/AshwinVibhuti-1509/contributions?from=2025-01-01&to=2025-12-31) · [Calendar 2026](https://github.com/users/AshwinVibhuti-1509/contributions?from=2026-01-01&to=2026-12-31).

A record is stale once the retrieval or close of the reporting period is more than seven days before the build clock. A failed refresh keeps the previously selected local candidate.
