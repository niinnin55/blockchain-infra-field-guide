# Blockchain Infrastructure Field Guide

A practical, plain-English reference for understanding how blockchain infrastructure works under the hood — covering nodes, RPC endpoints, Layer 2 rollups, Data Availability, validators, and day-to-day operational troubleshooting.

> **Project status:** Early-stage open educational repository. Written for clarity and accuracy, and continuously expanded topic by topic.

---

## Why This Project Exists

Official blockchain protocol specifications are written for core engineers, while introductory blog posts often skip critical operational details. Anyone trying to bridge that gap — whether learning Web3 engineering, preparing to run a node, or evaluating L2 networks — usually ends up piecing together scattered forum threads, Discord answers, and outdated tutorials.

This guide aims to fill that middle ground:

- **Plain English first**, with precise technical terminology introduced in context.
- **Visual architecture diagrams** (Mermaid) showing how requests, blocks, and proofs actually flow.
- **Honest trade-off tables** comparing approaches (e.g., Full vs. Archive nodes, Optimistic vs. ZK rollups, self-hosted vs. managed RPC).
- **Actionable checklists** for diagnosing common node and RPC issues.

## Who This Guide Is For

- **Beginners to Web3 infrastructure** who already understand basic blockchain concepts (wallets, transactions, gas) and want to know what happens behind the scenes.
- **App builders and analysts** trying to choose between RPC providers, indexers, and L2 networks.
- **Aspiring node operators** looking for a structured mental model before spinning up hardware or cloud instances.

---

## Infrastructure Stack Overview

```mermaid
flowchart TD
    User["User Wallet / dApp"] --> RPC["RPC Endpoint (JSON-RPC / WebSocket)"]
    User --> Indexer["Indexer / Subgraph (Historical Queries)"]
    RPC --> Exec["Execution Client (State, EVM, Mempool)"]
    Exec <--> Cons["Consensus Client (Fork Choice, Finality, P2P)"]
    Cons <--> Net["Peer-to-Peer Network & Validators"]
    L2["Layer 2 Rollup (Sequencer + Prover)"] --> DA["Data Availability Layer (L1 Blobs / Alt-DA)"]
    L2 --> Exec
```

---

## Repository Contents

| Guide | What You Will Learn |
| :--- | :--- |
| [01. Nodes & Clients](docs/01-nodes-and-clients.md) | Execution vs. consensus clients, Full / Archive / Light nodes, sync strategies, and hardware trade-offs. |
| [02. RPC & Indexing](docs/02-rpc-and-indexing.md) | How JSON-RPC works, public vs. managed vs. self-hosted endpoints, rate limits, failover, and why indexers exist. |
| [03. L2 Rollups & Data Availability](docs/03-l2-rollups-and-da.md) | Optimistic vs. ZK rollups, sequencers, fraud vs. validity proofs, EIP-4844 blobs, and settlement finality. |
| [04. Validators & Staking](docs/04-validators-and-staking.md) | Proof-of-Stake duties, validator vs. withdrawal keys, slashing vs. inactivity leaks, client diversity, and MEV basics. |
| [05. Node Troubleshooting Checklist](docs/05-node-troubleshooting-checklist.md) | Structured diagnostic workflow for peer issues, disk I/O bottlenecks, clock drift, OOM crashes, and RPC timeouts. |
| [06. Node Monitoring & Alerting](docs/06-monitoring-and-alerting.md) | Prometheus & Grafana architecture, the six core node metrics, practical alert thresholds, and metrics security hygiene. |
| [Glossary](docs/glossary.md) | Concise, plain-English definitions of core blockchain infrastructure terms. |

---

## Planned Roadmap

- [x] Core architecture guides (Nodes, RPC, L2 Rollups, Validators)
- [x] Practical node troubleshooting checklist and glossary
- [x] Deep dive into monitoring stacks (Prometheus, Grafana, alerting basics for nodes)
- [ ] Comparison of cross-chain messaging and bridge trust models
- [ ] Walkthrough of RPC load-balancing and fallback configurations
- [ ] Security hardening checklist for self-hosted validator and RPC servers

Have a topic request or spotted an inaccuracy? Open an issue using the templates in [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/).

---

## Contributing

Corrections, clarifications, diagrams, and new topic proposals are welcome — no coding background is required to improve documentation. See [CONTRIBUTING.md](CONTRIBUTING.md) for simple guidelines on opening an issue or pull request.

## License

This project is licensed under the [MIT License](LICENSE).
