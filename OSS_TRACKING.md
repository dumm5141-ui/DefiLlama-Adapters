# OSS contribution tracking

Upstream: https://github.com/DefiLlama/DefiLlama-Adapters

Tracking only; never merge this branch or base contribution PRs on it.

## Rules
- Verify upstream contribution and AI policies, instructions, PR template, CI and historical rejected PRs. Disclose AI assistance truthfully; respect assignment and approval rules.
- Select open, unassigned issues regardless of author association, without active competing PRs or claimed work; check timelines, comments, linked PRs and current code. Recheck before submission.
- One active upstream PR per organization. Independently base fixes on current upstream target; no stacked PRs. Minimal cohesive change with regression tests, no unrelated refactoring.
- Reproduce, run relevant tests and check fork CI without adding secrets. Record exact SHAs, commands, results and limitations. Do not claim unrun checks passed or submit if validation cannot be established.
- Review diff for scope, compatibility, style, test quality and security. Leave approval/merge to maintainers. Monitor own PR comments and CI and address substantive feedback; do not spam.
- Record issue selection, exclusions, PR links, reviews, CI, blockers and next steps here; no secrets or private details. Pursue an interview through appropriate hiring channels after accepted work.

## Log
- 2026-12-04: Upstream parent verified; tracking initialized. No new contribution submitted.

## 2026-12-04 — initial screening
- Initial open-issue scan returned maintainer-created #19016 (Hatom bridge TVL), #17720 (Soso index TVL) and #10566 (whitelabeled protocols). Check timelines, competing PRs and live-data validation requirements; no issue selected.
- No implementation or PR submitted; initial scan only.

## 2026-12-04 — revised workflow
- User removed the maintainer-authorship eligibility restriction; all issue authors may qualify. Repository-specific approval, no duplicate/claimed work, independent PR base, tests and CI gates remain unchanged.
- The hourly schedule is read-only PR status notification; no repository writes, implementation, CI triggers, reviews or tracking updates from the schedule. Implementation, validation and PR creation are separate interactive work.

## 2026-12-04 — cycle 73: issue timeline screening
- #21165 Movement discrepancy: reporter and another contributor report successful Avalon adapter execution and inconsistent API aggregation/alias mapping; no isolated adapter defect established. Do not rename chain keys blindly.
- #19073 Mezo: existing #19133/#20007/#21641 cover proposed or separate missing liquidity sources; avoid bridge double-counting. No independent missing asset established.
- #19689 Felix: contributor reports #19905 fixes missing vaults; maintainer states felix-vanilla was removed to avoid duplicate asset tracking and remaining discrepancy is under investigation. Do not restore it speculatively.
- No new implementation or PR. Continue rotation through other organizations.

## 2026-12-04 — cycle 80
- Cycle 80: 24 unassigned open issue listings screened. #22484 source projects/treasury/frankencoin.js uses treasuryExports with full own-token balance and explicitly describes inclusion of minter reserves. Reporter and another commenter offered implementation conditional on maintainer methodology approval; excluded despite no exact-number matching PR. Reported block 26536375 numbers not independently queried by this agent. #17720, #19016, #19073, #19689 have related PRs; not eligible without deeper status/methodology checks. README requires chain-derived values and node test.js, no lockfile changes. No adapter edits or PRs. Optics #1603 open, 14 successful checks, macOS in progress, sample skipped; schedule unchanged.
