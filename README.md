# Samsung Galaxy firmware build history (FirmwareIndex.com)

Every firmware build Samsung's public update servers (FUS) report for Galaxy phones, tablets and watches,
per model code and region code (CSC). Updated weekly; this version: December 29, 2026.

| File | Rows | Content |
|---|---|---|
| `builds.csv.gz` | 879,992 | One row per model code, region and build |
| `regions.csv` | 241 | CSC code to country or carrier |
| `security-update-lag-by-region.csv` | 123 | Days each region trails the first region, security updates December 2025 to November 2026 |
| `patch-arrival-by-month.csv` | 3,196 | Per security patch month (June 2026 to December 2026) and model code: first build with that patch level or newer |

Coverage: 2,669 model codes, 232 region codes, release dates up to December 29, 2026; 4,456 rows are beta builds.
On Hugging Face the files are in `data/`.

## Columns of builds.csv

| Column | Meaning |
|---|---|
| `model` | Samsung model code, e.g. `SM-S928B` |
| `csc` | Three-character region or carrier code, e.g. `EUX` |
| `pda` | Build number (AP/PDA part), e.g. `S928BXXS6EZK1` |
| `csc_version`, `modem` | CSC and modem (CP) parts of the firmware version |
| `is_beta` | `t` for beta builds |
| `update_type` | `security` or `feature`, read from the build number; empty where the scheme does not apply |
| `bootloader_bit` | Bootloader (binary) revision read from the build number; unreliable for models before about 2016 |
| `android`, `os_name` | Android major version as reported by Samsung |
| `build_year`, `build_month` | Compile month encoded in the build number |
| `release_date` | Date Samsung's server reports for the build, converted from Korean time to UTC. Often one day before the Korean date shown on firmwareindex.com. Versions from January 2027 on use the Korean date |

## Method

Daily queries of Samsung's public firmware update servers per model code and region code. Nothing is copied
from other firmware sites. The data contains metadata only, no firmware files.

`security-update-lag-by-region.csv`: for each model code and build month, the first release date in any region
is day 0. A region's lag is its own first release date minus day 0. Only security updates of the last 12 full months
that reached at least 10 regions count. Regions with fewer than 200 releases or fewer than 40 model codes are left out.
Model codes are regional hardware variants, so a US carrier is compared with other US carriers, not with Europe.

`patch-arrival-by-month.csv`: one row per security patch month and model code that has received a build with that
patch level or a newer one. The patch level comes from Samsung's own release notes per build, not from the build number.
Columns: `patch_month`, `model`, `device`, `first_build_date` (first region, converted to UTC, see `release_date`), `days_after_1st`, `first_csc`, `pda`,
`regions_with_patch`. Beta builds are left out. Live version: https://firmwareindex.com/samsung-security-update/

## Limits

- Samsung's servers do not report the security patch level of a build; the patch table takes it from Samsung's
  release notes, which are missing for some builds.
- Region lists per model were discovered by probing; a region may be missing.
- Release dates are the server's dates, not the day an update reached a given phone.

## Reports and tables built on this data

- [Samsung Patch Rollout Report](https://firmwareindex.com/samsung-security-update/#reports): one fixed edition per patch month, with charts, uncertainty and CSV
- [Samsung patch delay by carrier and country, Q3 2026](https://firmwareindex.com/samsung-patch-delay-report/2026-q3/)
- [Samsung CSC codes](https://firmwareindex.com/regions/): country or carrier and firmware group per code, CSV
- [Samsung update policy by model](https://firmwareindex.com/samsung-update-policy/): promised updates and end dates per device family, CSV
- [Methodology](https://firmwareindex.com/methodology/): sources, checks and known gaps

## Where else

Per-model pages, updated daily: https://firmwareindex.com/ (e.g. https://firmwareindex.com/samsung/sm-s928b/) ·
JSON API: https://firmwareindex.com/open-data/ · Archived versions with DOI: https://doi.org/10.5281/zenodo.24657288

## Licence and citation

Data: CC BY 4.0. Cite as: FirmwareIndex.com (2026): Samsung Galaxy firmware build history, version 2026-12-29.
https://firmwareindex.com/

FirmwareIndex.com is not affiliated with Samsung Electronics.
