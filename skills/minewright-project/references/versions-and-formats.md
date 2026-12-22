# Versions and formats that work together (checked 2026-12-22)

Read this when creating `package.json`, raising a `format_version`, or when a lint, build or entity breaks after an update. Every line was verified on the date given in [RESEARCH.md](../RESEARCH.md); re-check before relying on it.

## Script modules and game versions

A stable module version comes out on the day of the game release that carries it (npm publish dates):

| Game | Released | `@minecraft/server` | `@minecraft/server-ui` |
|---|---|---|---|
| 1.26.70 | 2026-12-08 | 2.12.0 | 2.4.0 |
| 1.26.60 | 2026-10-27 | 2.11.0 | 2.3.0 |
| 1.26.50 | 2026-09-15 | 2.10.0 | 2.2.0 |
| 1.26.40 | 2026-08-04 | 2.9.0 | 2.1.0 |

The last three came six weeks apart, so expect the next around 2027-01-19.

Older versions load on a newer game. On Bedrock Dedicated Server 1.26.71.1 a small pack passed its self-test with `@minecraft/server` 2.12.0, 2.11.0, 2.0.0 and 1.15.0, and with `server-ui` 2.3.0 and 2.0.0. Asked for 2.13.0, the server stopped the pack's scripts:

```
[... ERROR] [Scripting] Plugin [<pack>] - module [<pack> - 1.0.0] requested invalid version [2.13.0] of [@minecraft/server].

Available versions:
0.1.0
1.19.0
2.12.0
2.13.0-beta
3.0.0-alpha
```

That list names only the newest version of each major line; the older ones work without being on it. For `server-ui` it reads 0.1.0, 1.3.0, 2.4.0, 2.5.0-beta, 3.0.0-alpha.

## npm dev dependencies (Node 24)

The [example add-on's package.json](https://github.com/m4bwav/minewright/blob/main/examples/given-jar/package.json) holds a set that CI installs, type-checks, lints, tests and builds on every change. Copy from there; the table says why each pin is what it is.

| Package | Pin | Why this one |
|---|---|---|
| `@minecraft/server` | 2.12.0 | must equal the manifest's module version |
| `@minecraft/vanilla-data` | 1.26.70 | ids for the current game |
| `typescript` | 6.0.3 | npm `latest` is 7.1.2, which npm refuses next to `typescript-eslint` (peer range `>=4.8.4 <6.1.0`, also in 8.77.0); 5.9.3 works too |
| `eslint`, `@eslint/js` | 10.17.0, 10.0.1 | the Minecraft lint plugin installs an ESLint 9 of its own, but its rule runs under 10: `runCommand('summon cow')` is reported |
| `typescript-eslint` | 8.75.0 | flat config with type-aware rules |
| `eslint-plugin-minecraft-linting` | 2.0.13 | Script API rules from Mojang |
| `esbuild` | 0.28.2 | bundles `src/main.ts`; `--external:@minecraft/*` works |
| `@types/node` | 26.6.12 | `node:test` types for the unit tests |

To take updates without packages that came out this week: `npm install -E -D --before=<date a week ago> <packages>`, then `npm audit fix --before=<same date>`.

npm 11 prints an `allow-scripts` warning for esbuild's install script; esbuild works without it through its optional platform package, so nothing needs approving.

Node 24.18 runs `node --test test/*.test.ts` with no flag (type stripping). Use `.ts` extensions in relative imports, and keep the code erasable: no `enum`, no constructor parameter properties, no `namespace`.

## Entity component names move with format_version

A behavior-pack entity is parsed against the schema of its `format_version`. A component the schema no longer knows makes the whole entity fail to load, and the game itself shows nothing.

| Component | Accepted up to | From | Use instead |
|---|---|---|---|
| `minecraft:pushable` | 1.26.0 | 1.26.10 | `minecraft:pushable_by_entity: {}` and `minecraft:pushable_by_block: {}` (presence components); to make an entity not pushable, leave both out |

Bedrock Dedicated Server 1.26.60.6 logs it as:

```
[... ERROR] [Actor] <world> | actor_definitions | <pack> | <id> | minecraft:entity | ERROR: Entity '<id>' failed to load from JSON: parse errors occurred:  -> components -> minecraft:pushable: this component was found in the input, but is not present in the Schema
```

Rules:

- Copy components from a `Mojang/bedrock-samples` entity whose `format_version` matches yours (the vanilla cow is at 1.26.10 with the new components).
- Keep a working `format_version` unless a component you need requires a newer one. Creator Tools recommends raising entity versions to the current game (0.23.1: 1.26.70) but does not flag the components that the raise breaks.
- After any raise: minewright-checks (`components` check), then minewright-server's self-test, which spawns the entity.

## Moving an add-on to a newer game version

`npx -y @minecraft/creator-tools@0.23.1 upgrade -i <project> -o <new folder>` (Creator Tools 0.22 or later; about 160 MB on first use, so ask first). `-n` previews, `--list` names the areas and target versions, `--to 1.26.60` picks an older target.

- It works on a copy and leaves the input alone. `upgrade-report.md` in the copy lists every change and what to playtest.
- It raises `min_engine_version`, the pack versions and the dependency between the two packs, `@minecraft/*` modules within their major version (needs the network), item and block `format_version`s, and old command syntax in functions and structures.
- It leaves entity `format_version`s alone, so the component table above still applies when you raise those yourself.
- It rewrites the manifests with one number per line. Copy the new values into your own files, or the diff is mostly layout.
- Players on an older game cannot use the result. Raise only as far as your players have updated.

Tested 2026-12-22 on the example add-on (1.26.50 to 1.26.70): two of 64 files changed, minewright-checks with Creator Tools found no error, and all 11 self-test markers passed on server 1.26.71.1.

## Resource file versions vanilla still uses

From `Mojang/bedrock-samples` main: `cow.entity.json` 1.10.0 (some newer mobs, such as the zombie, 1.26.0), `cow.render_controllers.json` 1.8.0, `cow.animation.json` 1.8.0, `cow.geo.json` 1.8.0. Creator Tools recommends the current game version for client entities; it is optional. On Bedrock Dedicated Server 1.26.60.6 the fixture (client entity 1.10.0, render controller 1.10.0, geometry 1.12.0) and the example add-on (client entity, render controller and animation 1.10.0, geometry 1.21.0, behavior entity 1.26.50) load without errors; the client side still needs a look in the game.
