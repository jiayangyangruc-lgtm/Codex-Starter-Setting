---
name: codex-starter-setting
description: Set up, audit, or apply a disciplined Codex workspace operating system for new users or teams. Use when the user wants Codex project rules, AGENTS.md/workspace rules, project folder SOPs, project logs, retrospective logs, automation catch-up rules, dual-path delivery checks, local tool authorization guardrails, or a reusable "Codex Starter Setting" onboarding setup.
---

# Codex Starter Setting

## Purpose

Use this skill to establish a repeatable Codex working system: every meaningful task becomes a traceable project, long-term rules stay synchronized, automation failures are caught up, and final outputs are verified and archived.

## Core Workflow

1. Locate the user's workspace root.
   - If the user gives a path, use it.
   - If no path is given, propose a simple root such as `~/CodexWorkspace` or `~/Desktop/workspace`.
   - Keep all generated project materials inside that root unless the user explicitly chooses another location.

2. Read existing rules before changing anything.
   - Check for `AGENTS.md` in the current workspace.
   - Check for workspace-level rules such as `global-workbench.md`, `compound-learning-log.md`, and `new-project-sop.md`.
   - If these files do not exist, create them from `references/workspace-rules.md`.

3. Create or identify the project folder before doing project work.
   - Use `Projects/ProjectXXX_ProjectName`.
   - Pick the next unused three-digit number.
   - Create the standard subfolders: `01_requirements`, `02_inputs`, `03_process`, `04_outputs`, `05_retrospective`, and `archive`.
   - Add `00_project-overview.md` and `project-log.md`.

4. Archive all task artifacts in the project folder.
   - Put source inputs, generated files, scripts, logs, screenshots, and final outputs under the project folder.
   - If an external file is referenced but not copied, record its source and reason in `project-log.md`.

5. Keep long-term rules synchronized.
   - When changing durable behavior rules, check both workspace-level rules and the current `AGENTS.md` in the same turn.
   - Synchronize rules that should apply in both places.
   - Record the rule change in the project log or retrospective log.

6. Verify runtime changes with the actual application path.
   - For CLI tools, run `--help` or an equivalent health check.
   - For Python tools, verify imports and environment variables with the same parser the app uses.
   - For local web tools, verify the port is listening and an HTTP request succeeds.
   - For data tools, run a minimal real-data sample.
   - For output-format changes, read back the produced file, not only the source code diff.

7. Treat automation delivery as a two-step obligation.
   - If a scheduled automation missed its planned run because the environment was unavailable, rerun it as soon as conditions recover.
   - Catch-up results must include planned time, actual catch-up time, delay reason, and output location.
   - When an automation pushes externally, keep a traceable Codex-side file/log and send the user-facing external summary.

## When Creating A New Workspace

Read `references/workspace-rules.md`, then generate:

- `AGENTS.md`
- `global-workbench.md`
- `compound-learning-log.md`
- `new-project-sop.md`
- `Projects/`
- `Templates/`
- `Archive/`

Adapt file names and folder names to the user's language and operating system. Do not hard-code private paths from examples.

## Guardrails

- Do not store secrets, access tokens, API keys, cookies, or recovery codes in project logs or skill files.
- Ask the user to personally confirm account login, QR-code approval, payment, deletion, irreversible authorization, or unclear-risk actions.
- Do not call a task "done" until the output exists in the project folder and any promised external delivery has been checked or its failure recorded.
- If GitHub publishing is requested but Git/GitHub tooling or authentication is unavailable, still prepare a clean repository folder and report the exact blocker.

