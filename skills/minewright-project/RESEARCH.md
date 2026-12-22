# Research: minewright-project

Findings that back [SKILL.md](SKILL.md). Changes they caused are logged in [CHANGELOG.md](CHANGELOG.md); procedural lessons live in [LEARNINGS.md](LEARNINGS.md); test runs and their evidence in [TESTS.md](TESTS.md); schedule and state in `evergreen.json`. Protocol: MAINTENANCE.md.

Topic: Bedrock add-on project layout: BP and RP manifests, UUIDs, module dependencies, TypeScript build with esbuild, .mcaddon packaging, install per platform. Tier and dates are in `evergreen.json`.

## Current understanding

- Versions on 2026-12-22: game 1.26.70 (servers 1.26.71.1), `@minecraft/server` 2.12.0, `@minecraft/server-ui` 2.4.0, `@minecraft/vanilla-data` 1.26.70. Release candidates 2.13.0 and 2.5.0 are built on 1.27.0 previews. Stable modules ship with the game, every six weeks since August.
- A pack that names an older stable module version loads on a newer game; one that names a newer version does not (R-20261222-1).
- `Mojang/bedrock-samples` main: `format_version` 2, `min_engine_version` `[1, 26, 70]` since v1.26.70.3 (2026-12-08).
- Build: `@minecraft/core-build-tasks` 5.7.1; the `ts-starter` sample in `microsoft/minecraft-scripting-samples` has caret ranges `^2.0.0`. `eslint-plugin-minecraft-linting` 2.0.13 has one rule, which runs under ESLint 9 and 10. TypeScript 7 waits for `typescript-eslint` (R-20261222-2).
- Creator Tools 0.23.1: `mct upgrade` moves an add-on to a newer game on a copy (R-20261222-3).
- Windows GDK path `%appdata%\Minecraft Bedrock\users\shared\games\com.mojang`, Preview under `Minecraft Bedrock Preview`; the UWP LocalState path is legacy. MCPE-227874 (import fails while the game runs) is resolved, fixed in 1.26.70.
- Consoles: Microsoft's install tutorial gives no local import for consoles, only "activate on Windows, upload to a Realm". Experimental Script APIs do not run on Realms.
- Pack size: Creator Tools validation warns above about 100 MB (mobile and Realms uploads).
- Entity components depend on `format_version`: `minecraft:pushable` is rejected from 1.26.10 (R-20261027-5). Vanilla resource files stay at 1.8.0 to 1.10.0.

## Open questions

- Android 12+ scoped storage claim comes from the community wiki only; a Microsoft source would be better.
- Does base Realms (not Plus) accept an uploaded world with add-ons baked in? No source found either way.
- Exact Learn URL of the Creator Tools pack-size rule (the guessed one returned 404).
- Which other components were renamed between 1.21 and 1.26.50 entity format versions? Only `pushable` is known so far.

## Search plan

Four tracks; every refresh runs at least one query on each, scoped to the time since the last refresh. Best done the day after a game release: they came on 2026-09-15, 10-27 and 12-08, so the next is expected around 2027-01-19.

Subject:

- npm dist-tags and publish dates for `@minecraft/server`, `@minecraft/server-ui`, `@minecraft/vanilla-data`
- the server build: `https://net-secondary.web.minecraft-services.net/api/v1.0/download/links` (the download page itself often times out)
- `Mojang/bedrock-samples` `behavior_pack/manifest.json` on `main` (format_version, min_engine_version)
- `https://mojira.dev/MCPE-227874` (import bug status); Learn `gdkpcprojectfolder` and `gettingstarted`

Tooling:

- npm `@minecraft/core-build-tasks`, `eslint-plugin-minecraft-linting`, `@minecraft/creator-tools` latest; `microsoft/minecraft-scripting-samples` ts-starter `package.json`
- `path:SKILL.md "mcaddon"` on GitHub; skills.sh search `minecraft`

Practice:

- `"mcaddon" esbuild OR "core-build-tasks" <year>` on GitHub and blogs; Bedrock OSS wiki project-setup page history

Testing:

- this repository's `tests/test_scripts.py`; `mct validate` rule list changes in Creator Tools releases
- the example's `package.json` against npm: does `typescript-eslint`'s peer range reach TypeScript 7 yet?

Best sources: npm registry, Mojang GitHub, Microsoft Learn, mojira.dev for bugs. Noisy: download sites that rehost `.mcaddon` files.

## Findings log

Newest first. One entry per material finding. `Track` is subject, tooling, practice, or testing.

### R-20261222-1 · 2026-12-22 · Older module versions load, newer ones do not; one release every six weeks
- Summary: On server 1.26.71.1 the fixture passed its self-test with `@minecraft/server` 2.12.0, 2.11.0, 2.0.0 and 1.15.0 and with `server-ui` 2.3.0 and 2.0.0; 2.13.0 and 9.9.9 gave `requested invalid version` and a list (0.1.0, 1.19.0, 2.12.0, 2.13.0-beta, 3.0.0-alpha). npm publish dates and release-candidate names tie 2.9.0 to game 1.26.40 (08-04), 2.10.0 to 1.26.50 (09-15), 2.11.0 to 1.26.60 (10-27) and 2.12.0 to 1.26.70 (12-08). Quiet: npm `latest` unchanged since 12-08, bedrock-samples no commit since v1.26.70.3, MCPE-227874 Resolved/Fixed, the two Learn install pages unchanged (updated 2025-11-11 and 2026-01-28), bedrock-wiki nothing since 12-13.
- Track: subject, practice · Sources: local runs 2026-12-22; https://registry.npmjs.org/@minecraft/server, https://registry.npmjs.org/@minecraft/server-ui, https://net-secondary.web.minecraft-services.net/api/v1.0/download/links, https://mojira.dev/MCPE-227874, https://learn.microsoft.com/en-us/minecraft/creator/documents/gdkpcprojectfolder, https://learn.microsoft.com/en-us/minecraft/creator/documents/gettingstarted · Magnitude: 0.4 · Applied: C-20261222-1, C-20261222-2

### R-20261222-2 · 2026-12-22 · ESLint 10 works with the Minecraft lint plugin; TypeScript 7 still does not install
- Summary: Corrects R-20261027-6. The example installed, type-checked, linted, passed 42 unit tests and built with ESLint 10.17.0 and TypeScript 6.0.3, and again with 5.9.3; the plugin's rule reported a planted `runCommand('summon cow 0 0 0')` both times. With TypeScript 7.1.2 `npm install` stops at `typescript-eslint` 8.77.0's peer range `>=4.8.4 <6.1.0`. The example's lock file held `cross-spawn` 7.0.6 (three advisories for Windows, one critical), `minimatch` and `semver` with moderate ones; `npm audit fix` leaves none.
- Track: tooling, testing · Sources: local runs 2026-12-22; https://registry.npmjs.org/typescript-eslint, https://github.com/advisories/GHSA-ghv9-86vm-4v8m · Magnitude: 0.4 · Applied: C-20261222-1

### R-20261222-3 · 2026-12-22 · `mct upgrade` tried on the example
- Summary: Creator Tools 0.23.1 raised a copy of the example from 1.26.50 to 1.26.70 in seconds: `min_engine_version`, both pack versions and the dependency between them; 2 of 64 files changed. Its areas are manifests, scripts, item and block format versions, functions and structures, so entity `format_version`s stay. The copy passed mw_check.py with Creator Tools and all 11 self-test markers on server 1.26.71.1.
- Track: tooling · Sources: local runs 2026-12-22; https://github.com/Mojang/minecraft-creator-tools/releases/tag/v0.22.0 · Magnitude: 0.3 · Applied: C-20261222-1

### R-20261218-2 · 2026-12-18 · Verified: BDS 1.26.71.1, @minecraft/server 2.12.0, Creator Tools 0.23.1
- Summary: On Windows, `bds_run.py tests/fixtures/addon --version 1.26.71.1 --download` with the fixture on `@minecraft/server` 2.12.0 started in 5.3 s and `scriptevent fixture:selftest` returned PASS; the example (given-jar, rebuilt on 2.12.0) passed all 11 `[MWTEST]` markers with no script errors. `mw_check.py examples/given-jar --mct-npx` on `@minecraft/creator-tools@0.23.1` exited 0 with 0 errors; the COMJSON uv_anim false positive of 0.20.0 is gone, FORMATVER and UNLINK noise remain. Pins moved: BDS default 1.26.71.1, mct 0.23.1, fixtures and example 2.12.0.
- Sources: local runs 2026-12-18 (this entry); https://www.minecraft.net/en-us/download/server/bedrock

### R-20261218-1 · 2026-12-18 · 1.26.70 stable: server 2.12.0, server-ui 2.4.0; MCPE-227874 fixed
- Summary: npm latest is now @minecraft/server 2.12.0, server-ui 2.4.0, vanilla-data 1.26.70 (bedrock-samples tag v1.26.70.3, 2026-12-08; its behavior manifest uses min_engine_version [1,26,70]). rc/beta moved to 2.13.0 / 2.5.0 on 1.27.0 preview.22. MCPE-227874 resolved Fixed. creator-tools 0.23.1 (was 0.21.0); core-build-tasks 5.7.1 unchanged. Not verified against a 1.26.70 BDS module-version error list; repo fixtures and examples still pin 2.11.0 (they still load on 1.26.70). Practice, testing: not searched.
- Track: subject, tooling · Sources: https://registry.npmjs.org/@minecraft/server, https://registry.npmjs.org/@minecraft/server-ui, https://github.com/Mojang/bedrock-samples/releases, https://mojira.dev/MCPE-227874 · Magnitude: 0.5 · Applied: C-20261218-1

### R-20261120-1 · 2026-11-20 · Quiet: pins hold; preview 1.26.70.26
- Summary: @minecraft/server latest still 2.11.0; rc now 2.12.0-rc.1.26.70-preview.26 (was preview.24), beta 2.12.0-beta.1.26.66-stable (a 1.26.66 hotfix line). MCPE-227874 still Open (fix version 26.70.20 Preview), unchanged since 10-13. server-ui, vanilla-data, creator-tools, core-build-tasks not checked; tooling, practice, testing not searched this pass. Next time fetch feedback.minecraft.net's Preview section directly (search does not index new preview notes yet).
- Track: subject · Sources: https://registry.npmjs.org/@minecraft/server, https://mojira.dev/MCPE-227874 · Magnitude: 0.1 · Applied: none

### R-20261115-1 · 2026-11-15 · Quiet: pins hold
- Summary: server 2.11.0 and server-ui 2.3.0 still latest; rc 2.12.0/2.4.0 and beta 2.13.0/2.5.0 now on 1.26.70-preview.24; core-build-tasks 5.7.1, creator-tools 0.21.0 unchanged. Practice, testing: nothing new. decoy-2 cleared as environment-dependent (TESTS.md).
- Track: subject, tooling. Sources: https://registry.npmjs.org/@minecraft/server, https://registry.npmjs.org/@minecraft/core-build-tasks
- magnitude 0.1 · applied: none

### R-20261108-1 · 2026-11-08 · Quiet: pins hold; Creator Tools 0.21.0
- Summary: npm server 2.11.0 and server-ui 2.3.0 still latest (rc 2.12.0/2.4.0 for 1.26.70-preview.23); beta tag moved to 1.26.63-stable (hotfix line 1.26.61 to 1.26.63, 2026-10-29 to 11-06); vanilla-data 1.26.60; samples manifest min_engine [1, 26, 60], no commit since v1.26.60.5. MCPE-227874 still Open. core-build-tasks 5.7.1 and linting plugin 2.0.13 unchanged; @minecraft/creator-tools 0.21.0 released 2026-11-06 with empty release notes (no claim in SKILL.md depends on it). Practice, testing: nothing new. decoy-2 still failing (listing budget), not re-run (no paid evals).
- Track: subject, tooling. Sources: https://registry.npmjs.org/@minecraft/server, https://registry.npmjs.org/@minecraft/creator-tools, https://github.com/Mojang/minecraft-creator-tools/releases/tag/v0.21.0, https://mojira.dev/MCPE-227874, https://github.com/Mojang/bedrock-samples/commits/main
- magnitude 0.1 · applied: none

### R-20261106-1 · 2026-11-06 · Quiet: pins hold
- Summary: npm server 2.11.0 and server-ui 2.3.0 latest, rc 2.12.0/2.4.0; samples min_engine [1, 26, 60]; MCPE-227874 Open with fix version 26.70.20 Preview; preview 26.70.23 (mcpedl only), stable 1.26.70 not seen. Corrected RESEARCH's stale [1, 26, 50] line. core-build-tasks, linting plugin and creator-tools not checked.
- Track: subject. Sources: https://registry.npmjs.org/@minecraft/server, https://mojira.dev/MCPE-227874
- magnitude 0.15 · applied: none

### R-20261103-1 · 2026-11-03 · Quiet: pins hold; 2.12.0/2.4.0 in rc for 1.26.70
- Summary: npm latest unchanged (`@minecraft/server` 2.11.0, `server-ui` 2.3.0, `core-build-tasks` 5.7.1); rc tags server 2.12.0-rc.1.26.70-preview.23, server-ui 2.4.0-rc. bedrock-protocol-docs tagged v1.26.60 on 2026-10-27, so the skill's 1.26.50 min_engine_version is one release behind but valid. The failing trigger decoy (T-20261027-3 decoy-2, Paper plugin prompt) is a listing-budget issue with ~154 skills, not a version change. Tooling, practice, testing: nothing new.
- Track: subject, testing
- Sources: https://registry.npmjs.org/@minecraft/server, https://github.com/Mojang/bedrock-protocol-docs/releases/tag/v1.26.60
- Magnitude: 0.2
- applied: none (note)

### R-20261030-1 · 2026-10-30 · Quiet: samples manifest moved to [1, 26, 60]
- summary: bedrock-samples v1.26.60.5 (2026-10-28) raised `min_engine_version` in behavior_pack/manifest.json to [1, 26, 60]; the skill's [1, 26, 50] stays valid (a lower floor loads on more clients). npm: @minecraft/server 2.11.0 and server-ui 2.3.0 still latest (betas 2.12.0-beta / 2.4.0-beta for 1.26.61); core-build-tasks 5.7.1, eslint-plugin-minecraft-linting 2.0.13, creator-tools 0.20.0 unchanged. MCPE-227874 still Confirmed. Tooling, practice, testing: nothing new. Known failing case decoy-2 (listing budget) unchanged; not touched.
- track: subject (tooling, practice, testing quiet)
- sources: https://github.com/Mojang/bedrock-samples/blob/main/behavior_pack/manifest.json, https://registry.npmjs.org/@minecraft/server, https://mojira.dev/MCPE-227874 (checked 2026-10-30)
- magnitude: 0.15
- applied: none (RESEARCH.md only)

### R-20261027-7 · 2026-10-27 · Testing: the example add-on's npm scripts
- summary: In examples/given-jar with Node 24.18 and npm 11.16: npm ci (117 packages; allow-scripts warning for esbuild, build unaffected), typecheck pass, lint pass, node --test test/*.test.ts 40 of 40 pass, esbuild bundle 47.1 KB, pack wrote dist/given-jar-0.1.0.mcaddon (19 files, 388 KB). Confirms the Step 3 scripts and the --external:@minecraft/* wildcard.
- track: testing
- sources: local run 2026-10-27; examples/given-jar/package.json in this repository (checked 2026-10-27)
- magnitude: 0.4 (recommendation changed)
- applied: C-20261027-2

### R-20261027-6 · 2026-10-27 · Tooling: dev dependency set that installs and lints together
- summary: npm on 2026-10-27: typescript latest 7.0.2, eslint latest 10.13.0; typescript-eslint 8.72.1 peer typescript `>=4.8.4 <6.1.0`; eslint-plugin-minecraft-linting 2.0.13 depends on eslint ^9.17.0 and typescript ^5.6.0. The example pins typescript 5.9.3, eslint 9.39.5, typescript-eslint 8.72.1, esbuild 0.28.2, @types/node 24.19.2. Applied to Step 3 and the versions reference.
- track: tooling
- sources: https://registry.npmjs.org/typescript, https://registry.npmjs.org/typescript-eslint/8.72.1, https://registry.npmjs.org/eslint-plugin-minecraft-linting/2.0.13 (checked 2026-10-27)
- magnitude: 0.4 (recommendation changed)
- applied: C-20261027-2

### R-20261027-5 · 2026-10-27 · Subject: minecraft:pushable is rejected from entity format_version 1.26.10
- summary: BDS 1.26.60.6 refused the fixture entity with minecraft:pushable at format_version 1.26.10 and 1.26.50 (`[ERROR] [Actor] ... minecraft:pushable: this component was found in the input, but is not present in the Schema`, whole entity not loaded) and loaded it at 1.26.0 and with pushable_by_entity/pushable_by_block at 1.26.50. The vanilla cow behavior entity is at 1.26.10 with the new components; vanilla resource files are at 1.10.0 (cow client entity; zombie 1.26.0) and 1.8.0 (cow render controller, animation, geometry). Applied to Step 2 and references/versions-and-formats.md.
- track: subject
- sources: https://github.com/Mojang/bedrock-samples/blob/main/behavior_pack/entities/cow.json, https://github.com/Mojang/bedrock-samples/blob/main/resource_pack/entity/cow.entity.json, https://github.com/Mojang/bedrock-samples/blob/main/resource_pack/render_controllers/cow.render_controllers.json, local bds_run.py runs 2026-10-27 (checked 2026-10-27)
- magnitude: 0.4 (recommendation changed)
- applied: C-20261027-2

### R-20261027-4 · 2026-10-27 · Practice and testing: a quiet pass
- summary: No dated practitioner write-up on agent-built Bedrock projects found. Testing for this skill is structural: minewright-checks validates the manifests it produces, and minewright-server loads them on BDS.
- track: testing
- sources: local run 2026-10-27; tests/test_scripts.py in this repository (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1

### R-20261027-3 · 2026-10-27 · Tooling: official build tasks, the TS starter and Creator Tools
- summary: `@minecraft/core-build-tasks` 5.7.1 (2026-10-15) from Mojang/minecraft-scripting-libraries; `eslint-plugin-minecraft-linting` 2.0.13; ts-starter in microsoft/minecraft-scripting-samples pins `^5.5.0` build tasks and `^2.0.0` modules; Creator Tools 0.20.0 (`mct create`, `add`, `deploy`, Node 22+). Applied to Step 3 as the official alternative to a plain esbuild bundle.
- track: tooling
- sources: https://github.com/Mojang/minecraft-scripting-libraries, https://github.com/microsoft/minecraft-scripting-samples/tree/main/ts-starter, https://github.com/Mojang/minecraft-creator-tools (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1

### R-20261029-1 · 2026-10-29 · Subject: CurseForge author flow for Bedrock add-ons
- Source: https://authors.curseforge.com (create form, Files and Media tabs), observed while posting project 1773067 on 2026-10-29.
- Finding: Create has four tabs (game, general, description, license). Bedrock files accept .mcpack and .mcaddon only; the game-version list topped out at 26.50 while the game was 1.26.60; adding a file queues the project for moderation with no separate submit; the project stays hidden until approved.
- Magnitude: new

### R-20261027-2 · 2026-10-27 · Subject: install paths and the import-while-running bug
- summary: GDK path and legacy UWP path from the Learn project-folder page; iOS, Android and console steps from the getting-started tutorial (console tab: Realm upload only); MCPE-227874 confirmed and open in stable. Applied to Step 5.
- track: subject
- sources: https://learn.microsoft.com/en-us/minecraft/creator/documents/gdkpcprojectfolder, https://learn.microsoft.com/en-us/minecraft/creator/documents/gettingstarted, https://mojira.dev/MCPE-227874, https://learn.microsoft.com/en-us/minecraft/creator/documents/bedrockserver/scripting (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1

### R-20261027-1 · 2026-10-27 · Subject: module and engine versions
- summary: npm: `@minecraft/server` latest 2.11.0, `@minecraft/server-ui` latest 2.3.0, `@minecraft/vanilla-data` 1.26.60. Learn's server-ui module page says 2.2.0 (lag). bedrock-samples main manifest: format_version 2, min_engine_version [1, 26, 50]. BDS 1.26.60.6's own error message lists the versions it accepts (2.11.0 and 2.3.0 among them). Applied to Step 2 and Step 3.
- track: subject
- sources: https://registry.npmjs.org/-/package/@minecraft/server/dist-tags, https://registry.npmjs.org/-/package/@minecraft/server-ui/dist-tags, https://github.com/Mojang/bedrock-samples/blob/main/behavior_pack/manifest.json, https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server-ui/minecraft-server-ui?view=minecraft-bedrock-stable (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1
