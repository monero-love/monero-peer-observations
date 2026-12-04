# Daily results

**As of 2026-12-04 UTC**

[Confirmed findings](FINDINGS.md)

## Latest results · 2026-12-04 UTC

### Coverage

| Metric | Total |
|---|---:|
| Runs | 1 |
| Partial runs | 1 |
| Attempts | 128 |
| Advertised endpoints | 12,845 |
| **Completed comparisons** | **94** |
| Inconclusive checks | 34 |

### Findings

| Metric | Total |
|---|---:|
| Initial mismatches | 40 |
| Reproduced mismatches | 54 |
| Known-list matches | 86 |
| **New findings** | **0** |

Counts are summed across runs.

## How to read these results

### Coverage

- **Runs** counts the collection cycles included in the UTC day.
- **Partial runs** counts cycles that produced results with a planned input or part of the coverage missing.
- **Attempts** counts outbound connection attempts, including failed connections and repeat checks.
- **Advertised endpoints** counts IP and port pairs learned from peer lists. Each pair is counted once per run and can appear in other runs.
- **Completed comparisons** counts checks with usable peer IDs from both replies on one connection.
- **Inconclusive checks** counts attempts that failed to connect or lacked a usable reply for one or both IDs.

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
| 2026-12-03 | 24 | 24 | 3,072 | 245,507 | 2,176 | 896 |
| 2026-12-02 | 24 | 24 | 3,072 | 204,601 | 2,407 | 665 |
| 2026-12-01 | 8 | 8 | 864 | 53,205 | 700 | 164 |

### Findings

| UTC date | Initial mismatches | Reproduced mismatches | Known-list matches | New findings |
|---|---:|---:|---:|---:|
| 2026-12-03 | 402 | 366 | 642 | 0 |
| 2026-12-02 | 123 | 149 | 230 | 2 |
| 2026-12-01 | 57 | 18 | 57 | 0 |

</details>
