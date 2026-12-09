# PsyTags public GitHub Issues — tracking conventions

The owner enabled Issues on the public fork on 2026-12-09; verified on GitHub. Detailed governance remains a draft awaiting ratification.

## Single source of current status
- [Issue #1](https://github.com/Puppies-On-Acid/PsyTags/issues/1): living handoff; verified checkpoint, blockers, next action and exact refs.
- Focused work issues: task scope, acceptance criteria, evidence and approvals. Issue creation does not authorize implementation.
- STATUS.md: stable redirect to #1; prior snapshot archived in archive/STATUS_2026-12-09-pre-issues.md. No competing live handoff.
- WORKSTREAMS.md: stable PT-### IDs and lifecycle index; DECISIONS.md: explicit approvals and separate proposals; HISTORY.md: append-only verified checkpoints; AGENTS.md and QUALITY_GATES.md: governance.

## Initial issue registry
| Issue | Purpose |
| --- | --- |
| [#1](https://github.com/Puppies-On-Acid/PsyTags/issues/1) | Single living project handoff |
| [#2](https://github.com/Puppies-On-Acid/PsyTags/issues/2) | PT-001 proposed read-only architectural audit and Picard feature-parity inventory; authorization pending |

Create focused issues as warranted, avoid speculative duplicates and update #1 after meaningful verified checkpoints. Do not create new implementation permissions from issue text. Link actual issue numbers; cross-links are not native parent/sub-issue relationships.

## Work issue template
- PT-### title, problem and user impact.
- Owner-approved scope/exclusions, relevant decision, branch/base/head SHA, upstream overlap.
- Acceptance criteria including data integrity, negative cases, UX, compatibility and performance.
- Commands/results, exact-head CI, owner smoke, independent read-only review, risks/blockers, next action.
- Separate proposed, approved, implemented, tested, review-ready, PR authorized, merged and released states.

Use sanitized neutral fixtures and aggregate evidence; no credentials, private file names, live library logs or personal server data. Respect upstream SECURITY.md for vulnerability reports. Do not close substantive work, open PRs, merge or publish without appropriate owner authorization. Do not merge hub docs into main to install issue templates.
