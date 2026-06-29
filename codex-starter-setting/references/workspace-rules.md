# Workspace Rules Template

Use this reference when creating or refreshing a Codex workspace. Translate labels to the user's preferred language when useful, but keep the operating rules explicit.

## Recommended Workspace Structure

```text
workspace/
|-- AGENTS.md
|-- global-workbench.md
|-- compound-learning-log.md
|-- new-project-sop.md
|-- Projects/
|   |-- Project001_ProjectName/
|   `-- Project002_ProjectName/
|-- Templates/
`-- Archive/
```

## AGENTS.md Starter Rules

```markdown
# AGENTS.md

## Global Rule Entry

- Before starting any new project, read:
  - `global-workbench.md`
  - `compound-learning-log.md`
  - `new-project-sop.md`
- New projects must be created under `Projects/` with the name `ProjectXXX_ProjectName`.
- Project materials, scripts, process notes, outputs, and retrospectives must be archived in the project folder.
- When changing long-term rules, check and synchronize both `global-workbench.md` and the current `AGENTS.md` in the same turn.

## Local Software Authorization

- Codex may open, call, or automate installed local software only when the user explicitly authorizes it for the task.
- Do not leak, persist in plaintext, or transmit sensitive credentials.
- The user must personally confirm account login, QR-code approval, payment, deletion, irreversible authorization, or unclear-risk actions.

## Automation Catch-Up

- If a scheduled task missed its run because the computer was off/asleep, network was unavailable, a service was down, an API/model failed, permissions were missing, or another environment issue occurred, rerun it as soon as conditions recover.
- Do not wait for the next scheduled trigger and do not abandon the task because the planned time passed.
- Catch-up results must include original planned time, actual catch-up time, delay reason, and output location.

## Dual-Path Automation Delivery

- Successful automations must land results both in Codex-side traceable files/logs/threads and in the promised external channel.
- Do not treat external notification alone as complete.
- Do not treat Codex-side logging alone as complete when an external notification was promised.
- If either side fails, record the failure reason and complete the missing side after conditions recover.
```

## New Project SOP

1. Read global rules, retrospective log, new-project SOP, current `AGENTS.md`, and relevant `project-log.md` if continuing existing work.
2. Inspect existing `Projects/ProjectXXX_*` folders.
3. Choose the next unused three-digit number.
4. Create `ProjectXXX_ProjectName`.
5. Create:
   - `00_project-overview.md`
   - `01_requirements/`
   - `02_inputs/`
   - `03_process/`
   - `04_outputs/`
   - `05_retrospective/`
   - `archive/`
   - `project-log.md`
6. Keep every task artifact in that folder.
7. At the end, add a retrospective note when there is reusable learning.

## Project Overview Template

```markdown
# ProjectXXX_ProjectName

## Goal

## User Request

## Inputs

## Constraints

## Process Notes

## Deliverables

## Todo

## Done Criteria
```

## Compound Learning Log Template

```markdown
## YYYY-MM-DD - Title

- Project:
- Scenario:
- Problem:
- Direct cause:
- Root cause:
- Fix:
- Future reuse:
- Related files:
- Tags:
```

## Runtime Verification Rules

- Do not verify installation only by checking that files exist.
- For `.env` or key configuration, verify with the application's actual parser.
- Prefer UTF-8 without BOM for `.env` files.
- For local web apps, check process/port and make a real HTTP request.
- For data workflows, run a minimal real-data sample.
- For document/CSV/JSON/table heading changes, read back the produced file and verify the exported content.
- For slow multi-agent or LLM workflows, locate the stage first: process/port, config/key, input parsing, data source, model call, context length, output token volume.
