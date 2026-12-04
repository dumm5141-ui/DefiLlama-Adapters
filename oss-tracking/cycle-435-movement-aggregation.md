# Cycle 435 — Movement chain aggregation

Issue: https://github.com/DefiLlama/DefiLlama-Adapters/issues/21165

Cycle 434 verified internal `move` usage in chains.json, env.js (MOVE_RPC), Avalon adapter (export keys, core assets and RPC calls), aptos.js helper endpoint map, and test.js export validation. SDK pinned at 5.0.254. Two open PR searches returned no matches, not conclusive. Live API retrieval was blocked by browser service usage limit; figures in issue discussion are contributor-reported, not independently reproduced.

Cycle 435: organization repository searches for `api` and `server` returned SDKs, docs and specialized servers, but did not identify the protocol TVL aggregation backend. Organization code search `chainTvls Movement` returned no matches; `chainTvls` returned consumer and adapter code, not an identified aggregation implementation. Search coverage is limited, so this does not prove backend source is private or unavailable everywhere.

Decision: defer production changes until ownership and normalization contract are confirmed. Do not rename `move` in the adapter registry alone. Proposed regression requirements: single-chain Movement protocol counts once even if a display alias is emitted; multi-chain Movement protocol contributes its Move bucket exactly once, without dropping other chains; aliases must not double-count totals; non-Movement chains and historical data remain unchanged. These are planned tests, not executed tests.

No production code, upstream PR or issue comment changes. Next candidate: #20663, verify metadata ownership and duplicate work before implementation.
