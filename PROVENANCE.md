# Provenance: Hawaii 2026 Regular Session

This repo is the archive of one finished legislative session: **Hawaii 2026 Regular Session**
(OpenStates session id `2026`, 2026-01-21 to 2026-05-08). It holds only that session's folder:

    country:us/state:hi/sessions/2026/

| | |
|---|---|
| Bills | 6,728 |
| Files | 39,323 |
| Bills with roll-call votes | 3,127 |
| OpenStates' count when copied | 6,728 (API 2026-11-28) |
| Copied from | [`govbot-history/hi-legislation-data`](https://github.com/govbot-history/hi-legislation-data) (until 2026-11-27: `govbot-data/hi-legislation`) |
| Source commit | [`c7f92fce2423bfa1bf9dd0c297b68f2504568992`](https://github.com/govbot-history/hi-legislation-data/tree/c7f92fce2423bfa1bf9dd0c297b68f2504568992) (2026-11-27T21:00:30+00:00) |
| Copied on | 2026-11-29 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/hi-legislation-scraper`](https://github.com/govbot-history/hi-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/hi-legislation-data.git src
    git -C src checkout c7f92fce2423bfa1bf9dd0c297b68f2504568992
    diff -r src/country:us/state:hi/sessions/2026 country:us/state:hi/sessions/2026   # no output: identical

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
