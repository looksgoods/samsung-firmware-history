# Samsung Galaxy firmware build history (FirmwareIndex.com)

Every firmware build Samsung's public update servers (FUS) report for Galaxy phones, tablets and watches,
per model code and region code (CSC). Snapshot of November 29, 2026.

| File | Rows | Content |
|---|---|---|
| `builds.csv.gz` | 867,935 | One row per model code, region and build |
| `regions.csv` | 241 | CSC code to country or carrier |
| `security-update-lag-by-region.csv` | 123 | Days each region trails the first region, security updates Nov 2025 to Oct 2026 |
| `patch-arrival-by-month.csv` | 2,562 | Per security patch month (June to November 2026) and model code: first build with that patch level or newer |

Coverage: 2,669 model codes, 232 region codes, release dates up to November 27, 2026; 4,252 rows are beta builds.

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
| `release_date` | Date Samsung's server reports for the build (UTC) |

## Method

Daily queries of Samsung's public firmware update servers per model code and region code. Nothing is copied
from other firmware sites. The data contains metadata only, no firmware files.

`security-update-lag-by-region.csv`: for each model code and build month, the first release date in any region
is day 0. A region's lag is its own first release date minus day 0. Only security updates released between
November 1, 2025 and October 31, 2026 that reached at least 10 regions count (1,824 updates, 297 model codes,
59,708 regional releases). Regions with fewer than 200 releases or fewer than 40 model codes are left out.
Model codes are regional hardware variants, so a US carrier is compared with other US carriers, not with Europe.

## patch-arrival-by-month.csv (added December 2, 2026)

One row per security patch month and model code that has received a build with that patch level or a newer one.
The patch level comes from Samsung's own release notes per build, not from the build number. Columns: `patch_month`,
`model`, `device`, `first_build_date` (first region, UTC), `days_after_1st` (days after the 1st of the patch month),
`first_csc`, `pda`, `regions_with_patch` (regions listing such a build as of December 2, 2026). Beta builds are left out.
Updated daily at https://firmwareindex.com/samsung-security-update/ (data/patch-arrival.csv).

## Limits

- Samsung's servers do not report the security patch level of a build; `patch-arrival-by-month.csv` takes it from Samsung's
  release notes, which are missing for some builds.
- Region lists per model were discovered by probing; a region may be missing.
- Release dates are the server's dates, not the day an update reached a given phone.

## Licence and citation

Data: CC BY 4.0. Cite as: FirmwareIndex.com (2026): Samsung Galaxy firmware build history, version 2026-12-02
(build files: snapshot November 29, 2026; patch arrival: December 2, 2026).
https://firmwareindex.com/

FirmwareIndex.com is not affiliated with Samsung Electronics.
