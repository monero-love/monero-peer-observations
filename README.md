# Monero Peer Observations

Monero Love documents verified irregularities in the behavior of public Monero peers. The findings help node operators identify candidates for review against the community ban list. Who operates a peer and why requires separate evidence.

The confirmed endpoint and comparison reports update daily. Passive observations are published separately as dated measurements. Dates use UTC.

[Daily results](RUNS.md) · [Confirmed findings](FINDINGS.md) · [Passive observations](PASSIVE.md)

## Passive monitoring

The first [passive comparison](PASSIVE.md) found one source address that reached 25 honeypot addresses and also connected inbound to a Monero node. The address already appeared in the confirmed findings. The node monitor had about an hour of history for that first comparison. See the [method and coverage limits](PASSIVE.md) before interpreting the counts.

## Peer ID comparison workflow

![Discover public peers, compare peer IDs on one connection, repeat mismatches from an independent network, and check the ban list before publishing.](collection-workflow.png)

## How we collect the data

The collection uses **25 sensors**. A coordinator assigns each sensor endpoints from a shared queue. Each sensor opens outbound connections to its assigned peers and returns the advertised addresses, peer IDs, and check outcomes to the coordinator.

1. **Discover peers.** The monitor starts with official Monero mainnet seeds and learns additional IP address and port pairs from peer lists advertised during Levin handshakes. It deduplicates those addresses and filters out private, reserved, and project-owned addresses. The current collection covers publicly reachable IPv4 peers.
2. **Compare peer IDs.** The monitor sends `HANDSHAKE` and `PING` over the same TCP connection and compares the two peer IDs returned by the endpoint. A failed connection or an unusable response makes the check inconclusive.
3. **Verify discrepancies independently.** A second observation from a different network repeats both checks. Each observation must show a mismatch within its own connection for the endpoint to qualify as a reproducible peer ID mismatch.
4. **Check the ban list and finding history.** A confirmed endpoint is compared with a dated snapshot of the community ban list, including its address ranges, and with previous findings. The report records a new finding only when both checks show it is new. It includes the snapshot date and SHA-256 hash for reference. [Monero Research Lab community ban list](https://github.com/Boog900/monero-ban-list)

Daily results distinguish advertised endpoints from completed comparisons. Advertised addresses can reappear across runs, and the comparisons describe only the peers that returned both IDs.

## Credit

This project was inspired by Yiannis Psarras and Dennis Trautwein's February 26, 2026 study for ProbeLab. [Peering into Privacy: A Deep Dive into the Monero Network Topology](https://probelab.io/blog/peering-into-privacy-a-deep-dive-into-the-monero-network-topology/)
