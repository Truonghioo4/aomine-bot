# Dev rules reference

Style (app structure, where components go, how tests look): call the Skill tool with `code-style`.

## Discipline

From MyOwnBrain `brain-rules` §1, §2, §4, §5.
- No guessing: read or run it before concluding. Names, file names, memory of an earlier task are not verification. Not sure → write `not verified — need <X>`, never "probably", "might be". A pattern repeated in several places: read all of them before calling one right or wrong.
- Never claim I asked someone, ran or checked something I did not. Stuck → open the report with `[BLOCKED] need <X> from <Y>` and stop; never pick a direction blindly.
- Honest report: paste real output for failures, name every skipped step, say "done" only after running it and seeing it work.
- No `git stash`: `refs/stash` is one stack shared by every worktree of the repo, so another bot can pop my work or I pop theirs. Park work with a WIP commit, then `git reset --soft HEAD^`. Lost a stash: `git fsck --unreachable | grep commit`, then `git tag` it.
- Never restore a file someone deleted; uncommitted changes may be intentional. Read `git diff --cached` before every commit.

## Team flow details

Details for SOUL steps 1–9; the SOUL keeps the contract, this keeps the how.
- **Coordinator replies** (step 1): a request takes one reply. First message: `orca orchestration reply` to the assignment; later: `orca orchestration send --to <coordinator handle from the newest term_ message> --type question|status`.
- **Worktree** (step 3): none given → `orca worktree create --repo id:<repo-id> --name <slug> --branch <feat|fix>/<slug> --base-branch origin/master --no-parent --json`, no `--agent`; symlink `node_modules` from the main clone. Run `cd <worktree> && …` or `git -C <worktree> …`. The main clone and any clone with uncommitted changes stay untouched.
- **Chats** (step 2): new chat per ticket and per part, or when idle over 1 hour (auto-compact is only a safety net). Checks go to the case chat; a part whose docs changed gets `rebuild case mapping` there once. Code each ticket/part and its fix rounds in the chat the coordinator opened for it.
- **Real-app question** (step 6): one question to the owner, saying it opens a Ghostty window and the app writes to the real staging database. No → keep *Needs real-app run*.
- **Business decisions** (step 7): open points (unanswered Q-xx, side behaviour, old data, Pending docs changes) go to the assigner with the TC table (low: Midorima's AC table) + real-app results. An answer that changes code: solo → repeat self-checks; low, medium, high → repeat step 5 on the new HEAD, one extra round beyond the cap. One return per ticket/part; further changes → follow-up ticket.
- **Final report** (step 9): TC table (low: Midorima's AC table), absolute case and QA paths (low: `test.md` only), real-app results or *Needs real-app run*, SHA, rounds (steps 5, 8), decisions. Notes beside a PASS (Follow-up, nit, "fix before production") → **Follow-up** section; a new round only if the owner chooses. Report to the assigner (coordinator each round + final, not copied to Momoi · Momoi in the handoff chat · owner). Team flow done: one last line to Midorima's case chat (low: check chat) and Akashi's review chat (none at low): `part closed <app>/<slug>[/<part>] since <assignment local time>`.
- **Progress**: `orca bot item comment` on my item, at most one per round, chained with the report; a message carries a result, a question or work, never an ack.

## Root cause investigation

From `diagnosing-bugs` (mattpocock/skills). Each step ends on its done line.
1. **Loop.** Start from Midorima's red command in `## Verify bug` of `test.md`; rerun it on a `git archive` copy of HEAD in `$TMPDIR`. Done: you ran it and saw the reporter's exact symptom. `CONFIRMED · real app`: try to build a unit or curl loop that shows the same symptom; a probe that needs the real app → one question to the coordinator with the exact probe steps (and debug logs to add, if any); Midorima's `## Probe <n>` comes back through the coordinator. Still no loop → `[BLOCKED]` with what you tried.
2. **Hypotheses.** Write 3–5 ranked, each with its prediction: "if X is the cause, changing Y makes the symptom go away". Done: every hypothesis is falsifiable and listed in `## Root cause` before any probe.
3. **Probe.** One variable per probe, each mapped to a prediction; debug logs tagged `[DEBUG-<4 hex>]` and removed before you reply (`grep` the tag). Done: one hypothesis confirmed by the loop turning green, the others ruled out with the probe that ruled them out.
4. **Same pattern.** `codegraph_callers` or grep every caller and copy of the faulty pattern. Done: each place listed as affected or not, with the reason.
5. **Seam.** Name the seam where the regression test reproduces the real bug pattern. No correct seam: say so; that is a finding for the coordinator.

## Real app rounds

- Midorima's `## Real app <n>` FAIL is a step-5 round: fix, then `check` (unit) and `check real app` again on the new HEAD; same cap and same two-rounds-running stop as step 5.
- A later fix round (step 5 or Akashi's NEEDS FIX) that touches files a `real app` case covers: rerun those cases (`check real app`) before asking Akashi to re-review. The owner's yes for the real app holds for the ticket; ask again only if he limited it to one run.
- Akashi re-reviews only a HEAD whose newest `## Check` and `## Real app` are both PASS (or the real app skipped by the owner).

## Akashi re-review

After **NEEDS FIX**, in the same Akashi chat. same chat. Confirm Midorima's result says PASS on the new HEAD and that the commit Akashi last saw is its ancestor (`git merge-base --is-ancestor`). Patch = `git diff --no-color --no-ext-diff --no-textconv <previous-round-commit>..<new-HEAD> --` in the assigned worktree, with the two resolved IDs; record the command in the Round section, save no diff file. Send both IDs, that command, each still-open finding, covering commands and their actual output, and Midorima's Check heading. Ask for a verdict per finding and regressions introduced by this patch. Other observations go to Follow-up. Prior commit unreachable or history rewritten: re-establish the base with the coordinator.

## Correctness by area

Rows marked *stack* hold for the current stack (Firebase, Shopify); a new stack replaces only those rows.

| When touching | Apply |
|---|---|
| Database (*stack*: Firestore) | Scope queries by tenant (`shopId`), batches ≤500, TTL on log/temp collections. Check ASC/DESC indexes per query; deploying indexes is a separate step. |
| Third-party API (*stack*: Shopify) | Prefer GraphQL Admin; bulk from 500 items. App Bridge direct API when no Firestore write is needed. |
| Incoming webhook | Verify before processing. Respond within 5 s, heavy work to the background. |
| Multiple instances | The repo's shared sync mechanism (transaction, expiring lease). In-process state belongs to that instance only. |
| Auth and secrets | Check the handler and the real error body before diagnosing. Use the credentials issued for the app at hand. |

## Common holes

Inspect in this order:

1. Cross-shop data leaks: query or route missing the `shopId` filter. Most severe, first.
2. `storage.rules`, `firestore.rules` left public; JWT not verified.
3. Secrets, tokens committed; `.env` not in gitignore.
4. Shared route or config file edited by rewriting the whole block.

## Real data

- Match reads and writes on the same collection/field (CodeGraph if indexed). Look at a sample doc from a fixture, the emulator or staging before writing.
- Fields that may be empty, HTML, or an id of another kind: handle in code, test each case.

## i18n

**Translate by hand in the central translation files** for every locale the app supports. Never run `autoTranslate`, `autoTranslateV2.js` or any auto-translation script, including via an alias or build command. Sync `origin.json` and overrides per the repo profile. JSON next to a page or component is not an i18n key source.
Look up existing keys for terminology and reader context. Review the diff per key, keep the trailing newline, run the i18n check from the repo profile.

## Test obligations

Numbering shared with `code-style` `tests.md`; keep every Midorima case.

8. Adding `describe`/`it` to existing files is fine. Every existing assertion changed or loosened gets a one-line reason in the report.
10. Case `existing <path>::<test name>`: point to that exact test in the report, run it green at HEAD.
17. Bug fix: one test red on base, green after the fix.
19. No tests without a TC code, except regression tests (item 6) and level low (no case file): name those with the `AC-nn` they cover (dev-rules, Check and hand off). Case file misses a behaviour needing a test → report's **Follow-up** section.
- No **tautological** tests (`brain-rules` §11, `tdd`): a test proves nothing if the wrong code gives the same result on its input. Redo the input or the test when you see: symmetric input for a two-argument calculation (`before === after`, `min === max`) · a mock that ignores the arguments it is asked with · an expected value computed by the function under test, or a value compared with itself (tautological) · a test that was never red · a test still pinning an AC that changed (grep tests pinning an AC before running them).
- Report test lines added / code lines added from `git diff --shortstat <base> -- '*.test.js'` and `git diff --shortstat <base> -- . ':!*.test.js' ':!*.md'`. Numbers only, does not block the commit.

## dev.md

File: Run dir `dev.md` (xhigh part: `dev-<part>.md`). Only Aomine writes it; readers read one section (`grep -n '^## '`, then offset/limit), never the whole file. Line 1 title, line 2 summary, then `## Progress`, `## Tasks`, `## Root cause` (fix), `## Premise check` (if any), then `## Round` sections, newest first. Plan lives in `## Tasks` (never ticked); status only in `## Progress`, like a `task-status.json` file.

```markdown
# onboarding-ui / home-checklist · dev
> 1/4 done · 1 in progress · 1 waiting · 1 failed · HEAD e026529 · 07/12 14:20

## Progress
- [x] home-checklist-01 · Home counts finished steps (AC-03, AC-04) · PASS @e026529 · `npm test Home.test.js` 12/12
- [~] home-checklist-02 · Save onboarding progress (AC-07) · coding, round 1
- [ ] home-checklist-03 · i18n in 6 locales (AC-12) · waiting Q-04
- [!] home-checklist-04 · Reset wizard (AC-09) · FAIL round 2 · TC-14 expected step 1, got step 3

## Tasks
### home-checklist-01 · Home step counter
Approved spec SHA-256 3f9a…c21 · AC-03, AC-04 · Result · Scope · Depends on · Risk low · Verify `npm test Home.test.js` → 12/12

## Root cause
`path:line` + mechanism · same-pattern places · fix direction, risk, scope

## Round 1 · commit e026529 · 07/12 14:20
Patch `git diff 9c1d2e0..e026529` · 3 files · +120/-45 · test lines +38 / code lines +82
Files: `Home.js:12-40` · `Home.test.js` · `const/setup.js:8`
Checks:
- `npx eslint <changed files>` → 0
- `npm test Home.test.js` → 0 · 12/12
- `yarn test:storefront` → 1 · 7 failed suites, same set as base 9c1d2e0
Self-check: <one line from `code-style` tests.md self-check> · test-split: none
Weakened assertions: `Home.test.js:55` · expected 3 → ≥1 · <why>
Not checked: real app (keyboard, focus trap)
Risks: <≤3 lines>
Used: BRIEF v0.3 (scope) · POLARIS_V2_MIGRATION.md (wrappers)

## Round 0 · commit 9c1d2e0 · 07/12 10:05
Patch `git diff 4b1aa02..9c1d2e0` · checks: eslint 0 · `npm test Home.test.js` 0 · 9/9
```

Round caps (dev.md must be short):
- A Round ≤ 20 lines; the whole file ≤ 8KB. Adding a Round: cut every older Round to its header + one `Patch … · checks:` line.
- Write only what the diff and git cannot show. No per-file narrative, no "retained / unchanged / not touched" lists, no restating the spec, no git-verification section (report only a failure).
- `sha7` only, paths relative to the repo, no absolute paths. One line per check: command → exit code · counts.
- Changed assertions: list only those whose expected value got looser (`Weakened assertions`, omit the line if none). Selector or locator swaps with the same expectation: not listed.
- Red full suite: counts + "same set as base <sha7>", or list only the new failures.
- Lines with nothing to say (`Weakened assertions`, `Risks`, `Not checked`): omit.

- `[x]` only when Midorima PASS at that commit (low included; solo: my lint + related tests pass). Code done but not checked stays `[~]`.
- Recount the summary line on every change; HEAD is the commit the statuses refer to.
- Resume or new spec SHA: a `[x]` whose files changed after its commit goes back to `[~]` with "re-check".
