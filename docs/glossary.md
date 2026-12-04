# Blockchain Infrastructure Glossary

A concise, plain-English reference for recurring infrastructure terms used throughout this repository.

---

### A–C

- **ABI (Application Binary Interface):** A JSON specification describing a smart contract's functions and events so RPC clients and indexers can encode calls and decode raw blockchain data.
- **Archive Node:** A full node that retains historical state snapshots for every past block, enabling queries about past balances or contract storage at any block height.
- **Attestation:** A signed vote cast by a Proof-of-Stake validator confirming the head of the chain and checkpoint finality.
- **Blob (EIP-4844):** A temporary, lower-cost data payload attached to Ethereum blocks, primarily used by Layer 2 rollups to post transaction data for Data Availability.
- **Checkpoint Sync:** A fast consensus-layer synchronization method that starts from a recent finalized checkpoint rather than replaying from genesis.
- **Client Diversity:** Running multiple independent software implementations of a blockchain protocol across the network so a single software bug cannot halt or finalize an invalid chain.
- **Consensus Client (CL):** Software responsible for Proof-of-Stake consensus, fork-choice rules, peer-to-peer block gossip, and finality tracking.

### D–I

- **Data Availability (DA):** The guarantee that the raw transaction data behind a newly proposed block or rollup state root has actually been published and can be retrieved by anyone to verify state.
- **Engine API:** The authenticated local HTTP/JSON-RPC interface (secured via a shared JWT secret) that connects an execution client and a consensus client on an Ethereum node.
- **Epoch:** A fixed grouping of slots in Proof-of-Stake consensus (for example, 32 slots on Ethereum, ~6.4 minutes) used to organize validator duties and finality checkpoints.
- **Execution Client (EL):** Software responsible for executing transactions and smart contracts, maintaining state, managing the mempool, and serving JSON-RPC requests.
- **Finality:** The point after which a confirmed block cannot be reverted without violating the protocol's economic security assumptions (e.g., burning a massive portion of staked collateral).
- **Fraud Proof (Fault Proof):** A mechanism used by Optimistic Rollups allowing challengers to prove that a posted L2 state transition was invalid during a dispute window.
- **Full Node:** A node that independently verifies every block and protocol rule while pruning older intermediate state to keep storage manageable.
- **Indexer:** A service that reads raw blocks and event logs from nodes, decodes them, and stores structured records in a queryable database (SQL/GraphQL).

### J–P

- **JSON-RPC:** The standard request/response protocol used by wallets, dApps, and scripts to read chain data from nodes and submit signed transactions.
- **Layer 2 (L2):** A scaling network that executes transactions off a Layer 1 blockchain while anchoring data and settlement security back to Layer 1.
- **Light Client:** A minimal node that verifies block headers and cryptographic proofs without storing full state or downloading every transaction.
- **Mempool (Transaction Pool):** The waiting area inside nodes where valid, broadcast transactions sit before being included in a block.
- **MEV (Maximal Extractable Value):** Additional profit that block proposers or builders can capture by reordering, inserting, or censoring transactions within a block.
- **NTP (Network Time Protocol):** A system service that keeps a server's clock synchronized with global reference clocks — essential for consensus participation.
- **Peer-to-Peer (P2P) Network:** The decentralized mesh of nodes that gossip transactions, blocks, and attestations directly without a central coordinator.
- **Pruning:** Removing outdated intermediate state data from a full node's database to reclaim disk space while keeping current state intact.

### R–Z

- **Reorg (Chain Reorganization):** An event where a node switches from one short chain fork to a heavier canonical fork, temporarily displacing recent unfinalized blocks.
- **RPC (Remote Procedure Call):** The API interface through which external applications communicate with a blockchain node.
- **Sequencer:** The component in a Layer 2 rollup that receives user transactions, orders them into L2 blocks, and submits compressed batches to Layer 1.
- **Slashing:** A severe Proof-of-Stake penalty that burns part of a validator's stake and forcibly exits it from the network for provably violating consensus rules (such as double-signing).
- **Snap Sync:** A fast execution-layer sync mode that downloads and cryptographically verifies recent state from peers instead of re-executing all history from genesis.
- **State Root:** A single cryptographic hash (Merkle/Verkle root) summarizing the entire state of all accounts and smart contracts at a given block.
- **Validator:** A Proof-of-Stake participant with locked collateral responsible for attesting to and proposing blocks.
- **Validity Proof (ZK Proof):** A cryptographic proof (such as a SNARK or STARK) mathematically demonstrating that an off-chain batch of rollup transactions followed the protocol's execution rules.
- **Validium:** A Layer 2 design that uses validity proofs for execution verification on L1 but posts transaction data off-chain or to an external Data Availability layer rather than L1.

---

*Return to [README](../README.md)*
