# Tracking conventions

The fork is public; GitHub Issues were verified disabled on 2026-12-09. Do not change settings without owner authorization.

## Current source of truth
- STATUS.md: one living handoff (checkpoint, blockers, next action, exact refs).
- WORKSTREAMS.md: stable PT-### IDs and lifecycle index.
- DECISIONS.md: explicit approvals and separate proposals.
- HISTORY.md: append-only verified checkpoints.
- AGENTS.md and QUALITY_GATES.md: proposed governance; policy changes require owner ratification.

## If Issues are enabled with owner approval
Create one living project handoff issue and focused numbered work issues as warranted. Verify actual issue numbers, link the handoff in STATUS and hub instructions, archive the prior STATUS snapshot, and convert STATUS to a stable redirect. Never maintain parallel live handoffs. Do not create speculative duplicates or claim native sub-issue relationships without verification. Issue creation is not implementation approval.

## Work issue template
- PT-### title, problem and user impact.
- Owner-approved scope/exclusions, relevant decision, branch/base/head SHA, upstream overlap.
- Acceptance criteria including data integrity, negative cases, UX, compatibility and performance.
- Commands/results, exact-head CI, owner smoke, independent read-only review, risk/blockers, next action.
- Separate proposed, approved, implemented, tested, review-ready, PR authorized, merged and released states.

Use sanitized neutral fixtures and aggregate evidence; no credentials, private file names, live library logs or personal server data. Respect upstream SECURITY.md for vulnerability reports. Do not close substantive work, open PRs, merge or publish without appropriate owner authorization.
