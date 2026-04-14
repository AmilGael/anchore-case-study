# Anchore — Immutable Digital Notary (Case Study)

> This is a case-study repo documenting my work on Anchore.
> **The original team repo is private — available upon request.**

## What it is
Anchore is an immutable digital notary. Users upload documents, the platform hashes them and anchors the hash on-chain via a Solidity smart contract. Anyone can later verify a document's authenticity and timestamp without trusting a central party.

## Tech stack
- **Backend:** Python
- **Smart contracts:** Solidity (Ethereum-compatible chain)
- **Web3:** web3.py / ethers for on-chain interaction
- **Frontend:** Web UI (React / Next.js)
- **Storage:** PostgreSQL for metadata

_(Update this section to match the exact stack in the original repo.)_

## Architecture (short)
The Python backend hashes uploaded documents (SHA-256) and exposes an API to register hashes. The Solidity contract stores `{documentHash → {owner, timestamp}}` on-chain. For verification, the backend reads the contract and confirms the stored hash matches the current file. The frontend handles uploads, wallet connection, and verification.

```
[Frontend] ──► [Python API] ──► [Web3 layer] ──► [Solidity notary contract on-chain]
                    │
                    └──► [PostgreSQL metadata]
```

## What I built
- **Python backend service** — document hashing, REST API, PostgreSQL integration for metadata.
- **Solidity smart contract** — notary contract storing document hashes with owner and timestamp; events for indexable notarizations.
- **Web3 integration** — wallet connect, transaction signing, reading notary state from the backend.
- **Frontend / UI** — upload, verify, and ownership-proof flows.

## Screenshots / Demo
_Screenshots to be added._

## Note
The original team repository is private. Source access is available upon request.
