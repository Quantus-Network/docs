---
sidebar_position: 1
title: Repository Map
---

# Repository Map

All Quantus source code lives in the [Quantus-Network](https://github.com/Quantus-Network) GitHub organization. The sections below cover the repositories that make up the chain and its client, mining, and infrastructure stack. Other public repositories are listed at the end.

Each entry links to GitHub and, where the repository is indexed, to [DeepWiki](https://deepwiki.com) (AI-generated documentation for deeper code exploration). The **Docs** column points to the pages on this site that explain the concepts the repository implements.

## Core Protocol

| Repository | Language | Description | Docs |
|------------|----------|-------------|------|
| [chain](https://github.com/Quantus-Network/chain) · [DeepWiki](https://deepwiki.com/Quantus-Network/chain) | Rust | Node, runtime, and pallets. QPoW consensus, wormhole, reversible transfers, multisig, vesting, treasury, governance, post-quantum networking, and the external miner API. | [Architecture](../architecture.md), [QPoW](../deep-dives/qpow.md), [Wormhole](../deep-dives/wormhole.md), [Safety](../deep-dives/safety.md), [Mining guide](../guides/mining.md) |
| [qp-zk-circuits](https://github.com/Quantus-Network/qp-zk-circuits) · [DeepWiki](https://deepwiki.com/Quantus-Network/qp-zk-circuits) | Rust | Zero-knowledge circuits on Plonky2: wormhole (leaf, private-batch, and public-batch provers, aggregator, verifier) and ownership circuits, plus shared gadgets. Published as the `qp-wormhole-*` and `qp-ownership-*` crates. | [Wormhole](../deep-dives/wormhole.md) |

The post-quantum networking stack and the ZK-compatible state machine, formerly separate repositories, are now vendored inside `chain`.

## Cryptography

| Repository | Language | Description | Docs |
|------------|----------|-------------|------|
| [qp-rusty-crystals](https://github.com/Quantus-Network/qp-rusty-crystals) · [DeepWiki](https://deepwiki.com/Quantus-Network/qp-rusty-crystals) | Rust | ML-DSA (FIPS 204) and SLH-DSA implementations with hardened-only HD key derivation. Pure Rust, no_std. ML-DSA-87 **audited by Neodyme.** | [PQC](../deep-dives/pqc.md), [Audits](./audits.md) |
| [qp-poseidon](https://github.com/Quantus-Network/qp-poseidon) · [DeepWiki](https://deepwiki.com/Quantus-Network/qp-poseidon) | Rust | Poseidon2 over the Goldilocks field. Used for block hashes, account IDs, QPoW mining, and ZK circuits. | [PQC](../deep-dives/pqc.md), [QPoW](../deep-dives/qpow.md) |
| [qp-plonky2](https://github.com/Quantus-Network/qp-plonky2) · [DeepWiki](https://deepwiki.com/Quantus-Network/qp-plonky2) | Rust | Fork of Polygon Zero's Plonky2 proof system used by the wormhole circuits. Hash-based, no trusted setup. | [Wormhole](../deep-dives/wormhole.md) |
| [qp-human-checkphrase](https://github.com/Quantus-Network/qp-human-checkphrase) | Python, Rust | Human-readable address check-phrases. | [Safety](../deep-dives/safety.md) |

## Clients and SDKs

| Repository | Language | Description | Docs |
|------------|----------|-------------|------|
| [quantus-cli](https://github.com/Quantus-Network/quantus-cli) · [DeepWiki](https://deepwiki.com/Quantus-Network/quantus-cli) | Rust | Command-line client and Rust library built on subxt: wallets, signing, transfers, generic pallet calls. | [Architecture](../architecture.md) |
| [quantus-apps](https://github.com/Quantus-Network/quantus-apps) · [DeepWiki](https://deepwiki.com/Quantus-Network/quantus-apps) | Dart | Mobile, desktop, and cold wallets, the Miner App, and the Dart SDK (`quantus_sdk`). | -- |
| [quantus-wasm](https://github.com/Quantus-Network/quantus-wasm) | Rust | JavaScript/WASM wrapper for Quantus primitives (ML-DSA signing, key derivation, Poseidon2). | [PQC](../deep-dives/pqc.md) |
| [polkadart](https://github.com/Quantus-Network/polkadart) | Dart | Fork of the Polkadart SDK with the Quantus ML-DSA signature scheme. | -- |
| [quantus_ur](https://github.com/Quantus-Network/quantus_ur) | Rust | UR QR encoding for air-gapped signing with hardware wallets. | -- |

## Mining

| Repository | Language | Description | Docs |
|------------|----------|-------------|------|
| [quantus-miner](https://github.com/Quantus-Network/quantus-miner) · [Latest Release](https://github.com/Quantus-Network/quantus-miner/releases/latest) · [DeepWiki](https://deepwiki.com/Quantus-Network/quantus-miner) | Rust | External CPU/GPU miner. | [Miner protocol](../deep-dives/miner-protocol.md), [Mining guide](../guides/mining.md) |

## Infrastructure

| Repository | Language | Description | Docs |
|------------|----------|-------------|------|
| [explorer](https://github.com/Quantus-Network/explorer) · [DeepWiki](https://deepwiki.com/Quantus-Network/explorer) | TypeScript | Block explorer at [explorer.quantus.com](https://explorer.quantus.com). | [Tools](./tools-and-community.md) |
| [quantus-subsquid-public](https://github.com/Quantus-Network/quantus-subsquid-public) | TypeScript | Subsquid indexer: blocks, extrinsics, transfers, and miner rewards in Postgres, served over GraphQL. | -- |
| [chain-telemetry](https://github.com/Quantus-Network/chain-telemetry) | Rust, TypeScript | Fork of Substrate Telemetry. Backend and frontend for node telemetry. | -- |

## Specifications

| Repository | Language | Description | Docs |
|------------|----------|-------------|------|
| [improvement-proposals](https://github.com/Quantus-Network/improvement-proposals) | Markdown | Quantus Improvement Proposals (QIPs). | -- |
| [docs](https://github.com/Quantus-Network/docs) | Markdown | Source of this documentation site. | -- |

## How They Fit Together

Dependencies below are taken from each repository's `Cargo.toml` or `pubspec.yaml`.

- **chain** builds on the cryptography repositories: `qp-rusty-crystals` for signatures and key derivation, `qp-poseidon` for hashing and mining, and the `qp-zk-circuits` verifier crates (with `qp-plonky2`) to check wormhole proofs on-chain.
- **chain** also publishes crates that clients reuse: `qp-dilithium-crypto` (signature and account types) and `quantus-miner-api` (node-to-miner message types).
- **qp-zk-circuits** is built on `qp-plonky2` and `qp-poseidon`.
- **quantus-cli** talks to a node over JSON-RPC. It uses `qp-rusty-crystals`, `qp-poseidon`, and `qp-dilithium-crypto` for keys and signing, the `qp-zk-circuits` provers to build wormhole proofs client-side, `qp-human-checkphrase` for check-phrases, and `quantus_ur` for QR signing.
- **quantus-apps** uses the `polkadart` fork for RPC and extrinsics. Its Rust core uses the same `qp-rusty-crystals`, `qp-poseidon`, `qp-zk-circuits`, and `quantus_ur` crates. The Miner App runs a node and the `quantus-miner` binary.
- **quantus-wasm** packages `qp-rusty-crystals`, `qp-poseidon`, and `qp-dilithium-crypto` for JavaScript.
- **quantus-miner** connects to a node over QUIC using `quantus-miner-api` and computes the QPoW hash with `qp-poseidon`.
- **quantus-subsquid-public** indexes a node over RPC; **explorer** reads the indexer's GraphQL API.
- **chain-telemetry** receives telemetry from nodes. The chain specs point nodes at `telemetry.quantus.com` by default.

## Other Public Repositories

| Repository | Language | Description | Docs |
|------------|----------|-------------|------|
| [near-mpc](https://github.com/Quantus-Network/near-mpc) · [DeepWiki](https://deepwiki.com/Quantus-Network/near-mpc) | Rust | Fork of the NEAR MPC node for threshold signature generation. **Under audit by Hashcloak.** | [NEAR Integration](../deep-dives/near-integration.md), [Audits](./audits.md) |
| [nearcore](https://github.com/Quantus-Network/nearcore) | Rust | Fork of the NEAR Protocol reference client. | [NEAR Integration](../deep-dives/near-integration.md) |
| [keystone3-firmware](https://github.com/Quantus-Network/keystone3-firmware) | C, Rust | Fork of Keystone 3 hardware wallet firmware with a Quantus app (ML-DSA signing via `qp-rusty-crystals`, QR via `quantus_ur`). | -- |
| [slips](https://github.com/Quantus-Network/slips) | Markdown | Fork of SatoshiLabs Improvement Proposals. | -- |
| [monitoring](https://github.com/Quantus-Network/monitoring) · [DeepWiki](https://deepwiki.com/Quantus-Network/monitoring) | Python | Network monitoring scripts and configuration. | -- |
| [report-card](https://github.com/Quantus-Network/report-card) | Astro | Quantum Security Report Card: rates other chains' quantum readiness. | -- |
| [privacy-score](https://github.com/Quantus-Network/privacy-score) | TypeScript | Privacy scoring tool for blockchain protocols. | -- |
