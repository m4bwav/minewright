# Handoff

<!-- Keep under 50 lines. Replace, never append. Written at the end of a work session so the next one starts without re-deriving state. -->

## Current state
- 0.2.3 (2026-12-22): all five skills refreshed for game 1.26.70. New facts: a pack may name an older stable module version, so name the lowest that works; ESLint 10 works with the Minecraft lint plugin, TypeScript 7 does not install yet; `mct upgrade` moves an add-on to a newer game on a copy. `bds_run.py` reports the module versions a server has.
- Refresh rhythm: Mojang released on 2026-09-15, 10-27 and 12-08, six weeks apart. All five skills are due on 2027-01-20, the day after the next expected release.
- The example (`examples/given-jar`, pack version 0.1.1) is on CurseForge, project 1773067: https://www.curseforge.com/minecraft-bedrock/addons/the-given-given-jar. Process: skills/minewright-project/references/publishing.md; stage files with examples/given-jar/scripts/listing.py; page text in examples/given-jar/listing/LISTING.md.
- The example's development packages are set to versions at least a week old, with no known advisory (`npm audit`: 0). Its game content is unchanged, so the pack version is too.
- Checks: 42 unit tests, 11 self-test markers on server 1.26.71.1, `python tests/test_scripts.py` (19). CI's Python 3.9 leg runs on ubuntu-24.04 (ubuntu-latest has no 3.9).
- Art is reproducible: `python scripts/bloodshot.py` paints onto the 0.1.0 pictures in `art/base/`, then `python scripts/make_textures.py`.
- Wiki: how it was made is in [notes/2026-10-27-github-wiki.md](notes/2026-10-27-github-wiki.md). Quoted outputs there are from 0.1.0; version facts were corrected for 0.2.3.
- Decisions: [namespace and public layout](decisions/2026-10-27-given-jar-example-namespace-and-public-layout.md), [stable APIs and the BDS self-test](decisions/2026-10-27-stable-apis-only-bds-scriptevent-self-test-instead-of-gamete.md).

## Owed
- The Dependabot pull request for TypeScript 7 (#17) fails until `typescript-eslint` widens its peer range (`<6.1.0` in 8.77.0). Leave it open; it shows when that changes.
- Dependabot alerts are switched off for this repository, so advisories in the example's lock file show up only through `npm audit`.
- MCPEDL as a second home only if the owner wants it. New CurseForge files go through moderation (publishing.md).
- Known: eye_red's pupil sits about (66,69) of 128, so the iris cube crop is a few pixels off on the hunt eye (ART.md).
- Clean baselines: with the skills linked into the user's skills folder, the no-skill arm still finds them (checks LEARNINGS 2026-10-30); a clean one needs `claude plugin eval` (WSL2 for Bash cases) or the links removed for the run.
- Creator Tools only via npx; Linux BDS and Realms untested.

## Next single action
Nothing owed until the next game release. After it: refresh the five skills, starting with minewright-project's version table, then `bds_run.py`'s default version.
