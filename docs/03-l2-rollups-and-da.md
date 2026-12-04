# 03. L2 Rollups & Data Availability

Layer 1 blockchains like Ethereum deliberately limit block size so that ordinary hardware can still verify the chain. **Layer 2 (L2) rollups** scale throughput by moving transaction execution off L1 while still inheriting L1 security for settlement and data availability.

---

## 1. How a Rollup Transaction Flows

At a high level, most rollups follow a four-stage lifecycle:

```mermaid
flowchart LR
    U["User Submits Tx"] --> Seq["1. L2 Sequencer\n(Orders & Executes Tx,\nFast Soft Confirmation)"]
    Seq --> Batch["2. Batcher / Proposer\n(Compresses Tx Data)"]
    Batch --> DA["3. Data Availability\n(Posts Data as L1 Blobs\nor Alt-DA)"]
    Batch --> Proof["4. Proof / Challenge\n(Validity Proof or\nFraud-Proof Window)"]
    DA --> Final["L1 Settlement & Finality"]
    Proof --> Final
```

1. **Soft Confirmation (Seconds):** The L2 sequencer receives your transaction, executes it, and includes it in an L2 block. This feels instant, but initially relies on trusting the sequencer not to equivocate before posting to L1.
2. **Data Posting:** The rollup posts compressed transaction batches (or state diffs) to a **Data Availability (DA)** layer so anyone can independently reconstruct the L2 state.
3. **Verification / Settlement:** L1 smart contracts verify that the new L2 state root is valid — either optimistically or via cryptographic proof.
4. **Hard Finality:** Once the batch is posted, finalized on L1, and passes its proof or challenge rules, the transaction achieves L1-grade finality.

---

## 2. Optimistic vs. ZK Rollups

| Dimension | Optimistic Rollups (e.g., Arbitrum, Optimism, Base) | ZK / Validity Rollups (e.g., zkSync, Starknet, Scroll, Linea) |
| :--- | :--- | :--- |
| **Verification Model** | Assumes posted state roots are valid unless challenged with a **fraud proof** | Generates a cryptographic **validity proof** (SNARK/STARK) verifying execution upfront |
| **Native Withdrawal Time to L1** | Typically ~7 days (challenge window), unless using third-party liquidity bridges | Minutes to hours (as soon as the proof is generated and verified on L1) |
| **Proving Overhead** | Low during normal operation (proofs only run on disputes) | Higher compute cost to generate zero-knowledge proofs |
| **EVM Compatibility** | Near-identical to Ethereum (EVM equivalence) | Ranges from full EVM equivalence to custom ZK-friendly VMs |

> **Important Nuance:** Both designs are actively evolving. Modern ecosystems track rollup decentralization milestones (often referred to as **Stage 0, Stage 1, and Stage 2** in community frameworks like L2BEAT), focusing on permissionless proofs, escape hatches (forced L1 inclusion), and eliminating unilateral upgrade keys.

---

## 3. Data Availability (DA) and EIP-4844 Blobs

Why does Data Availability matter? Suppose a rollup posts a new state root to L1, *without* publishing the underlying transaction data. Even if a validity proof guarantees the math is right, users would be unable to reconstruct their balances or prove ownership to withdraw funds if the sequencer goes offline.

- **Before EIP-4844 (Dencun upgrade):** Rollups posted data to Ethereum using permanent `calldata`, competing directly with regular L1 users for gas.
- **With EIP-4844 (Proto-Danksharding):** Ethereum introduced **blobs** — temporary data attachments with their own independent fee market. Nodes prune blob data after a retention window (roughly ~18 days), keeping L1 disk growth bounded while dramatically lowering L2 transaction costs.
- **Alternative DA Layers (Validiums / Modular DA):** Some chains post data to specialized DA networks (such as Celestia, EigenDA, or Avail) instead of Ethereum L1. This reduces fees further, at the trade-off of introducing an additional security assumption beyond Ethereum consensus.

---

## 4. Key Risk Questions When Evaluating Any L2

When looking past marketing claims, infrastructure analysts ask five concrete questions:

1. **Sequencer Decentralization & Forced Inclusion:** If the sequencer censors my transaction or goes offline, can I force-include it directly via L1?
2. **Proof System Status:** Are fraud or validity proofs actually live and permissionless, or still restricted to a whitelisted set?
3. **Upgrade Governance:** Can a multisig upgrade the bridge contract instantly, or is there a multi-week timelock allowing users to exit first?
4. **Data Availability:** Is transaction data posted to L1 blobs (rollup) or off-chain / external DA (validium)?
5. **Client Diversity:** Does the L2 rely on a single software stack, or can independent implementations verify its state?

---

*Previous: [02. RPC & Indexing](02-rpc-and-indexing.md) | Next: [04. Validators & Staking](04-validators-and-staking.md)*
