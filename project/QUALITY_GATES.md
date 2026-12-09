# PsyTags quality and verification gates (draft v0.1)

Extend, never weaken, current upstream [CONTRIBUTING](https://github.com/Psysonic/PsyTags/blob/main/CONTRIBUTING.md) and [development guide](https://github.com/Psysonic/PsyTags/blob/main/docs/development.md). Confirm actual requirements at the target head.

## Required for material code work
- Explicit scope, baseline and acceptance criteria; one topic per PR. Correctness, negative/failure cases, regression tests, settings migration and backward compatibility. Fixes require a regression test that fails without the fix.
- Upstream baseline at initialization: Python 3.11+ (CI Python 3.12); editable installation, unittest suite with QT_QPA_PLATFORM=offscreen, Ruff; CI ShellCheck, actionlint, changelog and ci-ok. See live .github/workflows/ci.yml. For actual upstream PRs add user-facing Unreleased changelog entry, update German/English help and English translation keys as applicable.
- Windows PowerShell example (from the correct code checkout, never this hub): 
```powershell
python -m pip install -e .
$env:QT_QPA_PLATFORM = "offscreen"
python -m unittest discover -s tests
ruff check .
```
- Record platform, dependencies, SHA, exact commands, counts, skips and failures. Unrun/blocked is not PASS; CI green does not replace applicable manual tests. Test relevant Linux/macOS behavior for portable changes; release qualification is separate.

## Tagging integrity gates
- Use synthetic audio fixtures or disposable copies, isolated settings and output directory. No production paths or credentials in public evidence. Capture before/after raw tags, canonical semantic comparison and decoded-audio/stream hash as appropriate; whole-file hash may legitimately change after tag edits. Preserve audio payload and playback.
- Cover FLAC/Vorbis first, then relevant ID3, MP4, Opus and other supported formats. Verify original/edition dates, release/recording/release-track IDs, artist credits, track/disc totals, multi-value tags, Unicode, technical metadata, ReplayGain, lyrics, custom fields, embedded/external artwork and unrelated fields.
- Test standard albums, compilations, multi-disc sets, reissues, live/remix editions, missing/extra tracks, ambiguous matches, duplicates, unavailable sources, rate limits and failed/cancelled writes. Never claim heuristic confidence equals ground truth.
- Check idempotence, no-op saves, preservation, session undo and failure recovery; undo is not a durable backup. Rename/move/conversion/delete are separate explicitly approved scopes; test collisions, paths, Windows names and rollback on copies.
- Verify Navidrome rescans, album grouping, dates, genre/mood lists and Psysonic rendering against a disposable server/library where feasible. Do not assume custom fields are exposed by the server. Keep curated RYM data protected from Last.fm and audio-mood writes unless approved.

## Performance and UX
For scanner, matching, bulk edits, file list, audio inference and MCP changes, classify benchmark required/smoke/N/A with reason. Compare baseline/head using identical datasets/configuration, repeat runs, log elapsed time, memory, responsiveness, cancellation, file I/O, API requests and failures; respect API rate limits. Proposed scale tiers: 100 / 1,000 / 10,000 / 120,000 synthetic or authorized read-only tracks. Numeric budgets require owner agreement. Include keyboard/accessibility, localization, progress, error feedback and preview/approval UX. No full-library write benchmark on live music.

## Review and release
Independent read-only review for material changes using [REVIEW_REQUEST](REVIEW_REQUEST.md); reconcile exact head and findings. Report separate correctness, compatibility, safety, performance and readiness verdicts. Request explicit PR permission; upstream maintainers merge and release. No code or runtime checks were performed as part of hub initialization.
