---
name: minewright-hud
description: "Put information on a Minecraft Bedrock player's screen from an add-on: titles, subtitles and the actionbar from the Script API (the stable, always-working layer), HUD element visibility, and resource-pack JSON UI on top (hud_screen.json, the Preserve Title Texts pattern, title-prefix markers, anim_type offset and alpha animations for a popup that slides into a timer, item textures by path) with the risks: Ore UI is replacing JSON UI, custom glyphs are unofficial, no item-render-by-id, server-ui forms are dialogs, not a HUD. Also forms and menus, including ones that change while open (CustomForm). Always ships a plain title and actionbar fallback. Use whenever the user asks for 'a timer on screen', 'show the item in the middle of the screen', 'custom HUD', 'JSON UI', 'hud_screen.json', 'animate the title', 'a menu or form', 'update a form while it is open', 'hide the hotbar', or says 'refresh minewright-hud'. Game rules are minewright-workflow; pack layout is minewright-project."
---

# Bedrock HUD and UI for add-ons

Outcome: on-screen information that works on every platform with the vanilla title and actionbar, plus (only when asked) a JSON UI layer that improves it and can break without making the game unplayable.

## Step 0: freshness (every use, one read)

Read `evergreen.json` next to this file. This skill is tier `fast`: the JSON UI to Ore UI migration moves screens without notice. If `contradiction` is set or today is on or after `next_due`, tell the user in one line, do the task with the current content, then refresh (`evergreen-refresh`). If `verify_at_use` is true, re-check `volatile_claims` first. If `tests.failing` is non-empty, say so and run `evergreen-tune` after the task.

## Step 1: the vanilla layer (always)

Stable Script API, works on every platform with no resource pack:

```ts
player.onScreenDisplay.setTitle("Find: Diamond", {
  subtitle: "30:00", fadeInDuration: 10, stayDuration: 60, fadeOutDuration: 10 }); // ticks
player.onScreenDisplay.setActionBar("Diamond  29:41");
```

- The actionbar is the persistent line above the hotbar; refresh it from the game loop (every 10 to 20 ticks) because it fades.
- `setHudVisibility` / `hideAllExcept` / `resetHudElementsVisibility` with the `HudElement` enum (stable since 1.11.0) hide or show vanilla HUD parts; always restore them when the round ends.
- Text must make sense alone: if the JSON UI layer breaks, this is what players see.

## Step 2: decide whether JSON UI is worth it

JSON UI is the resource-pack UI language. `hud_screen.json` is still JSON UI in Mojang's current samples (updated for 1.26.60), so a pack can still restyle the HUD. But:

- The community wiki warns that JSON UI is being replaced by Ore UI, which resource packs cannot modify, and that JSON UI add-ons will eventually break. Mojang has published no timeline. The hotbar selector has already moved to Ore UI (per community feedback threads). In 1.26.60 (bedrock-samples v1.26.60.5) the JSON UI hotbar was restructured: slots are painted by a new `hotbar_slots_renderer` custom control, `hotbar_grid` sits inside a new `hotbar_grid_frame`, and the old `hotbar_renderer` child is gone, so re-check any pack that overrides hotbar controls by name.
- Emojis and custom glyphs do not render on Ore UI screens.
- So: JSON UI only for polish, only on the HUD, and always over the vanilla layer of Step 1. Tell the user this risk in one line before writing it.

## Step 3: popup that drops into a timer (JSON UI)

The pattern, from wiki.bedrock.dev and Mojang's own item-name popup in `hud_screen.json`:

1. The script sends a title whose text is a marker prefix plus the texture path the image needs, and puts the readable name in the subtitle: `setTitle("gj_item:textures/items/diamond", { subtitle: "Diamond" })`. Without the JSON UI layer, players see the marker as text and the name below it, so keep the marker short.
2. In `resource_pack/ui/hud_screen.json`, a hidden `data_control` binds `#hud_title_text_string` with `binding_condition: "visibility_changed"` and keeps the last value in a `property_bag` (the "Preserve Title Texts" pattern), so the text stays after the title fades.
3. A control shows when the preserved string starts with the prefix (`(#text - 'gj_item:') = #text` is false), strips the prefix, and plays animations: `anim_type` `offset` (from centre to bottom) and `alpha`, with `duration`, `easing`, `play_event` and `end_event`, the same keys Mojang uses in `ui_common.json`.
4. For numbers, convert strings with `0 + #str` (the older `#str * 1` no longer works in some versions).
5. Modify the vanilla file with `modifications` rather than replacing `hud_screen.json` whole, so game updates touch less. To hide the vanilla title only for marker titles, `replace` the `title_frame` control (a direct child of `hud_title_text`) with one whose visibility excludes the prefix; modifications reach only direct children, not deeper controls.
6. Put the item image inside the factory-created `hud_title_text`: the factory builds a fresh control for each title, so the offset animation replays for every title without a `play_event`.
7. A control that is not visible stops its children's bindings. Keep the preserved-title `data_control` under an always-visible parent and switch the image to a transparent blank texture instead of hiding it.

Steps 5 to 7 come from building the example add-on (`examples/given-jar/resource_pack/ui/hud_screen.json`) and have not been seen in the game yet; check them there first.

References: `https://wiki.bedrock.dev/json-ui/preserve-title-texts.html`, `https://wiki.bedrock.dev/json-ui/json-ui-documentation.html`, `https://wiki.bedrock.dev/json-ui/type-conversion.html`, and the samples in `Mojang/bedrock-samples` `resource_pack/ui/`.

## Step 4: showing an item's picture

There is no JSON UI control that renders an item by id (the hotbar uses a hard-coded `custom` renderer). Options, best first:

- An `image` control whose `texture` comes from a binding, set to the vanilla texture path (for example `textures/items/diamond`), sent in the title text. Build the map from item id to path from the vanilla `resource_pack/textures/item_texture.json` in `Mojang/bedrock-samples`, never by guessing: its keys often differ from item ids (`wheat_seeds` is `seeds_wheat`, `sugar_cane` is `reeds`, `beef` is `beef_raw`, `totem_of_undying` is `totem`, `bucket` is `bucket_empty`, `golden_apple` is `apple_golden`), some keys hold an array of paths (buckets, dyes, pickaxes), and the compass and clock are animated atlases that look wrong as a still image, so leave them out. Block items need their block face texture.
- Pin the map with a unit test against a saved copy of the paths you checked (the example keeps one in `test/fixtures/vanilla-item-textures.json`).
- Custom font glyphs (`font/glyph_E1.png`, 16 by 16 cells, used as `\uE1xx` in text) render inline in titles and chat. They are unofficial (wiki: "not officially supported") and fail on Ore UI screens.
- Text only: the item's name, which always works.

## Step 5: forms and menus

`@minecraft/server-ui` shows dialogs that take over the screen and wait for an answer. Good for settings, choices and confirmations an operator opens; wrong for anything that must stay visible while playing. Stable version: see minewright-project. Two families, both stable:

- Static: `ActionFormData`, `MessageFormData`, `ModalFormData`, shown with `.show(player)`. The content is fixed until the form is reopened.
- Data-driven (DDUI, stable since 2.1.0): `new CustomForm(player, title)` and `new MessageBox(player, title)`, shown with `.show()`. Prefer these when the content must change while the form is open (a live score, a button that unlocks): pass an `ObservableString`, `ObservableNumber` or `ObservableBoolean` and call `setData()`; `clientWritable: true` lets the player's input write back. Button callbacks run at once and the form stays open, so call `close()` when it should not. `show()` resolves with `UserBusy` when another screen is open: tell the player or retry. Stop any interval that feeds an observable when `show()` settles. 2.4.0 adds `multiButtonRow` (up to three buttons) and `button3WithOptions`.
- Microsoft's DDUI guide still imports a plain `Observable` in some samples; the stable package exports only the typed classes. `https://learn.microsoft.com/en-us/minecraft/creator/documents/scripting/intro-to-ddui`

## Step 6: verify

- minewright-checks (JSON parses, including `ui/*.json`), then in the game: the vanilla layer alone (disable the resource pack), then with the JSON UI layer, at the smallest and largest GUI scale, on a phone screen if the players use one.
- Bedrock Dedicated Server cannot test any of this: it loads only the behavior pack's logic, has no client, and does not even list the resource pack in its pack stack. HUD, textures and render controllers always need a human look.
- No fast flashing: alpha animations under three cycles per second.

## Output

The vanilla display code, the JSON UI files only when asked, the risk sentence about Ore UI, and what to check in the game.

## While working: capture learnings

If the user corrects you, the same error happens twice, a workaround is found, or an environment fact is discovered, write it to `LEARNINGS.md` now (format in MAINTENANCE.md; check existing entries first). If a learning proves a claim above wrong, fix it here, log it in `CHANGELOG.md`, and set `contradiction` in `evergreen.json`.

## Maintenance

This skill is evergreen (tier `fast`; the schedule is in `evergreen.json`). Files: `evergreen.json` (state), [RESEARCH.md](RESEARCH.md) (findings and search plan), [CHANGELOG.md](CHANGELOG.md) (every change, with reasons), [LEARNINGS.md](LEARNINGS.md) (lessons), [TESTS.md](TESTS.md) and `evals/evals.json` (the cases that prove it and the runs). Protocol: MAINTENANCE.md (pointer to the installed evergreen plugin). Refresh with `evergreen-refresh`; test with `evergreen-test`; fix a failure with `evergreen-tune`. Sibling skills in this suite: minewright-checks, minewright-hud, minewright-project, minewright-server, minewright-workflow.
