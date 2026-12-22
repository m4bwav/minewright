# Research: minewright-checks

Findings that back [SKILL.md](SKILL.md). Changes they caused are logged in [CHANGELOG.md](CHANGELOG.md); procedural lessons live in [LEARNINGS.md](LEARNINGS.md); test runs and their evidence in [TESTS.md](TESTS.md); schedule and state in `evergreen.json`. Protocol: MAINTENANCE.md.

Topic: Checking a Bedrock add-on without the game: JSON, manifests, identifiers, TypeScript, ESLint, Creator Tools validate, unit tests in one JSON report. Tier and dates are in `evergreen.json`.

## Current understanding

- No single official checker covers a whole Bedrock add-on project with TypeScript. Mojang's Creator Tools (`@minecraft/creator-tools`, pinned at 0.23.1, CLI `mct`) validates packs: `mct validate -i <folder> --json --force -o <temp>`; without `-o` it writes reports into `out/` in the current folder, and without `--force` it returns cached results (from Mojang's own debug-addon skill).
- The silent failures players see are invisible entities (no client entity or a missing geometry), missing textures, raw names like `item.foo:bar`, and Content Log errors (Mojang's debug-addon skill lists the same).
- JSON schemas: Blockception/Minecraft-bedrock-json-schemas (release v1.21.73-0, still maintained), and `Mojang/bedrock-samples` carries schemas under `metadata/json_schemas/` (for example `server/entity/1.26.50/PhysicsComponentDefinition.json`), which the 2026-10-27 tooling report missed.
- mw_check.py (this skill) passed json, manifest and identifiers on the fixture and failed all three on a broken copy (2026-10-27, Windows, Python 3.14).
- A static pass does not prove the scripts load: a module version the server lacks only shows on BDS (minewright-server).

## Open questions

- Resolved 2026-10-27 (R-20261027-5): `mct validate` exits 4 with errors and 0 without; run on a project folder it reports dev files as errors, so mw_check.py validates a packs-only copy.
- Which other mct findings are noise? Three are known (uv_anim, client entity FORMATVER, UNLINK in UI).
- Should the identifiers check validate against bedrock-samples' JSON schemas (format versions per file type)?
- Should items, blocks and animations get the same reference checks as entities?

## Search plan

Four tracks; every refresh runs at least one query on each, scoped to the time since the last refresh.

Subject:

- Mojang's `plugins/minecraft/skills/debug-addon/SKILL.md` in Mojang/minecraft-creator-tools (what Mojang thinks breaks)
- `Mojang/bedrock-samples` `metadata/json_schemas/` (format versions per file type)

Tooling:

- npm `@minecraft/creator-tools` latest and its CHANGELOG (validator rules, CLI flags)
- `gh release list -R Blockception/Minecraft-bedrock-json-schemas -L 3`; Blockception/minecraft-bedrock-language-server
- `path:SKILL.md "behavior pack" validate` on GitHub; `https://skills.sh/api/search?q=bedrock`

Practice:

- `"mct validate" OR "creator tools" ci github actions <year>`; Bedrock OSS wiki troubleshooting pages

Testing:

- this repository's `tests/test_scripts.py` (fixture pass, broken copy fail); Creator Tools' own test content in `samplecontent/`

Best sources: Mojang's repositories and npm. Noisy: forum threads quoting old format versions.

## Findings log

Newest first. One entry per material finding. `Track` is subject, tooling, practice, or testing.

### R-20261222-1 · 2026-12-22 · `mct upgrade` and `mct validate` on a 1.26.70 copy of the example
- Summary: `mct upgrade` 0.23.1 raises manifests, script modules, item and block formats, functions and command blocks, not entity `format_version`s. On the upgraded copy `mw_check.py --mct-npx` found no error; FORMATVER now asks client entities for 1.26.70 and still lands in `noise`, ENTITYTYPE recommends 1.26.70 for the behavior entity. Nothing new since 12-21 in the other tracks.
- Track: tooling, testing
- Sources: local runs 2026-12-22; https://github.com/Mojang/minecraft-creator-tools/releases/tag/v0.22.0
- Magnitude: 0.1
- Applied: C-20261222-1

### R-20261221-1 · 2026-12-21 · Quiet: 0.23.1 still latest, 0.20.1 is a backport
- Summary: Creator Tools `latest` is still 0.23.1, the pinned version. 0.20.1 (2026-12-19) is a maintenance release on the npm tag `release-0.20.x`: it removes a false CDWORLDDATA101 error and a hang when validating worlds with an unreadable level.dat. mw_check.py passes only packs to mct, so neither case arises. Blockception schemas: still v1.21.73-0. `@minecraft/server` 2.12.0 still stable. The volatile claim named 0.20.0 after the pin moved on 12-18; corrected. Practice: nothing dated on mct in CI. Testing: nothing new.
- Track: tooling, subject, practice, testing
- Sources: https://github.com/Mojang/minecraft-creator-tools/releases/tag/v0.20.1, https://registry.npmjs.org/@minecraft/creator-tools, https://github.com/Blockception/Minecraft-bedrock-json-schemas/releases
- Magnitude: 0.05
- Applied: Current understanding and volatile claim (version only)

### R-20261218-2 · 2026-12-18 · Verified: BDS 1.26.71.1, @minecraft/server 2.12.0, Creator Tools 0.23.1
- Summary: On Windows, `bds_run.py tests/fixtures/addon --version 1.26.71.1 --download` with the fixture on `@minecraft/server` 2.12.0 started in 5.3 s and `scriptevent fixture:selftest` returned PASS; the example (given-jar, rebuilt on 2.12.0) passed all 11 `[MWTEST]` markers with no script errors. `mw_check.py examples/given-jar --mct-npx` on `@minecraft/creator-tools@0.23.1` exited 0 with 0 errors; the COMJSON uv_anim false positive of 0.20.0 is gone, FORMATVER and UNLINK noise remain. Pins moved: BDS default 1.26.71.1, mct 0.23.1, fixtures and example 2.12.0.
- Sources: local runs 2026-12-18 (this entry); https://www.minecraft.net/en-us/download/server/bedrock

### R-20261218-1 · 2026-12-18 · Tooling: Creator Tools 0.22 and 0.23 (mct upgrade, grouped commands only, validate output split)
- Summary: @minecraft/creator-tools 0.22.0 (2026-12-04) adds `mct upgrade` and the `upgrade-content` skill (raises engine, format and script module versions on a copy, with a report), groups `mct validate` findings by file and severity, sends errors to stderr and warnings to stdout (`--json` unchanged), and matches forbidden files on whole path segments as warnings; new agent skills `add-script`, `override-vanilla`, `particles`, `preview-content`. 0.23.0 to 0.23.1 (2026-12-07 to 12-09) remove the one-word render and export commands, require a passcode for MCP over HTTP, and cut false results for subpacks and script-used textures. mw_check.py reads `--json` from stdout plus stderr, so it is unaffected; the `--mct-npx` pin stays at 0.20.0 until a run on 0.23.1 is checked (fewer false results may shrink the noise list). Blockception schemas: no release since 2025-05. Practice: nothing new. Testing: nothing new.
- Track: tooling, subject
- Sources: https://github.com/Mojang/minecraft-creator-tools/pull/168, https://github.com/Mojang/minecraft-creator-tools/pull/169, https://www.npmjs.com/package/@minecraft/creator-tools
- Magnitude: 0.3
- Applied: C-20261218-1

### R-20261115-1 · 2026-11-15 · Quiet
- Summary: @minecraft/creator-tools 0.21.0 still latest (seen 2026-11-08 in minewright-project); Blockception schemas latest release still v1.21.73-0. Practice, testing: nothing new.
- Track: tooling. Sources: https://registry.npmjs.org/@minecraft/creator-tools, https://github.com/Blockception/Minecraft-bedrock-json-schemas/releases
- magnitude 0.1 · applied: none

### R-20261027-6 · 2026-10-27 · Testing: mw_check.py on the example add-on and the new checks
- summary: `python skills/minewright-checks/scripts/mw_check.py examples/given-jar --mct-npx` (after npm ci): json, manifest, identifiers, components, typescript, lint, mct and test all pass (8 pass, 0 fail, 0 skip); mct via npx in about 20 s with 3 noise entries. tests/test_scripts.py covers the components check (fixture entity raised to 1.26.50 fails with the pushable_by_entity fix named) and the mct check against a fake mct (packs-only staging, noise, caution, error fails).
- track: testing
- sources: local run 2026-10-27; tests/test_scripts.py in this repository (checked 2026-10-27)
- magnitude: 0.4 (recommendation changed)
- applied: C-20261027-2

### R-20261027-5 · 2026-10-27 · Tooling: Creator Tools 0.20.0 on a real add-on
- summary: `npx -y @minecraft/creator-tools@0.20.0 validate -i examples/given-jar --json --force -o <temp>` exited 4 with 14 errors, all about non-pack files (PRJINT extraneous files, UNKJSON for art workflow JSON). On a temporary behavior_packs/ + resource_packs/ copy of the same packs it exited 0: 0 errors, 1 warning (COMJSON uv_anim missing on the render controller, a false positive), 2 recommendations (FORMATVER client entity 1.10.0 vs 1.26.50; UNLINK vanilla texture in hud_screen.json). JSON goes to stdout after a banner line. Applied: mw_check.py stages the packs, adds --mct-npx and --mct-bin, files known noise; SKILL.md Step 1 and Pitfalls.
- track: tooling
- sources: https://registry.npmjs.org/@minecraft/creator-tools/latest, local run 2026-10-27 (checked 2026-10-27)
- magnitude: 0.4 (recommendation changed)
- applied: C-20261027-2

### R-20261027-4 · 2026-10-27 · Testing: mw_check.py proven on a fixture and a broken copy
- summary: On tests/fixtures/addon json, manifest and identifiers pass (Node checks skip: no package.json). A copy with a malformed JSON file, a reused module UUID, a deleted texture and a wrong geometry id fails json, manifest and identifiers with those errors named. Practice track: nothing dated found.
- track: testing
- sources: local run 2026-10-27; tests/test_scripts.py in this repository (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1

### R-20261027-3 · 2026-10-27 · Tooling: JSON schemas exist in two places
- summary: Blockception's schemas (release v1.21.73-0, 2025-05-05, commits continuing) and bedrock-samples' `metadata/json_schemas/` (found by GitHub code search for `has_collision`). Not used by mw_check.py yet; carried as an open question.
- track: tooling
- sources: https://github.com/Blockception/Minecraft-bedrock-json-schemas, https://github.com/Mojang/bedrock-samples/tree/main/metadata/json_schemas (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1

### R-20261027-2 · 2026-10-27 · Subject: what breaks silently in a Bedrock add-on
- summary: Invisible entities, missing textures, raw localisation keys and Content Log errors are the symptoms Mojang's own skill targets. Applied as the identifiers check and the Pitfalls section.
- track: subject
- sources: https://github.com/Mojang/minecraft-creator-tools/tree/main/plugins/minecraft/skills (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1

### R-20261027-1 · 2026-10-27 · Tooling: Creator Tools validate flags and pitfalls
- summary: Mojang's debug-addon skill runs `npx -y @minecraft/creator-tools@latest validate -i <folder> --json --force` with report files sent to a temp folder, because the CLI writes `out/` into the current folder and caches results. mw_check.py's `--mct` uses the same flags with `--no-install` so nothing is downloaded.
- track: tooling
- sources: https://github.com/Mojang/minecraft-creator-tools/tree/main/plugins/minecraft/skills/debug-addon, https://registry.npmjs.org/@minecraft/creator-tools/latest (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1
