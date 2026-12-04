# Cycle 436 — DefiLlama #20663

Issue: https://github.com/DefiLlama/DefiLlama-Adapters/issues/20663 (open, zero comments at retrieval). Open PR search by issue number returned no matches, not conclusive.

Verified upstream Kromatika adapter (blob f478ff6847fc3f4539156c7db007564f33ca35c3): https://github.com/DefiLlama/DefiLlama-Adapters/blob/main/projects/kromatika/index.js
- Ethereum KROM: 0x3af33bef05c2dcb3c7288b77fe1c8d2aeba4d789
- Optimism KROM: 0xf98dcd95217e15e05d8638da4c91125e59590b07
- Organization search for the Ethereum address returned only the adapter and registries/treasury.js (which also assigns it to Ethereum).
- Organization search for Kromatika returned those two files and dimension-adapters/fees/kromatika.ts. No authoritative /protocols address metadata source identified by these limited searches. registries/index.js loads adapter routing metadata; it does not establish ownership of the API address field.

Issue reports nine affected records; no independent live API or RPC verification this cycle. Do not modify the already-consistent adapter or infer corrections for other protocols from this single source comparison. Defer until authoritative metadata location and fresh on-chain/API evidence are available. No native tests, production changes, upstream submissions or issue comments.
