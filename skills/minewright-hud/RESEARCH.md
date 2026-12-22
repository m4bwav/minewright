# Research: minewright-hud

Findings that back [SKILL.md](SKILL.md). Changes they caused are logged in [CHANGELOG.md](CHANGELOG.md); procedural lessons live in [LEARNINGS.md](LEARNINGS.md); test runs and their evidence in [TESTS.md](TESTS.md); schedule and state in `evergreen.json`. Protocol: MAINTENANCE.md.

Topic: Bedrock HUD and UI for add-ons: JSON UI hud_screen, Ore UI risk, title and actionbar patterns, animations, item textures, server-ui forms, vanilla fallback. Tier and dates are in `evergreen.json`.

## Current understanding

- `hud_screen.json` is still JSON UI in Mojang's samples (commit for v1.26.60.5, 2026-10-28; the hotbar was restructured there, R-20261030-1), so resource packs can still change the HUD today.
- wiki.bedrock.dev (community) warns JSON UI is being deprecated for Ore UI, which packs cannot modify, and that JSON UI add-ons will eventually break. No Mojang statement or timeline was found. Feedback-site threads (user posts) say the hotbar selector moved to Ore UI. Emojis are not supported on Ore UI screens.
- Patterns: Preserve Title Texts (hidden `data_control`, `#hud_title_text_string`, `binding_condition: "visibility_changed"`); string to number with `0 + #str`; `anim_type` offset, alpha and size with from, to, duration, easing, play_event, end_event, as used in Mojang's `ui_common.json` and the HUD's own item-name popup.
- No JSON UI control renders an item by id; the hotbar uses a hard-coded `custom` renderer. Custom glyph sheets (`font/glyph_E0.png` to `glyph_F8.png`, 16 by 16 cells) are documented only by the community wiki, as not officially supported.
- Script API display: `ScreenDisplay` has `setTitle`, `updateSubtitle`, `setActionBar`, `setHudVisibility`, `hideAllExcept`, `resetHudElementsVisibility` (stable page, checked 2026-10-27); `TitleDisplayOptions` in ticks; `HudElement` stable since 1.11.0.
- `@minecraft/server-ui` has only forms, dialogs rather than a HUD: the static `ActionFormData`, `MessageFormData`, `ModalFormData`, and the data-driven `CustomForm` and `MessageBox` with typed observables, stable since 2.1.0 (R-20261221-1). Stable version 2.4.0 on npm (2026-12-08).

- Item texture paths must come from `item_texture.json`, whose keys often differ from item ids; compass and clock are animated atlases (R-20261027-6). Bedrock Dedicated Server cannot exercise any HUD or resource-pack work (R-20261027-7).

## Open questions

- Which HUD screens has Ore UI taken over as of each release? Needs a check of `hud_screen.json` in each bedrock-samples release.
- Does an `image` control with a bound texture path to `textures/items/<name>` work for every vanilla item (block items, flattened names)? Untested in game.
- Is there a Microsoft Learn page for custom fonts? The guessed slug returned 404.
- Do the example's `title_frame` replace, factory-child animation and blank-texture trick work in the game? Built, not yet seen (L-002, L-004).

## Search plan

Four tracks; every refresh runs at least one query on each, scoped to the time since the last refresh.

Subject:

- `gh api repos/Mojang/bedrock-samples/commits?path=resource_pack/ui/hud_screen.json` (is the HUD still JSON UI, what changed)
- wiki.bedrock.dev JSON UI pages (intro, preserve title texts, type conversion); feedback.minecraft.net `ore ui` threads, newest first
- Learn `scriptapi/minecraft/server/screendisplay` and the server-ui module page; diff `https://unpkg.com/@minecraft/server-ui@<version>/index.d.ts` between stable versions (npm types show new classes the docs mention late)
- Official forum: https://feedback.minecraft.net changelog articles refuse automated fetches (403 on 2026-12-21); reach them through a search

Tooling:

- `path:SKILL.md "json ui"` on GitHub; Blockception language server (JSON UI support)
- Creator Tools changelog for a JSON UI editor or validator

Practice:

- `"json ui" "ore ui" <year>` (creators' migration reports); Bedrock OSS Discord highlights

Testing:

- in-game check with the resource pack off and on, at small and large GUI scale; screenshots compared by hand (no headless HUD renderer exists for Bedrock)

Best sources: Mojang/bedrock-samples, wiki.bedrock.dev, Microsoft Learn. Noisy: UI pack showcases without source.

## Findings log

Newest first. One entry per material finding. `Track` is subject, tooling, practice, or testing.

### R-20261222-1 · 2026-12-22 · Quiet; HUD facts move with the game release
- Summary: One day after the last pass nothing moved: `@minecraft/server-ui` 2.4.0 is still stable, bedrock-samples has no commit since v1.26.70.3 (2026-12-08), bedrock-wiki none since 12-13. `resource_pack/ui/hud_screen.json` is byte-identical in v1.26.60.5 and v1.26.70.3 (same blob), so an override written for one fits the other. Stable releases came on 2026-09-15, 10-27 and 12-08, so the next check belongs to the day after the next one, expected around 2027-01-19. Tooling, practice and testing: nothing new.
- Track: subject, tooling, practice, testing
- Sources: https://registry.npmjs.org/@minecraft/server-ui, https://github.com/Mojang/bedrock-samples/commits/main, https://github.com/Bedrock-OSS/bedrock-wiki/commits/main
- Magnitude: 0.05
- Applied: C-20261222-1

### R-20261221-1 · 2026-12-21 · Subject: data-driven forms are stable and Step 5 did not name them
- Summary: The stable types of `@minecraft/server-ui` export `CustomForm`, `MessageBox` and `ObservableString`, `ObservableNumber`, `ObservableBoolean`, `ObservableUIRawMessage` in 2.1.0, 2.2.0, 2.3.0 and 2.4.0; Step 5 listed only the three static forms. A form whose content changes while open no longer needs closing and reopening. They are still dialogs, so the "not a HUD" rule holds. 2.4.0 (2026-12-08) adds `multiButtonRow`, `ButtonData`, `MessageBoxOptions` and `button3WithOptions`. Learn's guide (updated 2026-05-05) mixes a plain `Observable` import with the typed classes; no stable version checked exports `Observable`. Read from the types, not run on a server.
- Track: subject
- Sources: https://unpkg.com/@minecraft/server-ui@2.4.0/index.d.ts, https://unpkg.com/@minecraft/server-ui@2.3.0/index.d.ts, https://learn.microsoft.com/en-us/minecraft/creator/documents/scripting/intro-to-ddui
- Magnitude: 0.4
- Applied: C-20261221-1

### R-20261221-2 · 2026-12-21 · HUD layer quiet
- Summary: `hud_screen.json` last changed in v1.26.60.5 (2026-10-28); bedrock-samples latest stable is still v1.26.70.3 and the newest preview v1.27.0.22. `ScreenDisplay` and `HudElement` are identical in the `@minecraft/server` 2.11.0 and 2.12.0 types. No Ore UI statement about the HUD found. Tooling: two community skills cover the NetEase edition's JSON UI (xiaobo121388/netease_mc-ui-skill, GitHub-Zero123/mcdk-assistant), a different UI scripting layer, so not used. Practice: nothing dated after 12-18. Testing: nothing new. The Mojang changelog page refused the fetch (403).
- Track: subject, tooling, practice, testing
- Sources: https://github.com/Mojang/bedrock-samples/commits/main/resource_pack/ui/hud_screen.json, https://registry.npmjs.org/@minecraft/server
- Magnitude: 0
- Applied: none

### R-20261218-1 · 2026-12-18 · Quiet: hud_screen.json unchanged in 1.26.70
- Summary: 1.26.70 stable (bedrock-samples v1.26.70.3, 12-08) and 1.27.0 preview.22; resource_pack/ui/hud_screen.json last changed in v1.26.60.5, so the JSON UI HUD notes hold. No Ore UI announcement found for 1.26.70. Tooling: nothing new. Practice: not searched. Testing: nothing new.
- Track: subject · Sources: https://github.com/Mojang/bedrock-samples/commits/main/resource_pack/ui/hud_screen.json · Magnitude: 0.05 · Applied: none

### R-20261120-1 · 2026-11-20 · Quiet (thin pass)
- Summary: new Bedrock preview 1.26.70.26 (npm @minecraft/server rc 2.12.0-rc.1.26.70-preview.26) and a 1.26.66 beta tag; no HUD-relevant change found. hud_screen.json commits and server-ui not checked this pass; tooling, practice, testing not searched (unknown, not quiet).
- Track: subject · Sources: https://registry.npmjs.org/@minecraft/server · Magnitude: 0.05 · Applied: none

### R-20261115-1 · 2026-11-15 · Quiet
- Summary: hud_screen.json last touched 2026-10-28 (the 1.26.60.5 sync, still JSON UI); server-ui latest 2.3.0, rc 2.4.0-rc and beta 2.5.0-beta on 1.26.70-preview.24. Tooling, practice, testing: nothing new.
- Track: subject. Sources: https://github.com/Mojang/bedrock-samples/commits/main/resource_pack/ui/hud_screen.json, https://registry.npmjs.org/@minecraft/server-ui
- magnitude 0.1 · applied: none

### R-20261108-1 · 2026-11-08 · Quiet
- Summary: no bedrock-samples commit since v1.26.60.5 (hud_screen.json still JSON UI); no Mojang Ore UI statement. `@minecraft/server-ui` latest 2.3.0, rc 2.4.0-rc.1.26.70-preview.23, beta now 2.4.0-beta.1.26.63-stable. Tooling, practice, testing: nothing new.
- Track: subject. Sources: https://github.com/Mojang/bedrock-samples/commits/main/resource_pack/ui/hud_screen.json, https://registry.npmjs.org/@minecraft/server-ui
- magnitude 0.1 · applied: none

### R-20261106-1 · 2026-11-06 · Quiet; sample version wording corrected
- Summary: No hud_screen.json commit since v1.26.60.5; no Ore UI statement found. Tooling, practice, testing: nothing new. The public wiki page HUD-and-UI still says 1.26.50.
- Track: subject. Sources: https://github.com/Mojang/bedrock-samples/commits/main/resource_pack/ui/hud_screen.json
- magnitude 0.15 · applied: C-20261106-1

### R-20261103-1 · 2026-11-03 · Quiet: HUD still JSON UI; server-ui 2.4.0 at rc
- Summary: no `hud_screen.json` commit in bedrock-samples since v1.26.60.5 (2026-10-28); no Mojang Ore UI statement. `@minecraft/server-ui` latest still 2.3.0, rc 2.4.0-rc.1.26.70-preview.23, beta 2.5.0 (2.4.0 likely stable with 1.26.70). Tooling: TanerTalas/codecraft, an unofficial read-only Bedrock MCP server with `validate_json` (Blockception schemas), no evidence it covers JSON UI; note only. Practice: nothing new. Testing: nothing new.
- Track: subject, tooling
- Sources: https://github.com/Mojang/bedrock-samples/commits/main/resource_pack/ui/hud_screen.json, https://registry.npmjs.org/@minecraft/server-ui, https://github.com/TanerTalas/codecraft
- Magnitude: 0.15
- applied: none (note)

### R-20261030-1 · 2026-10-30 · Subject: 1.26.60 restructured the JSON UI hotbar
- summary: bedrock-samples v1.26.60.5 (2026-10-28) still ships hud_screen.json as JSON UI, but the hotbar changed: a new `hotbar_slots_renderer` (`custom` renderer, width 0, paints the slots itself) and `hud.hotbar_grid` now sit inside a new `hotbar_grid_frame` panel, and the old `hotbar_renderer@hotbar_renderer` child was removed. Paper doll and chat panels gained `#editor_chat_layout_active` view bindings. Packs that override `hotbar_grid`, `hotbar_renderer` or the hotbar's parent controls by path need re-checking against 1.26.60. No Mojang Ore UI statement since 10-27; server-ui 2.3.0 still latest (2.4.0 beta). Tooling, practice, testing: nothing new.
- track: subject (tooling, practice, testing quiet)
- sources: https://github.com/Mojang/bedrock-samples/commits/main/resource_pack/ui/hud_screen.json (diff of the last two commits, checked 2026-10-30), https://registry.npmjs.org/@minecraft/server-ui
- magnitude: 0.4 (recommendation changed: re-check hotbar overrides)
- applied: C-20261030-1

### R-20261027-7 · 2026-10-27 · Testing: BDS gives no evidence for resource-pack work
- summary: Two BDS 1.26.60.6 runs (the fixture and the example) listed only the behavior pack in Pack Stack and never reported a resource-pack line, though both shipped one (the example with a JSON UI hud_screen.json). Applied to Step 6: HUD work is proven only in the game.
- track: testing
- sources: local bds_run.py runs 2026-10-27 (checked 2026-10-27)
- magnitude: 0.4 (recommendation changed)
- applied: C-20261027-2

### R-20261027-6 · 2026-10-27 · Subject: vanilla item texture keys and the title controls
- summary: bedrock-samples item_texture.json has keys seeds_wheat, reeds, beef_raw, totem, bucket_empty, apple_golden and diamond, array-valued keys such as bucket, and compass_item and clock_item (animated atlases). hud_screen.json defines hud_title_text and title_frame. The title_frame replace, the factory-child animation and the invisible-parent binding rule come from the example build and are not yet seen in game. Applied to Steps 3, 4 and 6.
- track: subject
- sources: https://github.com/Mojang/bedrock-samples/blob/main/resource_pack/textures/item_texture.json, https://github.com/Mojang/bedrock-samples/blob/main/resource_pack/ui/hud_screen.json (checked 2026-10-27)
- magnitude: 0.4 (recommendation changed)
- applied: C-20261027-2

### R-20261027-5 · 2026-10-27 · Tooling, practice, testing: nothing HUD-specific
- summary: No skill, MCP server or validator for JSON UI was found; Creator Tools' skills do not cover UI. No headless way to render the Bedrock HUD exists, so testing is an in-game look with the pack on and off.
- track: tooling
- sources: https://github.com/Mojang/minecraft-creator-tools/tree/main/plugins/minecraft/skills (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1

### R-20261027-4 · 2026-10-27 · Subject: Script API display and forms
- summary: ScreenDisplay methods confirmed on the stable Learn page on 2026-10-27; server-ui forms are dialogs; npm 2.3.0 versus Learn's 2.2.0, settled by BDS accepting 2.3.0. Applied to Steps 1 and 5.
- track: subject
- sources: https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server/screendisplay?view=minecraft-bedrock-stable, https://learn.microsoft.com/en-us/minecraft/creator/scriptapi/minecraft/server-ui/minecraft-server-ui?view=minecraft-bedrock-stable, https://registry.npmjs.org/-/package/@minecraft/server-ui/dist-tags (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1

### R-20261027-3 · 2026-10-27 · Subject: no item render by id; glyphs are unofficial
- summary: The JSON UI control list has no item renderer; the hotbar's renderer is hard-coded. Glyph sheets work but the wiki marks them unofficial. Applied to Step 4.
- track: subject
- sources: https://wiki.bedrock.dev/json-ui/json-ui-documentation.html, https://wiki.bedrock.dev/text/custom-emojis (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1

### R-20261027-2 · 2026-10-27 · Subject: popup-then-timer patterns
- summary: Preserve Title Texts, `0 + #str` conversion, and `anim_type` keys verified in Mojang's ui_common.json. Applied to Step 3.
- track: subject
- sources: https://wiki.bedrock.dev/json-ui/preserve-title-texts.html, https://wiki.bedrock.dev/json-ui/type-conversion.html, https://github.com/Mojang/bedrock-samples/blob/main/resource_pack/ui/ui_common.json, https://wiki.bedrock.dev/json-ui/json-ui-documentation.html (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1

### R-20261027-1 · 2026-10-27 · Subject: JSON UI still runs the HUD, with an Ore UI migration under way
- summary: hud_screen.json current in bedrock-samples (1.26.50.4); community wiki deprecation warning; feedback threads on the hotbar selector; emojis unsupported on Ore UI. Applied to Step 2's risk rule and the vanilla fallback in Step 1.
- track: subject
- sources: https://github.com/Mojang/bedrock-samples/blob/main/resource_pack/ui/hud_screen.json, https://wiki.bedrock.dev/json-ui/json-ui-intro.html, https://feedback.minecraft.net/hc/en-us/community/posts/46268079545485-Allow-resource-packs-to-customize-hotbar-selected-texture-in-Ore-UI, https://wiki.bedrock.dev/text/custom-emojis (checked 2026-10-27)
- magnitude: n/a (initial)
- applied: C-20261027-1
