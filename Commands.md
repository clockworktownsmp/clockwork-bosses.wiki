# Commands

All `/boss` commands require Minecraft's native game-master permission, normally operator level 2. Selector clicks check that permission again. Minecraft's separate vanilla command is `/bossbar`.

In this reference, `<value>` is required and `[value]` is optional. Replace the brackets and placeholder with your value.

## Templates

| Command | What it does |
| --- | --- |
| `/boss create new <template>` | Creates a default template with empty media folders. |
| `/boss create preset <preset> <template>` | Copies a preset and its media into a new template. Preset names autocomplete. |
| `/boss template list` | Lists active templates. |
| `/boss template edit` | Opens the Templates/Presets picker. |
| `/boss template edit <template>` | Opens an active template. |
| `/boss template edit preset <preset>` | Opens a reusable preset. |
| `/boss template delete <template>` | Removes an active template from the list and retains its folder under `deleted-templates/`. Remove encounter instances first. |
| `/boss reload` | Reloads template/media files and reapplies saved settings to loaded bosses. |

## Encounter instances

| Command | What it does |
| --- | --- |
| `/boss setspawn <template>` | Saves your current block position and dimension to the template. |
| `/boss spawn <template> <name>` | Spawns a dormant boss. Uses the saved spawn, or the command source position if unset. |
| `/boss activate <name>` | Manually activates a dormant boss. |
| `/boss list` | Lists loaded Clockwork Bosses. |
| `/boss remove <name>` | Removes one loaded boss. |
| `/boss remove all` | Removes all loaded Clockwork Bosses. |

The template name identifies the configuration. The boss name identifies the spawned encounter. For example:

```text
/boss spawn arena_boss gatekeeper
/boss activate gatekeeper
/boss remove gatekeeper
```

## Region selection

| Command | What it does |
| --- | --- |
| `/boss select activation <template> [also_bossbar]` | Starts activation area/redstone selection. Use `true` to copy an AREA selection to boss-bar visibility too. |
| `/boss select arena <template>` | Selects the box for boss-bar visibility and configured player effects after activation. |
| `/boss select cancel` | Ends the selector session. |

Left-click sets corner one; right-click sets corner two. In activation selection, sneak + right-click switches AREA/REDSTONE modes. A combined activation/boss-bar selection stays in AREA mode. See [Arenas and activation](Arenas-and-Activation).

## Compatibility capture

Capture is operator-only and off by default:

```text
/boss debug on
/boss debug off
/boss debug status
/boss debug dump
/boss debug clear
```

These commands control bounded attack/support compatibility events. They are not a general AI tracing or periodic snapshot system. See [Compatibility and testing](Compatibility-and-Testing).

## Native sound command

For encounter music using the default `music` channel:

```text
/stopsound @s music
```

This clears encounter music requests until arena re-entry or `/boss reload`. Other configured music channels use Minecraft's category-specific sound behavior. See [Sounds and music](Sounds-and-Music).
