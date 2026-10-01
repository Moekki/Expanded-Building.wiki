# Commands

The main command is `/expandedbuilding`. It is also available under the short aliases **`/eb`** and **`/bp`** – both are redirects to the same command, so they always behave identically.

Except for `give`, every command can be used by normal players. All project commands check that you own the project (or, where allowed, are a member of it).

`<project>` is a project ID as shown in the dashboard and in `/eb projects`. The first few characters are enough as long as they are unique.

## General

| Command | Purpose |
| --- | --- |
| `/eb give` | Give yourself a Builder's Wand. Requires permission level 2 (operator). |
| `/eb projects` | List your active projects with status, progress and location, with buttons to open or cancel them. |
| `/eb menu <project>` | Open a project's menu without walking to the builder. |

## Project actions

These are the same actions as the dashboard buttons. They are useful when the dashboard cannot be reached.

| Command | Purpose |
| --- | --- |
| `/eb finish <project>` | Finish planning. |
| `/eb deposit <project>` | Hand in all still needed materials from your inventory. |
| `/eb start <project>` | Start building. |
| `/eb recheck <project>` | Resume a project paused by a conflict or missing tools, if the cause is gone. |
| `/eb cancel <project>` | Cancel the project and refund everything (owner only). |

## Members

| Command | Purpose |
| --- | --- |
| `/eb add <player> <project>` | Let an online player work on the project (owner only). |
| `/eb remove <player> <project>` | Remove a player from the project (owner only). |
| `/eb members <project>` | List the project's members. |

See [[Multiplayer]].

## Blueprints

| Command | Purpose |
| --- | --- |
| `/eb blueprint save <name> <project>` | Save a project's blueprint as `config/expanded_building/blueprints/<name>.json`. |
| `/eb blueprint list` | List saved blueprints. |
| `/eb blueprint load <name> [carve]` | Start positioning a blueprint (planning mode required). `carve` defaults to `true`. |
| `/eb blueprint rotate [degrees]` | Rotate the blueprint being positioned (default 90, range −270 to 270). |
| `/eb blueprint shift <dy>` | Move the blueprint being positioned up or down (−64 to 64). |
| `/eb blueprint confirm` | Place the blueprint. |
| `/eb blueprint cancel` | Cancel positioning. |
| `/eb blueprint undo` | Remove the last placed blueprint from the plan again. |

See [[Blueprints]].

## Schematics

| Command | Purpose |
| --- | --- |
| `/eb litematic list` | List `.litematic` files. |
| `/eb litematic load <file> [carve]` | Import and position a `.litematic` file. |
| `/eb litematic save <name> <project>` | Export a project as `.litematic`. |
| `/eb schem list` | List `.schem` files. |
| `/eb schem load <file> [carve]` | Import and position a `.schem` file. |
| `/eb schem save <name> <project>` | Export a project as `.schem`. |

See [[Litematica and WorldEdit]].

## Recovery

| Command | Purpose |
| --- | --- |
| `/eb recovernpc <project>` | Place a lost builder again. |
| `/eb recover` | End a stuck planning session and restore your inventory, and deliver pending refunds. |

See [[FAQ and Troubleshooting]].
