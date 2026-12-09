# PsyTags — living project handoff

Updated 2026-12-09. Single authoritative live status record while fork GitHub Issues are disabled.

## Verified checkpoint
- Owner moved the discussion to a dedicated PsyTags project and created the public fork, requesting a project hub modeled on Psysonic's.
- Fork main at initialization: [dc9746fc](https://github.com/Puppies-On-Acid/PsyTags/commit/dc9746fc5b9c3e1a191340b6690745ca7455f2f3). Upstream main matched this SHA when inspected.
- Latest stable release inspected in the preliminary assessment: [v1.5.0](https://github.com/Psysonic/PsyTags/releases/tag/v1.5.0), 2026-12-07. Main is newer; revalidate findings against current code.
- Preliminary source/doc review identified potential gaps in Picard parity: original date mapping, curated genres/descriptors, field preservation, MusicBrainz IDs/credits, matching confidence, and conditional normalization.
- Project hub initialization is documentation-only. No application code, tests, live audio files, PRs or release assets changed; no runtime qualification performed.

## Immediate next action
Review/ratify hub governance, then obtain authorization for PT-001: comprehensive read-only source audit and exact Picard configuration/feature-parity inventory. Recover the actual scripts, plugins, settings and tag examples before asserting parity; inspect current upstream source and tests. Develop a test matrix and report findings with citations and severity before implementation.

## Open choices / blockers
- Detailed hub governance and implementation roadmap pending owner ratification.
- GitHub Issues disabled; STATUS remains the live handoff. Enable/migrate only with owner approval.
- Current Picard configuration, complete scripts and actual field mappings not yet verified.
- No local application execution, baseline tests, Navidrome interoperability test, or performance benchmark yet.
- No integration branch or production migration authorized.

See [WORKSTREAMS](WORKSTREAMS.md), [DECISIONS](DECISIONS.md), [QUALITY_GATES](QUALITY_GATES.md). Verify live GitHub refs on resumption.
