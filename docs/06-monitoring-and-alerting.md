# 06. Node Monitoring & Alerting

Running a blockchain node without monitoring is like flying blind: you often only discover a disk failure, missed attestations, or stalled sync hours after the damage is done.

Most Ethereum and Web3 node stacks rely on a lightweight, open-source observability pattern built around **Prometheus** (metrics collection) and **Grafana** (dashboards and alerts).

---

## 1. How a Standard Node Monitoring Stack Works

Execution clients, consensus clients, and Linux system exporters expose numerical metrics over local HTTP endpoints (typically `/metrics`). Prometheus scrapes those endpoints on a fixed interval (e.g., every 15 seconds) and stores time-series data that Grafana visualizes and monitors for alerts.

```mermaid
flowchart LR
    EL["Execution Client\n(:6060 /metrics)"] --> Prom["Prometheus\n(Scrapes & Stores Metrics)"]
    CL["Consensus Client\n(:5054 /metrics)"] --> Prom
    NE["Node Exporter\n(CPU, RAM, Disk, NTP)"] --> Prom
    Prom --> Graf["Grafana\n(Dashboards & Alert Rules)"]
    Graf --> Alert["Alert Channels\n(Telegram / Discord / Email / Pager)"]
```

- **Node Exporter:** Collects operating system health (free disk space, NVMe I/O latency, RAM, CPU temperature, network traffic, clock offset).
- **Client Metrics Endpoints:** Built directly into major clients (Geth, Reth, Nethermind, Besu, Lighthouse, Prysm, Teku, Nimbus) behind a flag such as `--metrics`.
- **Prometheus:** Periodically pulls metrics and evaluates alert conditions.
- **Grafana:** Turns raw time-series into visual dashboards and sends notifications when thresholds are crossed.

---

## 2. The Six Metrics That Actually Matter

Beginners often drown in hundreds of charts. If you track just six signals well, you will catch the vast majority of real incidents early:

| Metric Category | What to Watch | Why It Matters |
| :--- | :--- | :--- |
| **1. Sync Status & Head Lag** | Local head block vs. network head / slot time | Immediate signal if your node stalls or falls onto a wrong fork |
| **2. Disk Usage & I/O Wait** | Free SSD percentage + disk write latency (`iowait`) | Running out of NVMe space or saturating IOPS is the #1 node failure mode |
| **3. Peer Count (EL & CL)** | Active connected peers on both execution and consensus layers | Sudden drop to 0–3 peers reveals firewall, NAT, or network issues |
| **4. RAM & Process Restarts** | Available memory + client process uptime | Spots memory leaks and silent Linux OOM-killer restarts |
| **5. Clock Drift (NTP Offset)** | Host time offset in milliseconds | Consensus clients reject blocks/attestations if clock drifts by seconds |
| **6. Attestation Effectiveness** *(validators)* | Missed attestations / inclusion distance | Directly impacts staking rewards and flags silent validator misconfigurations |

---

## 3. Practical Alert Thresholds (Starting Baseline)

Good alerts are **actionable and low-noise**. Avoid alerting on brief 10-second CPU spikes; alert on sustained conditions that require human attention:

- **Critical (wake-up / immediate check):**
  - Execution or consensus client process down for `> 2 minutes`
  - Free disk space `< 10%` (or `< 150 GB` remaining on mainnet)
  - Node out of sync / head block unchanged for `> 5 minutes`
  - Validator missed `>= 2` consecutive attestations
- **Warning (check same day):**
  - Free disk space `< 20%`
  - Peer count drops below `10` for `> 15 minutes`
  - Clock drift exceeds `500 ms`
  - RAM usage stays above `90%` for `> 15 minutes`

---

## 4. Security Hygiene for Metrics & Dashboards

Monitoring tools are frequent targets when accidentally exposed to the public internet:

- **Bind metrics to `127.0.0.1` (localhost):** Never expose Prometheus (`9090`), Node Exporter (`9100`), or client `/metrics` ports directly on `0.0.0.0` to the public internet.
- **Access Grafana privately:** Place Grafana behind a VPN (such as WireGuard or Tailscale) or an SSH tunnel rather than opening port `3000` publicly.
- **Use a separate external heartbeat check:** If your server loses power or internet completely, a local Grafana instance cannot send alerts. Pair local monitoring with an external dead-man's-switch or beacon-chain explorer notification (for validators).

---

## Key Takeaways

- Pair **Node Exporter** (host hardware) with **client metrics** (blockchain state) in **Prometheus + Grafana**.
- Focus alerts on sustained, high-signal failures: **disk space, sync lag, peer drops, OOM restarts, clock drift, and missed attestations**.
- Keep all monitoring endpoints private (localhost + VPN/SSH tunnel) and add an external uptime alert so you know if the entire server goes offline.

---

*Previous: [05. Node Troubleshooting Checklist](05-node-troubleshooting-checklist.md) | Next: [Glossary](glossary.md)*
