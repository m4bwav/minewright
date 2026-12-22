# Changelog: minewright-checks

Every change to [SKILL.md](SKILL.md) and its companions, newest first, each with the reason. Reasons cite findings in [RESEARCH.md](RESEARCH.md) (`R-`), lessons in [LEARNINGS.md](LEARNINGS.md) (`L-`), and test runs in [TESTS.md](TESTS.md) (`T-`). State in `evergreen.json`. Protocol: MAINTENANCE.md.

Entry shape: `### C-YYYYMMDD-n · date · one-line summary`, then `because:` (IDs or "user request"), `files:` (file and section), and a sentence on what changed. Cite section headings, not line numbers.

### C-20261222-1 · 2026-12-22 · What `mct upgrade` leaves alone; checked after each game release (0.2.3)
- because: R-20261222-1
- files: SKILL.md (Pitfalls), evergreen.json (tier `fast` to `moderate`, due 2027-01-20)
- The upgrade does not touch entity format versions, the ones that break components. Creator Tools releases cluster around the game's, which come every six weeks.

### C-20261218-2 · 2026-12-18 · Pins moved after a green fixture run (0.2.0)
- because: R-20261218-2; owner answer "mc-pins: test and bump if green"
- files: scripts/mw_mct.py (MCT_PKG), SKILL.md (Creator Tools, Pitfalls), evals fixture
- Default BDS 1.26.71.1, Creator Tools 0.23.1, fixtures and example on @minecraft/server 2.12.0.

### C-20261218-1 · 2026-12-18 · Point to mct upgrade for version findings
- because: R-20261218-1
- files: SKILL.md (bullet on Mojang's debug-addon skill), RESEARCH.md
- One sentence offering Creator Tools' `mct upgrade` when the findings are old format or module versions.

### C-20261027-4 · 2026-10-27 · outcome-1 rewritten as a run-the-checks case
- because: T-20261027-3, L-006
- files: evals/evals.json (outcome-1), scripts/mw_check.py (docstring lists every skipped folder)
- The old pure question passed without the skill and never pulled it in; the case now asks for a check of the fixture without npm install, with trace evidence of mw_check.py and the skip-is-not-a-pass regex. Re-run owed. The docstring named three of the seven skipped folders (wiki verification note).

### C-20261027-3 · 2026-10-27 · Description: skipped-checks phrasing; outcome-1 regex accepts "n't"
- because: T-20261027-2, L-006
- files: SKILL.md (description), evals/evals.json (outcome-1 regex, baselines)
- Adds 'checks were skipped, is it verified' to the trigger phrases (941 characters). outcome-1's regex now reads `skip.{0,80}(not|n't).{0,20}pass` (harness fix). The case still failed (T-20261027-3).

### C-20261027-2 · 2026-10-27 · mct runs on the packs only, through npx if asked; components check
- because: L-001 to L-005, R-20261027-5, R-20261027-6
- files: scripts/mw_check.py, scripts/mw_mct.py (new), SKILL.md description, Steps 1 and 2, Pitfalls; tests/test_scripts.py
- --mct now finds mct in node_modules or PATH, --mct-npx runs it through npx -y, --mct-bin names it; it validates a packs-only copy and files known false positives as noise. A new components check fails minecraft:pushable at entity format_version 1.26.10 and later.

### C-20261027-1 · 2026-10-27 · Created as an evergreen unit
- because: user request
- files: SKILL.md, RESEARCH.md, LEARNINGS.md, evergreen.json (skills: also TESTS.md and evals/evals.json)
- Initial version. Tier `moderate`, interval 30d. See R-20261027-1 for the research basis; the first test run, for a skill, is logged in TESTS.md.
