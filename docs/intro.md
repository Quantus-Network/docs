---
sidebar_position: 1
slug: /
title: Quantus Docs
---

# Quantus Docs

Quantum computing poses an existential threat to the cryptographic foundations of every major blockchain. Shor's algorithm will render ECDSA signatures insecure, and the hundreds of billions of dollars locked in Bitcoin and Ethereum have no safe migration path. Any transition window exposes funds to theft at scale.

Quantus is a purpose-built, post-quantum secure store-of-value blockchain. Rather than retrofitting quantum resistance onto an existing chain, Quantus was designed from the ground up with NIST-standardized post-quantum cryptography (ML-DSA-87), ZK-based scalability, and user-safety features that don't exist anywhere else in crypto.

## Reading Guide

These docs follow a layered depth model: start broad, go deep where it matters to you.

| Layer | Section | Time | What You'll Learn |
|-------|---------|------|-------------------|
| 1 | **[Architecture Overview](./architecture)** | ~10 min | How the system works end-to-end |
| 2 | **[Deep Dives](./deep-dives/pqc)** | ~30 min each | Technical detail on each major subsystem |
| 3 | **[Guides](./guides/mining/)** | ~15 min each | Practical tutorials for mining and running a node |
| 4 | **[Reference](./reference/repositories)** | Variable | Repository map, tokenomics, audits, and roadmap |

### Deep Dives

- [Post-Quantum Cryptography](./deep-dives/pqc): ML-DSA-87 signatures, Poseidon2 hashing, and quantum threat modeling
- [QPoW Consensus & Mining](./deep-dives/qpow): Poseidon2 proof of work, difficulty retarget, and mining economics
- [Wormhole & ZK Scaling](./deep-dives/wormhole): Privacy-preserving addresses and ZK proof aggregation (~430 QTPS today)
- [User Safety](./deep-dives/safety): Safety mechanics to prevent wrench attacks, fat fingering transactions, and losing funds. Guardian accounts, time-locked transactions, human readable checkphrases, etc.
- [Cold Wallet Signing](./deep-dives/cold-signing): Air-gapped flow — freeze a payload online, sign offline, verify, then broadcast
- [NEAR Integration](./deep-dives/near-integration): Cross-chain bridge and interoperability layer
- [External Miner Protocol](./deep-dives/miner-protocol): QUIC protocol specification for custom miner implementations

### Guides

- [Mining and Running a Node](./guides/mining/): Set up a node, start mining, or run a non-mining full node

## Quick Links

- [Tools and Community](./reference/tools-and-community): Explorer, telemetry, wallet, socials, and all external links
- [GitHub Organization](https://github.com/Quantus-Network): All repositories
- [Whitepaper](https://www.quantus.com/whitepaper/)
- [Research Forum](https://research.quantus.com)
- [Messari Research Report](https://messari.io/report/quantus-network-quantum-defense)
- [Blog](https://www.quantus.com/blog/)
- [quantus.com](https://www.quantus.com/)
