# Passive observations

[Overview](README.md) · [Confirmed peer ID mismatches](FINDINGS.md) · [Daily comparison results](RUNS.md)

## First measurement · December 30, 2026 UTC

One source address appeared in both the honeypot traffic and an inbound Monero connection. That address was already represented in the [confirmed findings](FINDINGS.md). The overlap added **zero new confirmed endpoints**.

| Measurement | Result |
|---|---:|
| TCP connections to honeypot port 18080 over 24 hours | 50,798 |
| Distinct source IP addresses | 2,348 |
| Honeypot public addresses reporting | 26 |
| Monero nodes monitored | 6 |
| Distinct IP addresses with an observed inbound match | 1 |
| Honeypot addresses reached by the matching source | 25 |
| Connections from that source | 16,250 |
| Connections from that source with a Levin signature and at least 33 captured bytes | 15,909 |

The observation periods differed. The honeypots covered a full day. The node monitor had 13 snapshots spanning about 55 minutes, plus a check of current connections. Five nodes contributed to the first snapshot and six to the rest. Short connections could fall between samples. The single observed match is a lower bound for this comparison. These counts cannot estimate a daily prevalence of surveillance.

## How the comparison works

Every five minutes the monitor compares records from the preceding 24 hours. An address qualifies for private review when both conditions hold, in either order.

1. The same source IP completed TCP connections to port 18080 on at least two distinct honeypot public IPs. Multiple services behind one public address count once. The listeners send no Monero responses. Validation traffic and project-owned sources are excluded.
2. A monitored Monero daemon reported that exact source address on an inbound connection. Outbound connections, advertised peers, shared subnets and matching peer IDs alone do not satisfy this condition.

Any completed TCP connection to a honeypot can count, including one with no payload. A Levin signature adds protocol context. It does not establish that a peer completed a Monero handshake. The comparison uses keyed address tags. Public summaries omit raw logs, node identifiers and previously unpublished source addresses.

## Interpreting an overlap

A public IP can represent multiple users behind a shared gateway, a proxy or a Tor exit. A scanner can also reach both a honeypot and a public Monero node. The observations alone cannot identify an operator or establish transaction surveillance.

The [confirmed endpoint table](FINDINGS.md) requires an independently reproduced peer ID mismatch on the same connection. Passive overlap never promotes an address into that table. The daily [comparison totals](RUNS.md) cover a different measurement and exclude passive traffic.
