# 05. Node Troubleshooting Checklist

When a blockchain node stops syncing, misses attestations, or times out on RPC requests, the root cause usually falls into one of six predictable categories. Use this checklist top-to-bottom before wiping a database or resyncing from scratch.

---

## Quick Triage Flow

```mermaid
flowchart TD
    Start["Node Issue Detected"] --> Disk{"1. Free Disk Space\n& Healthy I/O?"}
    Disk -->|No| FixDisk["Free space / prune state /\ncheck NVMe health"]
    Disk -->|Yes| Clock{"2. System Clock\nSynced (NTP)?"}
    Clock -->|No| FixClock["Restart chrony / systemd-timesyncd"]
    Clock -->|Yes| Peers{"3. Healthy Peer Count\n(EL & CL)?"}
    Peers -->|No| FixPeers["Check firewall ports (TCP/UDP)\n& NAT port forwarding"]
    Peers -->|Yes| Engine{"4. EL <-> CL Engine API\nConnected?"}
    Engine -->|No| FixEngine["Verify shared JWT secret &\nEngine API port (8551)"]
    Engine -->|Yes| Logs["5. Inspect Client Logs,\nRAM / OOM & Version"]
```

---

## 1. Storage & Disk I/O (Most Common Failure Mode)

- [ ] **Check free disk space:** Once an SSD passes ~90% usage, write performance drops sharply and databases can crash or corrupt.
- [ ] **Verify disk type & IOPS:** Confirm the data directory lives on a local NVMe SSD, not a slow HDD or throttled cloud volume.
- [ ] **Check for unpruned state growth:** Older execution client databases grow over time; verify whether online pruning or path-based state storage is enabled.
- [ ] **Watch for I/O wait (`iowait`):** High CPU wait time with low actual CPU usage almost always signals a storage bottleneck.

## 2. Time Synchronization (Clock Drift)

- [ ] **Check NTP sync status:** Consensus protocols rely on tight slot timings (for example, 12-second slots on Ethereum). Even a 2–3 second clock drift can cause rejected blocks and missed attestations.
- [ ] **Ensure only one time daemon runs:** Running conflicting NTP services can cause erratic jumps.

## 3. Networking & Peer Discovery

- [ ] **Verify P2P ports are open (both TCP and UDP):** Default ports vary by client (e.g., `30303` for Ethereum execution clients, `9000` for many consensus clients).
- [ ] **Check router NAT / port forwarding** on home setups, or cloud security group rules on VPS setups.
- [ ] **Confirm outbound DNS and bandwidth limits:** Reaching a monthly VPS bandwidth cap can silently throttle P2P traffic to a crawl.
- [ ] **Avoid exposing RPC/Engine ports publicly:** Keep JSON-RPC (`8545`) and Engine API (`8551`) bound to `127.0.0.1` or protected behind a VPN / reverse proxy.

## 4. Execution <-> Consensus Connection (Engine API)

- [ ] **Match the JWT secret file:** Both the execution client and consensus client must point to the exact same 32-byte hex JWT secret.
- [ ] **Verify Engine API endpoint & port:** Ensure both clients agree on host and port (typically `http://127.0.0.1:8551`).
- [ ] **Check sync state of both layers:** An execution client will appear "stuck" if its paired consensus client is not yet synced, and vice versa.

## 5. Memory (RAM) & Out-of-Memory (OOM) Kills

- [ ] **Check system logs for `OOM killer` events:** If a client process restarts abruptly without an error in its own logs, Linux may have killed it for exceeding available RAM.
- [ ] **Tune client cache flags:** Lowering the execution client's memory cache limit slightly can stabilize a node running on 16–32 GB RAM.

## 6. Client Versions & Network Upgrades

- [ ] **Check for recent hard forks / upgrades:** Running an outdated client version after a network upgrade puts the node on an invalid fork or stalls sync completely.
- [ ] **Subscribe to official client release feeds** (GitHub Releases / protocol announcements) before scheduled mainnet or testnet forks.

---

## Safe Recovery Habits

- **Always shut down clients gracefully** (`SIGTERM`, waiting for the database to flush) rather than force-killing (`kill -9`) or pulling power — abrupt shutdowns are the top cause of state database corruption.
- **Keep a separate scratch note of exact client versions and flags** so you can reproduce or roll back configuration changes cleanly.

---

*Previous: [04. Validators & Staking](04-validators-and-staking.md) | Next: [06. Node Monitoring & Alerting](06-monitoring-and-alerting.md)*
