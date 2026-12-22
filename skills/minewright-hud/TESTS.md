# Tests: minewright-hud

Test runs for [SKILL.md](SKILL.md). Cases live in `evals/evals.json`. A failure that taught something is a lesson in [LEARNINGS.md](LEARNINGS.md); a fix it caused is logged in [CHANGELOG.md](CHANGELOG.md) with `because: T-...`; research it triggered is in [RESEARCH.md](RESEARCH.md); counts and the failing list are in `evergreen.json` under `tests`. Rules: MAINTENANCE.md (testing section) and the plugin's `protocol/TESTING.md`.

A test passes on evidence (a tool call in the trace, a file, a marker, a log line), never on the transcript's claim that something was done.

Entry shape: `### T-YYYYMMDD-n · date · harness · env · passed/total`, then one line per failing case (`id · kind · class · what the evidence showed`), then `led to:` (L-, C-, R- ids or none). Newest first. Budget 150 lines; archive older runs to `TESTS-ARCHIVE.md`.

## Runs

### T-20261221-1 · 2026-12-21 · `evergreen.py worth --ab` (headless `claude -p`, fresh temp folder per run, Sonnet 5.5) and `trigger-probe` · Windows 11, Claude Code · 21/21 after the fix
- First run, old description: outcome-live-form 0/3 with the skill installed and 0/3 without (class undertrigger). The skill never loaded, and every reply said an open form cannot be changed.
- After C-20261221-2: outcome-live-form 3/3 and outcome-1 3/3, the skill loaded in all six runs. outcome-1 without the skill: 2/3.
- Trigger probe with the new description: trigger-1, trigger-2 and trigger-3 fired 3/3 each; decoy-1 and decoy-2 fired 0/3.
- not covered: action-1 was not re-run; the form code was graded by its text, not run in the game.
- caveat: the no-skill arm still loads the user-level instructions of the machine, so a baseline here is not perfectly clean.
- led to: C-20261221-2

### T-20261027-2 · 2026-10-27 · claude -p headless (Claude Code 2.1.281, stream-json, bypassPermissions), one run per case, trigger results via headless main loop · Windows dev machine, about 154 skills installed (116 listed name-only) · 6/6
- trigger-1, trigger-2, decoy-1, decoy-2, outcome-1 pass. action-1 pass after a harness fix: the run appended the countdown (setActionBar and setTitle, vanilla only) to behavior_pack/scripts/main.js with a Bash heredoc, not Write/Edit, so the evidence now accepts Bash|PowerShell and names the file content as the side effect.
- Listing note: with about 154 skills installed, Claude Code lists most of them by name only (4 of the 5 minewright skills, all but minewright-server); trigger cases ran against that real listing.
- Baselines (skills disabled, one run each): action-1 pass (setActionBar/setTitle countdown unaided), outcome-1 pass (forms take over the screen). Both redundant on one run: the suite cannot tell this skill from the base model; sharpen action-1 (a hud_screen.json change with the vanilla fallback) before calling it a retirement candidate.
- led to: L-006, C-20261027-3

### T-20261027-1 · 2026-10-27 · not yet run · skill · 0/0
- Suite scaffolded; no run recorded. Write the cases in `evals/evals.json` (at least two trigger prompts, two decoys, one action case with evidence, one outcome case), run the baseline without the skill, then run with it (`evergreen-test`).
- led to: none
