# 01. Nodes & Clients

Every public blockchain is maintained by a distributed network of **nodes** — computers running client software that verifies blocks, tracks state, and relays transactions without trusting a central server.

Understanding the difference between node types, client layers, and sync strategies is the foundation of all blockchain infrastructure.

---

## 1. Execution vs. Consensus Clients

In modern modular Proof-of-Stake architectures (most notably Ethereum post-Merge), a single node is actually **two pieces of software working together** over a local authenticated channel (the Engine API):

```mermaid
flowchart LR
    User["dApp / Wallet"] -->|"JSON-RPC (8545)"| EL["Execution Client\n(Geth, Nethermind, Besu, Reth)"]
    EL <-->|"Engine API + JWT (8551)"| CL["Consensus Client\n(Lighthouse, Prysm, Teku, Nimbus, Lodestar)"]
    EL <-->|"Execution P2P"| P2P1["Peer Nodes (Transactions & State)"]
    CL <-->|"Consensus P2P"| P2P2["Peer Nodes (Blocks & Attestations)"]
```

- **Execution Client (EL):** Runs the virtual machine (e.g., EVM), executes smart contracts, maintains account balances and contract storage (state), manages the local transaction pool (mempool), and serves JSON-RPC requests.
- **Consensus Client (CL):** Runs Proof-of-Stake consensus, follows the fork-choice rule to decide which chain is canonical, tracks finalized checkpoints, and communicates with validators.

### Why Split Them?
Separating execution from consensus improves **client diversity** and modularity: operators can mix and match execution and consensus implementations, reducing the risk that a single software bug halts or corrupts the entire network.

---

## 2. Node Types Compared

Not every participant needs to store the entire history of every account balance since genesis. Nodes fall into three main categories:

| Node Type | What It Stores | Typical Use Case | Disk & Resource Footprint |
| :--- | :--- | :--- | :--- |
| **Full Node** | Block headers, recent state (pruned older states), and verified block history | Personal self-verification, staking/validating, serving live RPC requests | Moderate to High (fast NVMe SSD required) |
| **Archive Node** | Full node data **plus** historical state snapshots at every past block | Analytics platforms, block explorers, DeFi simulations, auditing historical balances | Very High (multi-terabyte NVMe storage) |
| **Light Client** | Block headers and cryptographic proofs (e.g., sync committee signatures) | Browser wallets, mobile apps, trust-minimized verification on low-power devices | Minimal (megabytes, runs on laptops/phones) |

> **Key Distinction:** A **full node** still verifies every rule of the protocol and does not trust third parties — it simply prunes intermediate old states it no longer needs for validating new blocks. You only need an **archive node** when you must query what an account or contract state looked like at an arbitrary past block height.

---

## 3. How Nodes Catch Up: Sync Modes

When you start a fresh node, it has to synchronize with the rest of the network. Common approaches include:

1. **Full / Genesis Sync:** Downloads and re-executes every transaction from block 0. Maximally self-verifying, but slow and heavy on disk I/O.
2. **Snap / State Sync:** Downloads recent state directly from peers and verifies it cryptographically against a trusted state root, then processes new blocks normally. This is the default for most modern full nodes because it finishes in hours rather than days or weeks.
3. **Checkpoint Sync (Consensus Layer):** Starts the consensus client from a recent finalized checkpoint URL (verified from multiple trusted community sources), syncing the consensus layer in minutes instead of days.

---

## 4. Hardware Bottlenecks That Actually Matter

Beginners often overestimate CPU speed and underestimate **storage I/O**:

- **NVMe SSD (Critical):** Random read/write IOPS during block execution and state database compaction is the #1 reason nodes fall behind. Consumer SATA SSDs or cheap cloud network volumes frequently fail to keep up under high gas load.
- **RAM:** Sufficient memory lets the execution client cache hot state in RAM, dramatically reducing disk wear and latency.
- **Bandwidth & Unmetered Traffic:** Nodes constantly gossip transactions and blocks with dozens of peers. Monthly traffic can easily reach several terabytes on active networks.
- **Reliable Clock (NTP):** Consensus clients reject blocks or attestations if the host clock drifts by more than a few seconds.

---

## Key Takeaways

- On Ethereum and similar PoS chains, running a node means pairing an **Execution Client** and a **Consensus Client**.
- Choose a **Full Node** for self-verification and staking; choose an **Archive Node** only if you specifically query historical state.
- Prioritize **high-IOPS NVMe storage**, stable network bandwidth, and accurate time synchronization over raw CPU core count.

---

*Next guide: [02. RPC & Indexing](02-rpc-and-indexing.md)*
