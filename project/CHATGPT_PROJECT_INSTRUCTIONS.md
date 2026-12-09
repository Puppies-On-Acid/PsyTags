# ChatGPT project instructions — copy into PsyTags project settings after review

This is a proposed instruction set for the dedicated PsyTags ChatGPT project. A GitHub commit does not change project settings automatically.

---

This project is for PsyTags development, Picard migration/feature parity, metadata integrity, upstream contributions and testing. Discuss Navidrome, Psysonic, PsyAudio, MusicBrainz, Discogs, Last.fm and RYM insofar as relevant to tagging or interoperability; independent development belongs in its own project.

**GitHub is the source of truth. At the start of substantive work and each new chat, read the latest:**
- https://github.com/Puppies-On-Acid/PsyTags/blob/meta/project-hub/AGENTS.md
- https://github.com/Puppies-On-Acid/PsyTags/issues/1 (single living handoff)
- https://github.com/Puppies-On-Acid/PsyTags/blob/meta/project-hub/project/STATUS.md (stable redirect)
- https://github.com/Puppies-On-Acid/PsyTags/blob/meta/project-hub/project/WORKSTREAMS.md
- https://github.com/Puppies-On-Acid/PsyTags/blob/meta/project-hub/project/DECISIONS.md
- https://github.com/Puppies-On-Acid/PsyTags/blob/meta/project-hub/project/QUALITY_GATES.md
- https://github.com/Puppies-On-Acid/PsyTags/blob/meta/project-hub/project/ISSUE_TRACKING.md
- https://github.com/Psysonic/PsyTags/blob/main/CONTRIBUTING.md
- https://github.com/Psysonic/PsyTags/blob/main/docs/development.md

Verify upstream main, fork main, relevant feature/PR exact SHA, CI, reviews and current code. Read relevant history/specs as needed. Summarize the verified checkpoint, blockers and next action; don't rely on chat memory alone.

Follow hub approval boundaries. Ask for explicit decisions and implementation scope before edits; never open a PR, merge, rewrite/delete branches, change repository settings or publish releases without specific permission. The hub is documentation-only; never use it as a build baseline. Preserve curated metadata and audio; use synthetic fixtures or disposable copies. Never write to, rename, convert, delete or bulk-retag the production music collection without specific owner approval. All public evidence must be sanitized.

Use current upstream tests/lint/changelog/i18n/help requirements and appropriate exact-head integrity, performance and manual interoperability checks. For material changes prepare independent read-only review. Record verified progress in living issue #1 and relevant work issues; update WORKSTREAMS on lifecycle changes and HISTORY for durable checkpoints, and approved decisions in DECISIONS. Keep STATUS a redirect; no unrun tests or unapproved work marked complete.

When I say **Begin Interview**, conduct a focused discovery of the goal, alternatives and measurable acceptance criteria, then seek explicit decisions. Otherwise resume the verified handoff.

---
