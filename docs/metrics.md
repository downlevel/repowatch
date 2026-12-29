# Reading the numbers

| Display | Meaning |
| --- | --- |
| Visitors | Sum of daily unique visitors, also summed across repositories; not distinct people over the whole period |
| Clones excl. CI | Daily git clones minus estimated CI checkouts, clamped at zero per day and summed; the raw total and CI share are shown below. Bots, mirrors and your own clones remain included |
| Stars | Total at the latest snapshot, including today; the overview table shows the star balance below it |
| Star balance | Net change in observed star counters through yesterday (UTC), including losses. Counts from zero for repositories first observed on the day they were created |
| Estimated stars (dashed) | Repository page only: daily totals before tracking began, rebuilt from the `starred_at` dates of the current stargazers. A lower bound, since stars removed later are no longer listed; never counted in the star balance. Needs the stargazers list ([token access](github-access.md)) |
| Release total | Cumulative GitHub asset downloads at the latest snapshot, across releases; separate from PyPI |
| In-period downloads | Observed release counter increase plus PyPI downloads through yesterday; excludes the initial baseline when tracking began inside the period |
| Daily release downloads | Day-over-day increase in asset counters, for all releases or one tag, through yesterday; a day is a gap when the previous day was not observed or an asset was deleted or reset. A release first seen after tracking began counts from zero on its first day |
| Referring sites / popular pages | GitHub's top entries from the latest 14-day snapshots; independent of the period selector |
| External activity | Recorded issues, PRs and conversation comments from other people, excluding recognised bots |
| CI checkouts | An estimate from workflow job step names; the difference from clone counts does not measure human users |

## Periods and coverage

Periods use complete **UTC days**. Missing observations are distinct from zero. Daily trend
tooltips report how many repositories contribute; changing coverage can change the aggregate.
The table shows per-repository traffic coverage. Comparisons identify when only a subset
of repositories is comparable. Coverage counts stored dates, not successful collection of
every individual source. Unseen events in the feed are independent of the selected period.

**Release total and period increase are different values.** The latest cumulative release
total can include today; period counts and daily trends exclude today's partial UTC day.

## Release assets

Asset counts include files such as checksums and signatures unless they match
`IGNORE_RELEASE_ASSETS` (comma-separated names or glob patterns, e.g. `version.json,*.sha256`),
which the collector skips; already stored snapshots are not removed. In daily release trends,
deleted assets and reset counters leave gaps. Period counter differences can still be affected
by changes in the asset inventory; they are observed changes, not a measure of distinct installs.
A download, clone or visit does not establish a human user or prove attribution to a launch.
