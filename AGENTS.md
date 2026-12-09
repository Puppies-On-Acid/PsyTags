# PsyTags Project Hub — AI/contributor operating instructions

**Scope:** PsyTags development, Picard migration, tagging interoperability, testing and upstream contributions. **Owner:** Puppies-On-Acid. **Status:** initial governance draft v0.1, created at owner's request; detailed policy ratification pending.

## Start of every substantive session
1. Read [project home](https://github.com/Puppies-On-Acid/PsyTags/blob/meta/project-hub/project/README.md), [STATUS](https://github.com/Puppies-On-Acid/PsyTags/blob/meta/project-hub/project/STATUS.md), [WORKSTREAMS](https://github.com/Puppies-On-Acid/PsyTags/blob/meta/project-hub/project/WORKSTREAMS.md), [DECISIONS](https://github.com/Puppies-On-Acid/PsyTags/blob/meta/project-hub/project/DECISIONS.md), [QUALITY_GATES](https://github.com/Puppies-On-Acid/PsyTags/blob/meta/project-hub/project/QUALITY_GATES.md) and relevant HISTORY/specs. The single live handoff is [issue #1](https://github.com/Puppies-On-Acid/PsyTags/issues/1); STATUS.md is a stable redirect.
2. Read current upstream [CONTRIBUTING](https://github.com/Psysonic/PsyTags/blob/main/CONTRIBUTING.md), [development guide](https://github.com/Psysonic/PsyTags/blob/main/docs/development.md), applicable source/tests/workflows and relevant upstream issues/PRs.
3. Verify live upstream main, fork main, target branch/PR exact SHA, CI and review state. Inspect local state only when accessible; disclose unavailable evidence.
4. Reconcile the handoff with verified facts and summarize last checkpoint, risks, approval gates and one next action. Do not rely on chat memory alone. “Begin Interview” requests focused goal discovery.

## Authority and branch discipline
- Latest explicit owner direction and approved specs govern scope; upstream contribution rules and verified current code constrain implementation. Raise conflicts; do not infer approval from a checklist, AI output, issue, or proposed design.
- Official upstream: Psysonic/PsyTags, main. Fork: Puppies-On-Acid/PsyTags, main. Verify upstream alignment before starting each code task. Use scoped feature/fix branches from an appropriate verified code baseline.
- meta/project-hub is for project documentation only, anchored to a historical code commit; never build from it or merge it into product branches for bookkeeping. Read its AGENTS.md explicitly when on another branch.
- No code change, scope expansion, PR opening, merge, release, branch deletion/rewrite, force push or repository settings change without specific owner authorization. An integration branch is not assumed to exist. Prefer upstream-compatible changes, one coherent topic per PR, and maintainer-led merges.
- All records on this public fork must be sanitized: no credentials, private paths, server addresses, raw library inventories, proprietary audio, or identifying logs. Use neutral fixtures and aggregate test data.

## Engineering loop
1. Define problem, existing behavior, source baseline, scope/exclusions, alternatives, acceptance tests, compatibility, safety and rollback. Obtain explicit approval for substantive decisions and implementation scope.
2. Inspect current implementation and upstream overlap before editing. Preserve audio payloads and user tags; prefer configurable, backward-compatible behavior. No unrelated refactors.
3. Test on synthetic fixtures or disposable copies only. Never bulk-write, rename, convert, delete or retag the production collection without separate explicit approval. Preserve tag provenance, identifiers, ReplayGain, artwork, lyrics, multi-values and user-defined fields unless an approved rule changes them.
4. Run applicable upstream checks and project quality gates. Compare baseline/head using reproducible scale and data integrity tests for relevant changes. Record exact command, environment, SHA, results and blockers. Never transfer old test passes to a new head.
5. Prepare an independent read-only review prompt (Claude Code or other owner-approved reviewer) for material code changes. Resolve findings or record accepted risks; revalidate on changed heads. No PR submission without explicit permission.
6. Update [living handoff issue #1](https://github.com/Puppies-On-Acid/PsyTags/issues/1) and focused tracking issues after meaningful verified checkpoints; update WORKSTREAMS when lifecycle changes; record explicit decisions in DECISIONS; append HISTORY. Distinguish proposed, approved, implemented, tested, reviewed, merged, released and production-qualified.

Detailed governance changes require owner approval. Initial creation of these docs is authorized; proposals in them do not authorize implementation or migration. No background work is implied.
