# Daily results

**As of 2027-01-02 UTC**

[Confirmed findings](FINDINGS.md)

## Latest results · 2027-01-02 UTC

### Coverage

| Metric | Total |
|---|---:|
| Runs | 1 |
| Partial runs | 0 |
| Attempts | 128 |
| Advertised endpoints | 13,131 |
| **Completed comparisons** | **101** |
| Inconclusive checks | 27 |

### Findings

| Metric | Total |
|---|---:|
| Initial mismatches | 83 |
| Reproduced mismatches | 18 |
| Known-list matches | 101 |
| **New findings** | **0** |

Counts are summed across runs.

## How to read these results

### Coverage

- **Runs** counts the collection cycles included in the UTC day.
- **Partial runs** counts cycles that produced results with a planned input or part of the coverage missing.
- **Attempts** counts outbound connection attempts, including failed connections and repeat checks.
- **Advertised endpoints** counts IP and port pairs learned from peer lists. Each pair is counted once per run and can appear in other runs.
- **Completed comparisons** counts connections that returned all expected IDs or showed a mismatch before a later reply failed.
- **Inconclusive checks** counts attempts that ended before a match or mismatch could be established.

### Findings

- **Initial mismatches** counts endpoints that returned different IDs during a check before independent confirmation.
- **Reproduced mismatches** counts endpoints where a separate check from an independent network also returned different IDs.
- **Known-list matches** counts mismatching endpoints already covered by the community ban list, including its address ranges.
- **New findings** counts reproduced mismatches absent from both the ban list and the project's prior findings.

<details>

<summary>Earlier daily results</summary>

### Coverage

| UTC date | Runs | Partial runs | Attempts | Advertised endpoints | Completed comparisons | Inconclusive checks |
|---|---:|---:|---:|---:|---:|---:|
| 2027-01-01 | 48 | 0 | 6,144 | 611,900 | 4,539 | 1,605 |
| 2026-12-31 | 48 | 0 | 6,144 | 541,659 | 3,773 | 2,371 |
| 2026-12-30 | 48 | 0 | 6,144 | 542,068 | 3,727 | 2,417 |
| 2026-12-29 | 48 | 1 | 6,144 | 591,606 | 4,305 | 1,839 |
| 2026-12-28 | 48 | 9 | 6,144 | 487,690 | 3,112 | 3,032 |
| 2026-12-27 | 48 | 19 | 6,144 | 596,946 | 4,369 | 1,775 |
| 2026-12-26 | 48 | 19 | 6,144 | 525,101 | 3,562 | 2,582 |
| 2026-12-25 | 48 | 14 | 6,144 | 576,552 | 4,105 | 2,039 |
| 2026-12-24 | 48 | 6 | 6,144 | 561,221 | 3,991 | 2,153 |
| 2026-12-23 | 48 | 4 | 6,144 | 523,481 | 3,500 | 2,644 |
| 2026-12-22 | 48 | 4 | 6,144 | 600,770 | 4,433 | 1,711 |
| 2026-12-21 | 48 | 9 | 6,144 | 499,811 | 3,255 | 2,889 |
| 2026-12-20 | 48 | 6 | 6,144 | 580,636 | 4,231 | 1,913 |
| 2026-12-19 | 48 | 3 | 6,144 | 522,612 | 3,558 | 2,586 |
| 2026-12-18 | 48 | 2 | 6,144 | 556,099 | 3,847 | 2,297 |
| 2026-12-17 | 48 | 3 | 6,144 | 594,247 | 4,371 | 1,773 |
| 2026-12-16 | 48 | 4 | 6,144 | 483,692 | 3,039 | 3,105 |
| 2026-12-15 | 48 | 1 | 6,144 | 596,300 | 4,333 | 1,811 |
| 2026-12-14 | 48 | 10 | 6,144 | 515,744 | 3,515 | 2,629 |
| 2026-12-13 | 48 | 0 | 6,144 | 572,121 | 3,984 | 2,160 |
| 2026-12-12 | 48 | 2 | 6,144 | 584,619 | 4,238 | 1,906 |
| 2026-12-11 | 48 | 8 | 6,144 | 502,123 | 3,236 | 2,908 |
| 2026-12-10 | 48 | 3 | 6,144 | 599,270 | 4,410 | 1,734 |
| 2026-12-09 | 48 | 5 | 6,144 | 559,013 | 3,930 | 2,214 |
| 2026-12-08 | 48 | 1 | 6,144 | 513,944 | 3,193 | 2,951 |
| 2026-12-07 | 48 | 0 | 6,144 | 598,972 | 4,414 | 1,730 |
| 2026-12-06 | 48 | 7 | 6,144 | 593,249 | 4,375 | 1,769 |
| 2026-12-05 | 48 | 2 | 6,144 | 592,308 | 4,356 | 1,788 |
| 2026-12-04 | 60 | 9 | 7,680 | 669,742 | 4,597 | 3,083 |
| 2026-12-03 | 24 | 24 | 3,072 | 245,507 | 2,176 | 896 |
| 2026-12-02 | 24 | 24 | 3,072 | 204,601 | 2,407 | 665 |
| 2026-12-01 | 8 | 8 | 864 | 53,205 | 700 | 164 |

### Findings

| UTC date | Initial mismatches | Reproduced mismatches | Known-list matches | New findings |
|---|---:|---:|---:|---:|
| 2027-01-01 | 3,306 | 1,232 | 4,165 | 0 |
| 2026-12-31 | 3,476 | 297 | 3,718 | 0 |
| 2026-12-30 | 3,719 | 0 | 3,713 | 0 |
| 2026-12-29 | 4,305 | 0 | 4,305 | 0 |
| 2026-12-28 | 3,099 | 0 | 2,644 | 0 |
| 2026-12-27 | 4,367 | 2 | 2,683 | 0 |
| 2026-12-26 | 3,561 | 0 | 2,268 | 0 |
| 2026-12-25 | 4,095 | 0 | 2,931 | 0 |
| 2026-12-24 | 3,991 | 0 | 3,706 | 0 |
| 2026-12-23 | 3,481 | 2 | 3,476 | 0 |
| 2026-12-22 | 4,432 | 1 | 4,432 | 0 |
| 2026-12-21 | 3,236 | 1 | 3,232 | 0 |
| 2026-12-20 | 4,214 | 3 | 4,214 | 0 |
| 2026-12-19 | 3,550 | 3 | 3,550 | 0 |
| 2026-12-18 | 3,795 | 14 | 3,796 | 0 |
| 2026-12-17 | 4,332 | 39 | 4,352 | 0 |
| 2026-12-16 | 2,969 | 21 | 2,973 | 1 |
| 2026-12-15 | 4,240 | 92 | 4,289 | 0 |
| 2026-12-14 | 3,434 | 75 | 3,466 | 1 |
| 2026-12-13 | 3,685 | 218 | 3,834 | 0 |
| 2026-12-12 | 4,012 | 225 | 4,157 | 0 |
| 2026-12-11 | 2,781 | 235 | 2,926 | 0 |
| 2026-12-10 | 3,507 | 902 | 4,180 | 0 |
| 2026-12-09 | 3,119 | 808 | 3,695 | 0 |
| 2026-12-08 | 2,230 | 563 | 2,603 | 0 |
| 2026-12-07 | 2,231 | 2,148 | 4,144 | 0 |
| 2026-12-06 | 2,261 | 2,107 | 4,088 | 0 |
| 2026-12-05 | 2,213 | 2,115 | 4,068 | 0 |
| 2026-12-04 | 1,946 | 1,961 | 3,657 | 4 |
| 2026-12-03 | 402 | 366 | 642 | 0 |
| 2026-12-02 | 123 | 149 | 230 | 2 |
| 2026-12-01 | 57 | 18 | 57 | 0 |

</details>
