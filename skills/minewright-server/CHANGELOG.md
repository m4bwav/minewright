# Changelog: minewright-server

Every change to [SKILL.md](SKILL.md) and its companions, newest first, each with the reason. Reasons cite findings in [RESEARCH.md](RESEARCH.md) (`R-`), lessons in [LEARNINGS.md](LEARNINGS.md) (`L-`), and test runs in [TESTS.md](TESTS.md) (`T-`). State in `evergreen.json`. Protocol: MAINTENANCE.md.

Entry shape: `### C-YYYYMMDD-n · date · one-line summary`, then `because:` (IDs or "user request"), `files:` (file and section), and a sentence on what changed. Cite section headings, not line numbers.

### C-20261222-1 · 2026-12-22 · The report names the module versions the server has (0.2.3)
- because: R-20261222-1
- files: scripts/bds_run.py (run_server), SKILL.md (Step 2), tests/test_scripts.py, evergreen.json (claims, due 2027-01-20)
- The skill promised the list, but the server prints it on the lines after the error, and only the first line reached `errors`.

### C-20261218-2 · 2026-12-18 · Pins moved after a green fixture run (0.2.0)
- because: R-20261218-2; owner answer "mc-pins: test and bump if green"
- files: scripts/bds_run.py (DEFAULT_VERSION), SKILL.md Step 1
- Default BDS 1.26.71.1, Creator Tools 0.23.1, fixtures and example on @minecraft/server 2.12.0.

### C-20261218-1 · 2026-12-18 · Note the current BDS build next to the verified default
- because: R-20261218-1
- files: SKILL.md (Step 1 download paragraph)
- Says the current release is 1.26.71.1 (2026-12-18) and that the default stays on the verified 1.26.60.6 until the fixture is re-run.

### C-20261027-4 · 2026-10-27 · Description: not Java Edition, in the first line
- because: T-20261027-2, T-20261027-3, L-008
- files: SKILL.md (description), evals/evals.json (baselines)
- The first sentence now reads "Test a Minecraft Bedrock add-on (not Java Edition: no Spigot or Paper) live on Bedrock Dedicated Server"; the EULA, GameTest and loopback clauses were shortened to keep it at 926 characters. A first try with the clause at the end did not pass decoy-2.

### C-20261027-3 · 2026-10-27 · Example-verified facts, --log and console commands
- because: L-004 to L-007, R-20261027-5, R-20261027-6
- files: SKILL.md Steps 2 and 3
- Step 2 explains --log and chaining custom commands from the console; Step 3 lists what the example's self-test proved, the rejected-component error shape, and what BDS cannot test.

### C-20261027-2 · 2026-10-27 · Verified run details and download agent
- because: R-20261027-3, L-001, L-002, L-003
- files: scripts/bds_run.py (download), SKILL.md Step 3, LEARNINGS.md
- The download sends a plain user agent after minecraft.net dropped the first one; Step 3 now quotes the console lines seen on a real BDS 1.26.60.6 run instead of expected ones.
### C-20261027-1 · 2026-10-27 · Created as an evergreen unit
- because: user request
- files: SKILL.md, RESEARCH.md, LEARNINGS.md, evergreen.json (skills: also TESTS.md and evals/evals.json)
- Initial version. Tier `moderate`, interval 30d. See R-20261027-1 for the research basis; the first test run, for a skill, is logged in TESTS.md.
