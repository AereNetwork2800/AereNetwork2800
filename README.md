# Aere Network

Aere Network builds the trust layer of the digital world: post-quantum identity, verifiable proof and cryptographic migration that
anyone can verify offline. Four lines, Shield, Agents, Identity and Proof, run on a live public network, chain 2800, whose blocks
carry post-quantum certificates.

Site: https://aere.network · Documentation: https://aere.network/docs/ · Canonical repositories: https://git.aere.network/aere-network
(the repositories here are mirrors)

## Start here

| Repository | What it is |
|---|---|
| [aere-starter](https://github.com/AereNetwork2800/aere-starter) | Three small projects to copy from: a contract that acts only on a post-quantum signature (Hardhat, Foundry) and an account whose only key is post-quantum, on the Aere Network testnet. |
| [aere-node](https://github.com/AereNetwork2800/aere-node) | The Besu fork that runs Aere Network mainnet (chain 2800): validators sign consensus with Falcon-512, with SLH-DSA in every fourth checkpoint; post-quantum signature precompiles for contracts. |
| [aere-client2](https://github.com/AereNetwork2800/aere-client2) | Aere Network post-quantum additions to Nethermind: the second execution client for chain 2800. |
| [aere-docs](https://github.com/AereNetwork2800/aere-docs) | Technical documentation, specifications and reproduction instructions. |
| [aere-research](https://github.com/AereNetwork2800/aere-research) | Research: post-quantum verification, formal proofs, known-answer tests, benchmarks. |
| [aere-contracts](https://github.com/AereNetwork2800/aere-contracts) | Smart contracts. Every deployed address here can be checked against chain 2800. |
| [sdk-js](https://github.com/AereNetwork2800/sdk-js) | TypeScript SDK for chain 2800: typed clients for the deployed contracts and the post-quantum precompiles. |
| [aere-cloud-sdk](https://github.com/AereNetwork2800/aere-cloud-sdk) | Official SDK for the Aere Cloud API (RPC, post-quantum signature verification, chain data). |
| [aere-quantum](https://github.com/AereNetwork2800/aere-quantum) | Self-hosted post-quantum infrastructure: TLS 1.3 gateway with X25519MLKEM768, hybrid KMS (ML-KEM-768/ML-DSA-65), ML-DSA private CA. Zero dependencies, Node.js 24. |
| [aere-proof-of-software](https://github.com/AereNetwork2800/aere-proof-of-software) | Proof of Software: what was built, from what, by whom and when, verifiable without trusting Aere Network. |
| [pqc-migration-toolkit](https://github.com/AereNetwork2800/pqc-migration-toolkit) | Measure an EVM address quantum exposure from its bytecode. Zero dependencies, runs against any node you operate. |

## Check it yourself

Count the classical signatures in any block header of chain 2800, with two commands and no account:
see https://aere.network/post-quantum for the tool and the exact command.

Security reports: see SECURITY.md in each repository.
