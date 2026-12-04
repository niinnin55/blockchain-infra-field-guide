# 04. Validators & Staking

In Proof-of-Stake (PoS) networks, **validators** replace Proof-of-Work miners. Instead of expending electricity to find hashes, validators lock up native tokens as economic collateral and earn rewards for honestly proposing and attesting to blocks.

---

## 1. What a Validator Actually Does

Using Ethereum PoS as the primary reference model, a validator participates in two core duties:

1. **Attesting (Every Epoch):** Voting on the head of the chain and checkpoint finality. Most steady staking rewards come from consistent, accurate attestations.
2. **Proposing Blocks (Occasionally):** When randomly selected for a slot, bundling transactions (or accepting a block from a builder) and broadcasting the new block to the network.

```mermaid
flowchart TD
    VC["Validator Client\n(Holds Signing Keys)"] --> CL["Consensus Client\n(Beacon Node)"]
    CL <--> EL["Execution Client\n(Transactions & State)"]
    CL <--> Net["PoS Peer Network"]
```

---

## 2. Keys and Security Boundaries

A critical design principle in PoS staking is **key separation**:

- **Validator (Signing) Key:** Kept online in the validator client to sign attestations and block proposals automatically.
- **Withdrawal Credentials / Address:** Controls where staked funds and rewards can be sent. This should belong to a cold hardware wallet or multisig and **never** live on the validator server.

Because these keys are separated, an attacker who compromises a validator server cannot steal the withdrawn stake directly — though they *could* trigger a slashing event if they run the signing key in two places at once.

---

## 3. Penalties vs. Slashing

Beginners often confuse normal downtime penalties with slashing. They are very different:

| Event | Cause | Typical Impact |
| :--- | :--- | :--- |
| **Offline / Inactivity Penalty** | Server goes down, loses internet, or falls out of sync | Small gradual penalty roughly equal to the rewards missed during normal conditions |
| **Inactivity Leak** | A large portion of the network goes offline and the chain stops finalizing | Accelerating penalties on offline validators so the remaining online set can regain finality |
| **Slashing** | Provably malicious or misconfigured behavior (double-signing conflicting blocks or attestations) | Immediate stake burn + forced exit from the validator set; much harsher if many validators are slashed simultaneously (correlation penalty) |

> **Golden Rule of Staking Operations:** **Never run the same validator signing key on two machines at the same time.** Almost all accidental slashings happen when operators try to set up a "backup server" without disabling the primary one and waiting safely across epochs.

---

## 4. Client Diversity: Why It Protects Your Stake

If a majority client (>66% of the network) suffers a consensus bug and finalizes an invalid chain, validators running that majority client can face severe correlated penalties or loss of funds.

Running a **minority execution client and minority consensus client** simultaneously:
- Protects the network as a whole from catastrophic single-client failure.
- Reduces the operator's personal exposure to correlated slashing or mass-bug penalties.

---

## 5. Staking Models at a Glance

| Model | Control & Sovereignty | Technical Effort | Key Trade-Off |
| :--- | :--- | :--- | :--- |
| **Solo Staking** | Maximum (your hardware, your keys) | High | Requires full stake threshold and ongoing maintenance |
| **Staking-as-a-Service (SaaS)** | Medium (you keep withdrawal keys, operator runs nodes) | Low | Service fee + reliance on operator uptime |
| **Liquid Staking Protocols** | Shared / protocol-governed | Minimal | Smart contract risk + potential governance centralization |
| **Distributed Validator Technology (DVT)** | High (key split across multiple independent nodes via threshold signatures) | Medium | Added coordination layer, greatly improves fault tolerance |

---

*Previous: [03. L2 Rollups & Data Availability](03-l2-rollups-and-da.md) | Next: [05. Node Troubleshooting Checklist](05-node-troubleshooting-checklist.md)*
