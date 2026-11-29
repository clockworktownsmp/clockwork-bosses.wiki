# Commands

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.




<details>
<summary>Earlier version reference and checkpoint notes</summary>

Stable 0.2.0 and beta.6 use individual [permission nodes for LuckPerms and other Fabric Permission API v1 providers](Permissions-and-LuckPerms), with native game-master permission (normally operator level 2) as the fallback when the provider does not answer. Commands, editor operations and selector clicks check their own nodes. Minecraft's separate vanilla command is `/bossbar`.

In these commands, `<value>` is required and `[value]` is optional. Put your own value in its place and leave out the brackets.

## Templates

| Command | What it does |
| --- | --- |
| `/boss create new <template>` | Creates a default template with empty media folders. |
| `/boss create preset <preset> <template>` | Copies a preset and its media into a new template. Preset names autocomplete. |
| `/boss template list` | Lists active templates. |
| `/boss template schema` | Exports shared definitions and installed addon settings to `config/clockwork-bosses/template-schema.json`. Available in stable 0.2.0 and beta.6. |
| `/boss template edit` | Opens the Templates/Presets picker. |
| `/boss template edit <template>` | Opens an active template. |
| `/boss template edit preset <preset>` | Opens a reusable preset. |
| `/boss template delete <template>` | Removes an active template from the list and retains its folder under `deleted-templates/`. Remove encounter instances first. |
| `/boss reload` | Reloads template/media files and reapplies saved settings to loaded bosses. |
| `/boss template update <template>` | **Beta.9:** update one active template, with a verified version-labelled original backup. Does not reload fights. |
| `/boss template update all` | **Beta.9:** update eligible active templates in a bounded bulk operation; not presets. |
| `/boss template update "all"` | **Beta.9:** update only the template literally named `all`. |

## Encounter instances

| Command | What it does |
| --- | --- |
| `/boss setspawn <template>` | Saves your current block position and dimension to the template. |
| `/boss spawn <template> <name>` | Spawns a dormant boss. Uses the saved spawn, or the command source position if unset. |
| `/boss activate <name>` | Manually activates a dormant boss. |
| `/boss list` | Lists loaded Clockwork Bosses. |
| `/boss remove <name>` | Removes one loaded boss. |
| `/boss remove all` | Removes all loaded Clockwork Bosses. |

Use the template name for its settings, and the boss name for the encounter you spawned. For example:

```text
/boss spawn arena_boss gatekeeper
/boss activate gatekeeper
/boss remove gatekeeper
```

## Region selection

Development **0.3.1-beta.4+build.2** separates activation and arena selection. Older builds use the previous `/boss select` commands.

| Command | What it does |
| --- | --- |
| `/boss activation <template>` | Selects only the activation area or redstone block; leaves the arena unchanged. |
| `/boss arena <template>` | Selects the box for boss-bar visibility and configured player effects after activation. |
| `/boss arena <template> radius <number>` | **Beta.9 build.4:** saves a boss-following radius arena (1–256 blocks). Use `/boss reload` for existing bosses. |
| `/boss cancel` | Ends the selector session. |

Left-click sets corner one; right-click sets corner two. In activation selection, sneak + right-click switches AREA/REDSTONE modes. Arena selection always stays in AREA mode. See [Arenas and activation](Arenas-and-Activation).

## Compatibility capture

Capture starts turned off. Stable 0.2.0 and beta.6 use `clockwork_bosses.command.debug`, with native game-master fallback:

```text
/boss debug on
/boss debug off
/boss debug status
/boss debug dump
/boss debug clear
```

These commands capture a limited set of attack/support compatibility events. They don't trace all AI activity or take periodic snapshots. See [Compatibility and testing](Compatibility-and-Testing).

## Native sound command

For encounter music using the default `music` channel:

```text
/stopsound @s music
```

This clears encounter music requests until arena re-entry or `/boss reload`. Other configured music channels use Minecraft's category-specific sound behavior. See [Sounds and music](Sounds-and-Music).

## Merged workshop commands

| Command | Purpose |
| --- | --- |
| `/boss workshop open` | Private one-use login link; player only. |
| `/boss workshop logout` | Revoke your sessions/links, including during outages. |
| `/boss workshop reload` | Apply connection settings asynchronously. |

You'll need native owner permission, normally operator level four, and online-mode. `/bossworkshop open/logout/reload` are temporary aliases with the same checks. Use `/boss reload` for gameplay/templates; Workshop connection settings are separate. File commands report completion in a later chat message, so wait for that message before assuming the work is done. See [Workshop](Workshop) for upgrading, storage and login.

Testing commands beginning with `/cwtest` belong to the separate development [Test Mod](Boss-Observatory-and-Test-Mod#commands). Installing the stable core alone does not add them.

## Development source: failed reloads

Template settings, including `music.source`, are compiled before an existing action or configuration is replaced. If compilation fails, the old combat settings, arena membership, pending attack, and action stay in place. Correct the reported template error and retry `/boss reload`. This local source fix has not been published.

### Development source: a busy restoration worker

A saved boss waiting for a full template-file queue stays paused and retries admission automatically. The existing ten-tick watcher tries at most four waiting boss identities per interval and stops when the worker is still full. No template is read on the tick thread. Unload or shutdown cancels ownership and restores the prior AI flag. A genuinely invalid template still logs its error once; correct that file and use `/boss reload` to retry it. This change is not published.

</details>
