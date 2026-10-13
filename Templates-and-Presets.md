# Templates and presets

A **template** holds the settings for an active, named encounter. A **preset** gives you a reusable starting point to copy into a template. You can spawn multiple bosses from one template, and each keeps its own encounter state.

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

Only named folders containing `template.json` under `boss-templates/` are active templates. Presets live separately, so you won't see them in `/boss template list` or active-template autocomplete. Use their own editor tab and preset-name autocomplete instead.

Names use lowercase ASCII letters, digits, dots, underscores, or hyphens. No spaces or capitals.

Each template has its own media. Two templates can both use a file named `roar.ogg` with different contents, and their cache entries stay separate. Instances of the same template share its media files, with independent voice playback gates for each boss.

## Create or copy

```text
/boss create new my_boss
/boss create preset 2_players my_boss
/boss create preset boss-sounds-example my_boss
```

Choose one of these commands to create a new template, and use a new destination name for each copy.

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

Restarting keeps your existing preset files. Missing preset documents are recreated in `boss-presets/`; this does not create or replace an active template. Editing a preset affects future copies only.

Preset copying validates configuration and media before publishing the new folder. The copy job is bounded to 96 files and 32 MiB, with one pending job.

## File editing and inheritance

Generated `template.json` files allow `//` comments. Existing strict JSON files still work. Saving regenerates the explanatory comments and keeps unknown setting values. It won't preserve your custom comment wording exactly.

Many phase and subphase overrides use `null` or omission to inherit. An empty string can mean something different:

- Phase `scale: null` inherits the base scale.
- A phase-change sound's `file: null` inherits the shared sound.
- A phase-change sound's `file: ""` mutes that transition.
- An empty roar sound filename uses the normal Warden roar.

See [Configuration reference](Configuration-Reference) before using a blanket find-and-replace on inherited fields.

## Development source: format and schema

The later template tooling foundation adds `format_version: 1` to new/saved
files and bundled presets. A missing version means an older revision-1 template;
reading it leaves the file alone. Unsupported explicit versions and duplicate
JSON member names are rejected. Existing installed presets are preserved.
This work is source-only and came after the `0.1-client-optional.1` test jar.

An operator running a newly built jar can export the shared setting definitions:

```text
/boss template schema
```

The result is `config/clockwork-bosses/template-schema.json`, including installed
addon actions. `gradlew exportTemplateSchema` produces a core-only schema at
`build/template-schema.json` without launching Minecraft. The first experimental
Template Workshop now reads that JSON without a running server. It is a separate
browser editor, not a new screen or feature inside the previously supplied jar.

Schema revision **2** keeps template format revision **1**. Creation `default`
values are separate from `x-clockwork.omitted` runtime rules: new `loot.source`
is `entries`, but an absent source means `table`. Missing health/potion sections
grant nothing. A `server_default` annotation means preserve omission rather than
guessing a literal from the creation value. `visible_when` tells an editor which
action/geometry controls apply; hiding a value never deletes it.
Null sequence-order/roar controls and null loot match supported runtime behavior.
The core roar action uses the same lowercase OGG basename rules as event sounds.

Import/export preserves unknown addon fields, arrays, explicit nulls and number
values. Missing addon actions remain in the file but cannot run without their
addon. Keep member order: it controls phases/subphases/roars. Do not reconstruct
files from only the controls an editor recognizes. Browser tooling needs a
lossless number parser and ordered member lists; ordinary JavaScript numbers can
round large values, and integer-looking object keys can be reordered.

Only root documentation/editor metadata is omitted during save: `_documentation`,
`_action_catalog`, `_action_types`, `_phase_order`, `_subphase_orders`, `_roar_orders`
and `_loot_entry_order`. Identical names inside addon objects are preserved.
Comments are regenerated. Intentional entry deletion or action-type changes can
remove the selected entry or replace that action's settings.

See [Configuration reference](Configuration-Reference#development-source-shared-definitions)
and `TEMPLATE_SCHEMA.md` in the source repository for the format/validation boundary.

## Experimental browser editor

The first Template Workshop has a copper/brass interface, an expandable contents
index on the left and setting fields on the right. It uses schema revision 2 and
template format 1. Its initial hosted preview is private, not a public template
library or sharing service.

1. Choose **New template** for defaults or one of the bundled presets, or
   **Import** an existing JSON/JSON-with-comments file.
2. Expand a section in the index, then open its settings on the right. Fields
   show their options, allowed ranges and concise help.
3. Use **Manage phases** to add, remove or reorder stages. Each phase includes
   combat overrides, registered-action subphases and roar interludes.
4. Use **Download JSON** to save. Copy the file into the corresponding server
   template folder as `template.json`, then run `/boss reload`.

Edits live in the current browser tab until downloaded; closing the tab loses
unsaved edits. Files are read locally, with no template cloud storage. Downloads
are plain JSON, so handwritten comments and whitespace are not retained. Unknown
addon fields, hidden controls, ordered lists and unedited number tokens remain
in the document. Omitted imported settings are not filled with creation defaults.

**Load addon schema** opens the server's `/boss template schema` export and adds
that server's registered action settings to the forms. The command requires a
jar built from the later schema source; it is not in `0.1-client-optional.1`.
The browser does not run addon code or verify installed server resources.

This first web version edits skin and glowing-face coordinates, but has no 3D
skin preview or visual Minecraft item picker. Audio and skins remain files in
the server template folder; the website neither uploads them nor edits a running
server. Server validation remains the final check for media, addons, registry
IDs, world geometry and encounter rules.

## Spawn settings

Spawn position belongs to the template, not a global spawn file. `/boss setspawn <template>` stores the position and dimension. A missing spawn object or `spawn.set: false` makes `/boss spawn` use the command source position.

## Delete a template

```text
/boss template delete my_boss
```

Remove encounter instances first, including instances in unloaded chunks. The command refuses deletion while loaded bosses use that template. It removes the active template from the list and retains the whole folder under `config/clockwork-bosses/deleted-templates/`.

You can't delete presets with this command. See [Commands](Commands) for boss removal and the rest of the command list.
