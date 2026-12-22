# Changelog: minewright-project

Every change to [SKILL.md](SKILL.md) and its companions, newest first, each with the reason. Reasons cite findings in [RESEARCH.md](RESEARCH.md) (`R-`), lessons in [LEARNINGS.md](LEARNINGS.md) (`L-`), and test runs in [TESTS.md](TESTS.md) (`T-`). State in `evergreen.json`. Protocol: MAINTENANCE.md.

Entry shape: `### C-YYYYMMDD-n · date · one-line summary`, then `because:` (IDs or "user request"), `files:` (file and section), and a sentence on what changed. Cite section headings, not line numbers.

### C-20261222-2 · 2026-12-22 · Checked after each game release
- because: R-20261222-1 (stable releases on 2026-09-15, 10-27 and 12-08, six weeks apart)
- files: evergreen.json (tier `fast` to `moderate`, due 2027-01-20), RESEARCH.md (Search plan)
- Six of the nine checks between 2026-10-27 and 12-18 found almost nothing: they fell between two game releases.

### C-20261222-1 · 2026-12-22 · Lowest module version that works, ESLint 10, `mct upgrade` (0.2.3)
- because: R-20261222-1, R-20261222-2, R-20261222-3
- files: SKILL.md (Steps 2 and 3), references/versions-and-formats.md (three sections), examples/given-jar (package.json, lock file)
- The skill said to name the newest module versions and that ESLint 10 breaks the lint plugin. Naming the newest shuts out players who have not updated, and the example had run on ESLint 10 since October.

### C-20261218-2 · 2026-12-18 · Pins moved after a green fixture run (0.2.0)
- because: R-20261218-2; owner answer "mc-pins: test and bump if green"
- files: SKILL.md (module versions)
- Default BDS 1.26.71.1, Creator Tools 0.23.1, fixtures and example on @minecraft/server 2.12.0.

### C-20261218-1 · 2026-12-18 · Pins raised to 1.26.70 (server 2.12.0, server-ui 2.4.0)
- because: R-20261218-1
- files: SKILL.md (manifest example, version notes, npm install line, Windows install), references/versions-and-formats.md (npm table)
Manifest example, min_engine_version, npm install line and reference table moved to 1.26.70; MCPE-227874 noted as fixed in 1.26.70.

### C-20261205-2 · 2026-12-05 · Budget counts only read text (0.1.4)
- because: user request (yellow size rows came from scripts and content that never enter the model's context)
- files: scripts/budget.py
- The size budget counts only what an agent reads. The installed-folder KB row is now "readable markdown in skills/, KB" (.md and .txt under skills/, evals and fixtures excluded; green 250, yellow 400, 199 KB today). Raw installed size, tracked repository size and the largest file under skills/, and the example add-ons are info rows: printed, never yellow, red only past an accident ceiling (installed 5 MB, repository 20 MB, any file under skills/ 1 MB). No skill content changed.

### C-20261205-1 · 2026-12-05 · Maintenance line no longer lists this skill as its own sibling (0.1.3)
because: size budget review (SKILL.md 2,502 tokens against 2,500 green)
files: SKILL.md (Maintenance). Now 2,497 tokens. The installed skills folder (270 KB against 256 green) stays yellow: the rest is the evergreen companions and eval files the checks require.

### C-20261103-1 · 2026-11-03 · min_engine_version 1.26.60
because: user request; Mojang/bedrock-samples behavior_pack manifest now uses [1, 26, 60] (follow-up to R-20261103-1)
files: SKILL.md (Step 2 manifest example and its notes)
The manifest example and the version note now say [1, 26, 60]. Examples and fixtures stay at 1.26.50, which still loads.

### C-20261029-1 · 2026-10-29 · Step 6: publish on CurseForge
- because: user request; L-010, R-20261029-1
- files: SKILL.md Step 6 (new); references/publishing.md (new); examples/given-jar/scripts/listing.py (new)
- Adds the CurseForge posting process proven with given.jar 0.1.1, the listing stager script, and the upload workaround for inputs created on click.

### C-20261027-4 · 2026-10-27 · Packaging names pack.py
- because: wiki verification run 2026-10-27 (ai-docs note)
- files: SKILL.md Step 5 (packaging)
- The packaging step named scripts/pack.mjs; the example ships scripts/pack.py. Both are named now.

### C-20261027-3 · 2026-10-27 · Description: Bedrock only, not Java
- because: T-20261027-2, L-009
- files: SKILL.md (description), evals/evals.json (baselines)
- The description ends "Bedrock only, not Java (Paper, Spigot, Fabric)" and is trimmed elsewhere to stay at 935 characters (esbuild/core-build-tasks, GDK folder, mobile). It passes decoy-2 when descriptions are listed; on this machine the skill is listed by name only (T-20261027-3).

### C-20261027-2 · 2026-10-27 · Entity format versions, pinned dev dependencies, test/ layout, LAN
- because: L-001 to L-008, R-20261027-5, R-20261027-6, R-20261027-7
- files: SKILL.md Steps 1 to 5; references/versions-and-formats.md (new)
- Adds the pushable rule and the advice not to raise format versions on Creator Tools' word, the dev dependency pins, the esbuild wildcard and tsconfig for type stripping, test/ instead of tests/, and LAN joining.

### C-20261027-1 · 2026-10-27 · Created as an evergreen unit
- because: user request
- files: SKILL.md, RESEARCH.md, LEARNINGS.md, evergreen.json (skills: also TESTS.md and evals/evals.json)
- Initial version. Tier `fast`, interval 14d. See R-20261027-1 for the research basis; the first test run, for a skill, is logged in TESTS.md.
