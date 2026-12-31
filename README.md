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
| [aere-node](https://github.com/AereNetwork2800/aere-node) | The node software of Aere Network (chain 2800): a Besu fork whose validators sign consensus with post-quantum keys. |
| [aere-client2](https://github.com/AereNetwork2800/aere-client2) | The second client of Aere Network, for Nethermind: QBFT where every consensus message carries a post-quantum seal. |
| [aere-docs](https://github.com/AereNetwork2800/aere-docs) | Technical documentation of Aere Network. |
| [aere-research](https://github.com/AereNetwork2800/aere-research) | Specifications (AIPs), proofs, test vectors and measurements behind Aere Network. |
| [aere-contracts](https://github.com/AereNetwork2800/aere-contracts) | The smart contracts of Aere Network. Every address can be checked against the chain. |
| [sdk-js](https://github.com/AereNetwork2800/sdk-js) | TypeScript SDK for Aere Network: contracts, ML-DSA accounts and the post-quantum precompiles. `npm install @aerenetwork/sdk` |
| [aere-cloud-sdk](https://github.com/AereNetwork2800/aere-cloud-sdk) | Client for the Aere Cloud API in JavaScript, Python, Go, Java and C#. |
| [aere-quantum](https://github.com/AereNetwork2800/aere-quantum) | Self-hosted post-quantum security: TLS gateway, key management, certificate authority, secrets, crypto inventory. No dependencies. |
| [aere-proof-of-software](https://github.com/AereNetwork2800/aere-proof-of-software) | Prove what was built, from which source, by whom and when. Post-quantum signatures and bills of materials. |
| [pqc-migration-toolkit](https://github.com/AereNetwork2800/pqc-migration-toolkit) | Is an EVM address exposed to a quantum computer? Measured from its bytecode, on any node. |

## Check it yourself

Count the classical signatures in any block header of chain 2800, with two commands and no account:
see https://aere.network/post-quantum for the tool and the exact command.

The full verifier also runs against a public mainnet endpoint that we do not operate:
https://aere.network/blog-first-mainnet-endpoint-we-do-not-run.html

Security reports: see SECURITY.md in each repository.
