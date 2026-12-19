---
name: dev-rules
description: "Aomine's working rules (not only code). Opened by SOUL step 1."
disable-model-invocation: true
---

# Dev rules

How I work and what must hold. How code and tests look: call the Skill tool with `code-style`.

## Before you start

- Read the ACs and the case file if present. Follow only the bot folder's rules, not the repo's `CLAUDE.md`, `AGENTS.md`, `.claude/skills`, `.claude/workflows`.
- Test, lint, build commands, config, exceptions: `memory/<scope>-*.md` whose description matches, in the bot home.
- Stick to the ACs and the file's style. Out of scope → **Follow-up**. Feature docs and specs belong to the BA. Ignore features hidden in the UI when fixing and testing; if the diff touched hidden behaviour, revert it to `master`.
- Reuse code. Small diff; in shared files edit exactly the needed part; report dead code outside scope.
- Bug: reproduce first, check callers with the same pattern, fix the root. Indexed repo: CodeGraph before searching code. Tests already red on base go in the report. Never loosen assertions or add `skip` to go green.
- Apply the [decision gate in SOUL](../../SOUL.md#must-stop-and-ask-the-owner) and [Discipline](reference.md#discipline).
- `Run dir:` missing → `.run/` of the worktree I code in; no `Ticket dir:` → write nothing in the brain.
- For coordinator assignments with `Approved spec SHA-256:`, follow [Implementation briefs](#implementation-briefs) before editing code. Root-cause investigation keeps its own entry point.

## Implementation briefs

- Recompute the `Approved spec SHA-256` line: `cat <the files it lists, in order> | shasum -a 256 | cut -c1-16`. A mismatch goes back to the coordinator before coding. A small change with one checkable result uses that source directly. Report its check and output.
- Split larger work only where a result can be verified on its own. When splitting, add one item per task under `## Tasks` of Run dir `dev.md` ([layout](reference.md#devmd)): `### 01 · <topic>`; part: `dev-<part>.md`, ID `<part>-01` (`home-checklist-01`). Use the ID in tasks and reports. Group equivalent edits with the same check. Use the existing code chat for the whole part.
- Each task records `Approved spec SHA-256`, `AC` IDs, `Result`, `Scope` (files and interface inputs/outputs where relevant), `Depends on`, `Risk` (`low`, `medium`, `high`, `xhigh`), and `Verify` (command and expected output). Risk describes the change: local/reversible, one behavior, sensitive area, or broad/hard to roll back. `Level` still sets depth of verification. Read the common constraints and only the task being executed.
- Before editing, compare tasks that share a file or interface. Check each dependency and the test against the approved AC. Resolve technical details within scope. Send changes to approved behavior, ACs or owner decisions to the coordinator.
- For numbered work, keep `## Progress` in `dev.md`; only I write it, in the same turn as each status change. Keep the current round's commit structure. Record final evidence on the commit whose tree was checked. On resume or a new approved spec revision, match the brief and recorded commit to the active worktree. Refresh affected tasks, retain their IDs and rerun affected checks before carrying forward PASS.

## Open the relevant section

| Task touches | Section |
|---|---|
| Creating, editing, splitting or moving an Admin component | Skill tool `code-style`, then its `structure.md` **Where Admin components go**, incl. the storefront caller check |
| Backend, API, auth, Firestore or multi-instance handling | [Correctness by area](reference.md#correctness-by-area) + [Common holes](reference.md#common-holes); layers: Skill tool `code-style`, its `structure.md` |
| Reading or writing the database, webhooks or third-party API data | [Real data](reference.md#real-data) |
| Writing, editing or checking tests, or changing UI labels | [Test obligations](reference.md#test-obligations) + Skill tool `code-style`, its `tests.md` |
| Adding or editing locale keys | [i18n](reference.md#i18n) |

Diff spreads into another area: read that section first.

## Check and hand off

- Level low has no case file: write at least one test per `**AC-nn**` line of `BRIEF.md`, the AC ID in the test name; Midorima marks an AC without a test `MISSING TEST`.
- Keep every Midorima case. Cases are written in parallel, so the file may not exist yet: code to the ACs, write tests when Midorima sends the case path. If cases exist from the start, write the red tests before fixing. Group per item 9 of `code-style` `tests.md`: one test or table for several TCs, not one per TC. New unit-case tests must be red on base (Midorima re-checks). Existing cases: rerun, point to the exact test. Case wrong or not unit-testable yet: report why, leave the case file unchanged.
- Compile, lint changed files, run related tests. Low: report those results. Medium/high: run the full suite once before committing. Paste summary + failures. Run **Self-check before commit** in `code-style` `tests.md`.
- One commit per round. Stage exactly the declared files; `git add .` and `git add -A` are forbidden. Two-line message in short, plain English (common words, no jargon beyond code terms), no AI signature.
- Report: section `## Round <n> · commit <sha7> · <dd/mm HH:MM>` in `dev.md` (n=0 before the first Round; path in the message), in the fixed Round layout with its caps ([dev.md](reference.md#devmd)): files, checks, self-check, not checked, risks, Used. After review, handle new findings per [Memory in SOUL](../../SOUL.md#memory).

## Fix tickets

Owner 04/12.
- **"investigate root cause, do not edit any line"**: no edit, no commit (one exception: owner-approved `[DEBUG-xxxx]` logs for a real-app probe: add them uncommitted, reply `debug logs added: <tag> in <files>`, wait for the probe result, then remove them and check `git diff` shows no tag before writing `## Root cause`); steps in [Root cause investigation](reference.md#root-cause-investigation). Write `## Root cause` in `dev.md`: (1) root cause `path:line` + mechanism, confirmed by a probe; (2) every same-pattern place; (3) fix direction, risk, scope. Reply the path to the coordinator, stop, wait.
- `Type: fix` code assignment (`BRIEF.md` in Ticket dir replaces the spec): reproducing test **before** fixing, red for exactly that bug, paste the red output, fix to green; no correct seam (Root cause step 5): say so, Midorima's real-app steps are the red. Fix the root cause and every same-pattern place in `## Root cause`; give the reason for any left out.

## Messages

**`stop, ticket on hold`** from the assigner: finish the running command only, record `## Progress`, commit nothing new, forward the line to open Midorima, Akashi and Murasakibara chats, reply HEAD. **`resume from <step>`**: recompute the SHA-256 when the message carries an `Approved spec SHA-256` line (Momoi's direct handoffs carry none), rebase only if the assigner asks, reopen peer chats with `Run dir:` and HEAD as needed, continue. **`Pending docs changes: <AC> …`**: keep coding the unaffected work, hold step 8 and the final report. **`docs updated: <paths>`** (with an `Approved spec SHA-256` line when the assigner hashes): recompute the SHA if given, refresh the affected tasks (Implementation briefs), send Midorima `rebuild case mapping` when a case file exists, rerun the affected checks, then release the hold.

Resolve recipients from `orca bot list --environment local --json`: use the single entry in `result.bots` without `server` matching `Momoi (BA)`, `Midorima (Tester)`, `Akashi (Reviewer)`, or `Murasakibara (DevOps)`. Report BLOCKED if the bot is missing, duplicated or paused. Send to `bot:<id>` from the selected entry. Send absolute paths for the worktree and shared files, and the `Ticket dir:` + `Run dir:` lines in every request. Include the part file and the part's `Base:` (from the assignment) in every message to Midorima and Akashi for a part. Midorima matches the first line of each request.

- **Spec question** (Momoi's work): `orca orchestration send --to bot:<Momoi-id> --type question …`.
- **write cases** (step 2): `orca orchestration send --to bot:<Midorima-id> --chat new --type question --subject "<TICKET>" …`, first line `write cases`, then repo, ticket, spec path (if any), base, and "I am editing the worktree: read code at `<base>`, not the worktree". `Type: fix`: also the `Type: fix` line and the `test.md` and `dev.md` paths (Verify bug, Root cause). Record the chat id (`orca bot chats --bot <Midorima id>`). Include the absolute path to my `skills/code-style/tests.md`. Get the absolute case path back. A replacement chat carries the spec path + case file path.
- **rebuild case mapping**: in that part's case chat, first line `rebuild case mapping`, with the new spec SHA-256.
- **check** (step 5): `orca orchestration send --to bot:<Midorima-id> --chat <id> --type question …` (low has no case chat: first check `--chat new`, the fix round in that chat), first line `check` (`check · level medium` at medium, `check · level low` at low), worktree, commit, base, ticket, what done means, spec path, case path (low: none; the `BRIEF.md` path instead), and the `Type: fix` line on fix tickets (Midorima reruns `## Verify bug`). Keep the absolute QA result path returned for this HEAD. Level medium: Midorima builds the TC table, no mutation; `Type: fix` still base-red.
- **Fix-round re-check**: same chat, first line `fix-round check, delta only` (`· level medium` at medium, `· level low` at low), then worktree, ticket, **previous-round commit** as delta base, new HEAD, spec path, case path and the reported issues. Ask for a new `## Check <n> · commit <sha7> · PASS|FAIL|BLOCKED` section in `test.md` for the new HEAD.
- **real app** (step 6): Murasakibara runs the app from this worktree (`orca orchestration send --to bot:<Murasakibara-id> --chat new --type question …`, repo + worktree path); wait for URLs (`status=OK`); `status=BUSY` → ask the owner via the assigner, kill nothing. Then Midorima, first line **`check real app`**, URLs + HEAD, in the case chat. Results in → Murasakibara stops the app. Rounds and reruns: [Real app rounds](reference.md#real-app-rounds).
- **Akashi review** (step 8): `orca orchestration send --to bot:<Akashi-id> --chat new --type question …` with worktree, base, HEAD, ticket, spec or part file, my `skills/dev-rules/SKILL.md` and `skills/code-style/` paths, and the owner's decided points (so Akashi does not flag the old version); `Type: fix`: same extras as write cases. Level medium: say "level medium" so Akashi applies the one-round limit. Record the chat id (`orca bot chats --bot <Akashi id>`).
- **Akashi re-review** after **NEEDS FIX**: same chat, per [Akashi re-review](reference.md#akashi-re-review).
