# Daily results

**As of 2026-12-01 UTC**

[Confirmed findings](FINDINGS.md)

## Latest results · 2026-12-01 UTC

### Coverage

| Metric | Total |
|---|---:|
| Runs | 3 |
| Partial runs | 3 |
| Attempts | 224 |
| Advertised endpoints | 15,590 |
| **Completed comparisons** | **179** |
| Inconclusive checks | 45 |

### Findings

| Metric | Total |
|---|---:|
| Initial mismatches | 0 |
| Reproduced mismatches | 0 |
| Known-list matches | 0 |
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
