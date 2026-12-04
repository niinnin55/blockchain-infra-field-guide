# 02. RPC & Indexing

Wallets, web apps, bots, and analytics dashboards rarely run a full node inside the browser. Instead, they talk to blockchains through **RPC endpoints** and **indexers**.

Knowing when to use an RPC call versus an indexer is one of the highest-leverage lessons in Web3 infrastructure.

---

## 1. What Is an RPC Endpoint?

**RPC** stands for *Remote Procedure Call*. In EVM networks, nodes expose a **JSON-RPC** interface over HTTP or WebSockets so external software can read chain state and submit signed transactions.

```mermaid
sequenceDiagram
    participant App as Wallet / dApp
    participant RPC as RPC Endpoint (Load Balancer + Node)
    participant Net as Blockchain P2P Network

    App->>RPC: eth_getBalance(address, "latest")
    RPC-->>App: Balance in wei (hex)
    App->>RPC: eth_sendRawTransaction(signedTx)
    RPC->>Net: Broadcast signed transaction to peers
    RPC-->>App: Transaction hash
```

Common RPC methods you will see everywhere:

| Method | Purpose | Read or Write? |
| :--- | :--- | :--- |
| `eth_blockNumber` | Returns the latest synced block height | Read |
| `eth_getBalance` | Returns native token balance of an address | Read |
| `eth_call` | Simulates a smart contract read without spending gas | Read |
| `eth_getLogs` | Fetches emitted smart contract events over a block range | Read (heavy over large ranges) |
| `eth_sendRawTransaction` | Broadcasts a locally signed transaction to the mempool | Write |

---

## 2. Public vs. Managed vs. Self-Hosted RPC

| Option | Pros | Cons / Risks | Best For |
| :--- | :--- | :--- | :--- |
| **Public RPC** | Free, zero setup | Strict rate limits, occasional downtime, no SLA, privacy trade-offs | Quick testing, learning, casual wallet usage |
| **Managed RPC Provider** (e.g., Alchemy, Infura, QuickNode, dRPC) | High uptime, global edge routing, archive access, WebSockets, dashboards | Monthly cost at scale, vendor dependency, request-level metadata visibility | Production dApps, teams without dedicated DevOps |
| **Self-Hosted Node** | Full privacy, no per-request billing, direct mempool visibility, maximum sovereignty | Hardware/VPS costs, maintenance, upgrades, failover responsibility | Validators, privacy-focused users, latency-sensitive bots, infrastructure teams |

### Practical Production Pattern: Multi-Provider Failover
Production applications should never depend on a single RPC URL. A resilient setup uses a **primary endpoint** plus at least one **secondary fallback endpoint** (or an RPC proxy/router) that automatically fails over if the primary returns HTTP `429` (rate limit), `5xx` errors, or stale block heights.

---

## 3. Why RPC Alone Is Not Enough: Enter Indexers

Blockchain nodes are optimized for **verifying blocks and looking up current state by key** (such as an address or transaction hash). They are **not** relational databases.

Consider a simple question:
> *"Show me all ERC-20 transfers for this wallet across the last 500,000 blocks, sorted by token and timestamp."*

If you try to answer this using raw RPC (`eth_getLogs`), the node has to scan huge ranges of blocks, which often triggers timeouts or provider limits.

An **indexer** solves this by continuously reading new blocks and event logs once, decoding them, and storing the structured results in a fast queryable database (such as PostgreSQL or a GraphQL API):

```mermaid
flowchart LR
    Node["Archive / Full Node"] -->|"Stream Blocks & Logs"| Idx["Indexer Pipeline\n(Decode + Handle Reorgs)"]
    Idx --> DB["Indexed Database\n(SQL / GraphQL)"]
    DB --> App["Fast App / Analytics Queries"]
```

### What Good Indexers Must Handle
- **Chain Reorganizations (Reorgs):** Recent blocks can occasionally be replaced by a heavier fork. A reliable indexer detects reorgs and rolls back orphaned data before applying the canonical block.
- **ABI Decoding:** Turning raw hexadecimal event topics and data into human-readable fields.
- **Backfilling:** Processing historical blocks efficiently without overwhelming upstream RPC nodes.

---

## Key Takeaways

- **RPC** is for live state reads, simulations, and broadcasting signed transactions.
- **Indexers** are for historical queries, aggregations, feeds, and portfolio views.
- Always plan for **rate limits, stale nodes, and multi-endpoint failover** when relying on external RPC infrastructure.

---

*Previous: [01. Nodes & Clients](01-nodes-and-clients.md) | Next: [03. L2 Rollups & Data Availability](03-l2-rollups-and-da.md)*
