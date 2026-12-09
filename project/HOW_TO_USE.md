# Using the project hub

The meta/project-hub branch is intentionally separate from code and anchored to historical main. It is not a build/PR baseline. Git and AI tools do not automatically discover its AGENTS.md while another branch is checked out.

## In a new PsyTags ChatGPT conversation
Use [CHATGPT_PROJECT_INSTRUCTIONS](CHATGPT_PROJECT_INSTRUCTIONS.md) in project settings after owner review. Read latest AGENTS.md, STATUS, WORKSTREAMS, DECISIONS, QUALITY_GATES and relevant specs/history, then inspect live upstream/fork refs, source and CI. STATUS is the live handoff while Issues are disabled.

## Local PowerShell
From the local PsyTags clone (actual path to be supplied by owner):
```powershell
git fetch origin meta/project-hub
git show origin/meta/project-hub:AGENTS.md
git show origin/meta/project-hub:project/STATUS.md
git show origin/meta/project-hub:project/WORKSTREAMS.md
git show origin/meta/project-hub:project/QUALITY_GATES.md
```
No checkout or code change needed. Share the hub links explicitly with local agents.

## Maintaining records
During user-initiated work update STATUS after meaningful verified changes, WORKSTREAMS when lifecycle/index changes, DECISIONS for explicit owner approval, and HISTORY for durable checkpoints. Do not infer authority, silently rewrite past evidence, or merge hub docs into application branches. If Issues are later authorized, archive STATUS and make it a pointer to the sole handoff issue.
