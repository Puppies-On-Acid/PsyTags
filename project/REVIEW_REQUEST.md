# Independent read-only review request

Populate exact verified refs before giving this prompt to Claude Code or another approved independent reviewer. Do not substitute invented SHAs. Self-review does not count as independent review.

```text
Review PsyTags READ ONLY. Do not edit or format files, apply fixes, create commits,
change branches, modify issues/PRs, merge, deploy, delete or write real music files.

Fork: Puppies-On-Acid/PsyTags; upstream: Psysonic/PsyTags.
Target branch and exact HEAD SHA: [verified]
Comparison baseline SHA: [verified]
Owner-approved scope and exclusions: [spec/decision]
Relevant upstream changes and changed files: [links]
Reported tests and benchmark evidence: [commands, environments, results]
Known risks and negative cases: [list]

Read current upstream CONTRIBUTING.md and meta/project-hub AGENTS.md,
project/QUALITY_GATES.md explicitly; they may not exist in the code checkout.
Verify actual refs and diff independently. Review metadata preservation,
format-specific fields and IDs, ambiguity, file-write/undo failure paths,
audio integrity, performance, API limits, PySide6 UX/i18n and MCP safety as relevant.
Use only disposable fixtures for any permitted checks; no real library writes.

Return findings Critical/High/Medium/Low/Info with file:line evidence,
reproduction, user impact and suggested remediation. Identify gaps in tests,
scope, architecture, performance, privacy and compatibility. Separate verified
facts from assertions and give readiness verdicts and conditions. No fixes.
```

After review, reconcile against live HEAD and prior findings. Any material changed head requires fresh verification and appropriate re-review.
