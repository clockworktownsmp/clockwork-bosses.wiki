# Templates and presets

A **template** is an active, named encounter configuration. A **preset** is a reusable starting point that you copy into a template. Multiple spawned bosses can use one template while keeping their own encounter state.

## Folder layout

Each template owns its configuration and media:

```text
config/clockwork-bosses/
  boss-templates/
    my_boss/
      template.json
      skins/
      sounds/
        voice-lines/
  boss-presets/
    2_players/
      template.json
      skins/
      sounds/
        voice-lines/
```

Only named folders containing `template.json` under `boss-templates/` are active templates. Presets live separately and do not appear in `/boss template list` or active-template autocomplete. They have their own editor tab and preset-name autocomplete.

Names use lowercase ASCII letters, digits, dots, underscores, or hyphens. No spaces or capitals.

Media is local to its named template. Two templates can use `roar.ogg` with different contents without sharing a cache entry. Instances of the same template share its media files, with independent voice playback gates for each boss.

## Create or copy

```text
/boss create new my_boss
/boss create preset 2_players my_boss
/boss create preset boss-sounds-example my_boss
```

These are alternative ways to create a new template. Choose a new destination name for each copy.

You can also copy an entire preset folder into `boss-templates/`, then run `/boss reload` or restart. Copy the folder, not just its JSON, when it contains media. Rename the destination to another valid template name if needed.

## Player-count presets

| Preset | Intended players | Boss HP |
| --- | ---: | ---: |
| `1_player` | 1 | 1,000 |
| `2_players` | 2 | 1,400 |
| `3_players` | 3 | 1,800 |
| `4_players` | 4 | 2,200 |
| `5_players` | 5 | 2,600 |
| `6_players` | 6 | 3,000 |

These presets use scale 2.0 and include Regeneration I arena support plus their skin and phase tuning. The six player-count presets have the Beacon effects master switch on, with only Regeneration I enabled. Fresh default templates have that master switch off, with the individual level-I effect entries enabled for you to choose from. Both enable the 100 HP fight-health floor, first-entry healing, and the reusable potion described in [Player support](Player-Support).

**Replace the supplied test-arena coordinates.** Set the spawn, activation region, and arena for your world before using the encounter. The player-count presets have empty event filenames and empty media folders.

The `boss-sounds-example` preset includes five sample event clips and four attack voice clips. Copy it as a template, or copy the clips you want into another template's own `sounds/` folders. No encounter music track is bundled.

## What startup preserves

Existing preset files are preserved on restart. Missing preset documents are recreated in `boss-presets/`; this does not create or replace an active template. Editing a preset affects future copies only.

Preset copying validates configuration and media before publishing the new folder. The copy job is bounded to 96 files and 32 MiB, with one pending job.

## File editing and inheritance

Generated `template.json` files allow `//` comments. Existing strict JSON files still work. Saving regenerates explanatory comments and preserves unknown setting values; it does not preserve custom comment wording exactly.

Many phase and subphase overrides use `null` or omission to inherit. An empty string can mean something different:

- Phase `scale: null` inherits the base scale.
- A phase-change sound's `file: null` inherits the shared sound.
- A phase-change sound's `file: ""` mutes that transition.
- An empty roar sound filename uses the normal Warden roar.

See [Configuration reference](Configuration-Reference) before using a blanket find-and-replace on inherited fields.

## Spawn settings

Spawn position belongs to the template, not a global spawn file. `/boss setspawn <template>` stores the position and dimension. A missing spawn object or `spawn.set: false` makes `/boss spawn` use the command source position.

## Delete a template

```text
/boss template delete my_boss
```

Remove encounter instances first, including instances in unloaded chunks. The command refuses deletion while loaded bosses use that template. It removes the active template from the list and retains the whole folder under `config/clockwork-bosses/deleted-templates/`.

This command cannot delete presets. See [Commands](Commands) for boss removal and the rest of the command list.
