# Templates and presets

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current creation and defaults

Open **Templates → New** to start [the guided creation flow](Creating-a-Boss).
Choose the ready-to-fight starter, a preset or your selected server default.
To pick a default, select one active template and use **Set as default**.
Use **Clear default** to remove that selection while keeping the template.
Existing boss copies stay as they are. An open draft keeps its starting
revision; reopen it if the source changes before creation and causes a conflict.

Find Templates in the browser's left rail. Use Hide/Show to organize what you
see; it won't change spawning or the underlying files. Keep track of your
drafts separately from saved templates. Refresh reloads the catalog, not your
unfinished work.

## Templates and Presets library in build.7

Open **Templates** or **Presets** to browse 3D previews, organize your bosses
and work with portable projects. Choose **New**, give it an unused ID, and
you'll get a detached draft. IDs use 1–64 lowercase letters, digits,
underscores, hyphens or internal dots; reserved Windows device names aren't
allowed. Cancel closes the unsaved edit. When the initial move catalog has
finished loading, **Save** creates the entry.

| Action | Result |
| --- | --- |
| **Organize** | Updates the browser metadata. **Hide** and **Show** control browser visibility while the saved entry remains available to commands. |
| **Duplicate** in Templates | Creates a boss under a fresh ID with independent copies of its portable dependencies. |
| **Create boss** in Presets | Copies the selected preset into a new boss with independent portable dependencies. |
| **Export** / **Import…** | Packages a saved selection as `.cwboss` or reviews a portable project for import. See [portable boss projects](Portable-Boss-Projects). |

For a one-off spawn at your location, add `here` to the spawn command.
See [encounter commands](Commands#encounter-instances).

## Staged beta: live projects and portable copies

The older `template.json` layout below remains the legacy format. In the staged
beta, **Boss project → Convert to project · keep legacy backup** explicitly
creates `project/boss.json` and `project/manifest.json`, retaining the original
bytes at `project/legacy-template.json`. Ordinary Save preserves the existing
live format and shared-library links.

**Export boss project…** makes a portable `.cwboss` dependency snapshot.
Import reviews that package and creates a fresh boss name with copied/remapped
dependencies. It does not replace an existing boss. See
[portable boss projects](Portable-Boss-Projects) before treating a JSON-only
copy as a complete transferable encounter. These are unreleased staged workflows.


<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Current development templates and shared moves

In **0.3.1-beta.2+build.14**, a boss template owns its phase **Move sequence** and
can reference the server's reusable Moves library. The shared move, this boss's
`custom_move_overrides` and this-use options resolve in that order. A plain
template export doesn't include the whole move library; use `.cwmove` export
for moves and their supported custom image/sound-cue dependencies.

Preset copies remain independent templates. Editing a preset changes future
copies, not existing encounters. Existing moves need no recreation for the
scale-aware mouth fix. The artist skin, music and four supplied Clockwork Warden
encounter presets are retained; select a music filename explicitly where blank.
See [Moves and sequences](Moves-and-Sequences), [the fireball tutorial](Making-a-Tracking-Fireball)
and [shared-library listing](Sounds-and-Music#build13-and-later-archive-aware-shared-libraries).
The beta.12 bundle/checkpoint descriptions below retain their historical scope.

## Unreleased beta.12: server catalogs and larger encounters

The matching Workshop lists installed preset folders from the connected server,
including administrator presets, rather than assuming its bundled examples match.
**Active templates** and independent **Server drafts** have separate lists.
Refresh replaces catalog entries; loading reads the selected file's current
bytes. Deleting an active file preserves any saved recovery draft. Browser
publication makes an active copy, not a preset edit.

Template JSON/JSONC and generated comment files allow **4 MiB UTF-8**. Workshop
imports, downloads and compatible server saves use that same ceiling. The native
GUI has a separate **896 KiB expanded JSON** budget for virtual defaults and
catalogs, raised from 65,536 characters. This gives larger encounters room
without increasing the supported 16 phases and 16 subphases per phase. Native
Save still sends at most 24,000 UTF-8 bytes/512 changed fields per operation.
Unusually large extension data may still require file/Workshop editing.

Use `/boss template edit preset <preset>` with the matching server and full or
companion client. Older clients retain small responses and receive an update
message for large documents. Saving does not run `/boss reload` for you.
The matching beta.12 full/client jars compiled and packaged after focused
core/API regressions and native Linux integrated editor acceptance. Both a
preset and active template with 16 phases and 16 subphases each retained all
256 edits after Save in two batches, close and reopen. Node editor/relay
checks passed. Windows, remote multiplayer, listening and hosted real-owner
acceptance remain pending; website changes remain local and undeployed.
Earlier evidence below covers earlier candidates. Released 0.2.2 limits and
installed files are unchanged.

The native form validator now permits 65,536 nodes instead of 4,096, so
supported 16-by-16 encounters can Save. Byte, nesting, phase-count and
per-Save patch guards remain; this is not an unlimited document budget.

## Beta.12 candidate: Clockwork Warden presets

The new bundle contains exactly the four supplied Observatory encounters and
the sounds example:

| Preset | Intended players | HP | Phases |
| --- | ---: | ---: | ---: |
| `clockwork_warden_2p` | 2 | 705 | 8 |
| `clockwork_warden_3p` | 3 | 2,150 | 8 |
| `clockwork_warden_4p` | 4 | 3,280 | 8 |
| `clockwork_warden_10p` | 10 | 10,425 | 8 |
| `boss-sounds-example` | Sound demonstration | — | 4 |

The former 1–6 player presets no longer ship or seed. Previously installed
presets and active templates are preserved; the older table below describes
the previous bundle. New copies select the shared Clockwork Warden atlas and
gold-to-deep-red effects, plus the new eye/brow/pupil defaults.

Health, combat timing, targeting, player support and arena settings from the
four supplied encounters are retained. Combat and Recovery steps use current
registered action settings; optional action voices start disabled. The original
announcement cooldown literal **10** already clamps to **20 ticks** in native
code. Migrated JSON now writes **20** explicitly; runtime timing and the existing
schema minimum are unchanged. Replace
their supplied test-arena coordinates for your world. Their blank music files
stay blank; choose Library and `boss1.ogg` or `boss2.ogg` when configuring music.
The sounds example references global clips rather than copying them per boss.

```text
/boss create preset clockwork_warden_2p my_warden
/boss spawn my_warden Clockwork Warden
```

Preset IDs are lowercase and path-free. The separate spawn name accepts spaces,
so the displayed boss can be **Clockwork Warden**. Use a distinct instance name
when multiple bosses are loaded. Observatory beta.11 results do not validate
this candidate's gameplay. The matching local Workshop uses the exact five
preset files and passed its scoped API/SDK/browser checks. Those checks and static
tuning comparisons do not establish native rendering, fight balance or genuine
Minecraft-owner acceptance. See [the shared-skin evidence and remaining limits](Skins-and-Face-Controls#local-checks-and-remaining-acceptance).


A **template** stores a fight you've set up. A **preset** gives you a starting point to copy into a new template. Customize the template once, then use it to spawn as many bosses as you need. They share the settings, but each runs its own fight.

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

Names use 1–64 lowercase ASCII letters, digits, dots, underscores, or hyphens. Start with a letter, digit, underscore, or hyphen; do not end with a dot. Windows device names such as `con` or `aux.track` are reserved. No spaces or capitals.

**Development source:** the Workshop now applies the same name rules as native templates, including names such as `raid.v2`, `_arena`, and `-arena`. Shared-music reference checks include those saved templates even when no boss is loaded, so an in-use track cannot be deleted. This change is local source until a new build/site is published.

Each template has its own media. Two templates can both have a `roar.ogg` and use completely different sounds; their cached files stay separate too. Bosses spawned from the same template share those files, but each boss tracks its own voice playback timing.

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

The `boss-sounds-example` preset includes five sample event clips and four attack voice clips. Copy it as a template, or copy the clips you want into another template's own `sounds/` folders. In 0.2.2, two encounter tracks are bundled separately for the shared library, rather than copied into this preset. Choose Library and a filename to use one; no track is selected automatically.

## Shared music references in 0.2.2

Template-local event, voice and music files still belong to the template folder. Setting `music.source` to `library` instead points encounter music at `config/clockwork-bosses/music/`. Several templates can reuse one song without copying it.

Copying a template or preset, saving a draft, or exporting JSON keeps the song reference, but doesn't include the audio file. Moving the encounter to another server? Bring the selected library file too. Back up `music/` and `music-backups/` separately. Replacing a shared file can change the song for every template that uses it. A missing/null source keeps the original template-local behavior. See [Sounds and music](Sounds-and-Music#shared-music-library-022).

## What startup preserves

Restarting keeps your existing preset files. Missing preset documents are recreated in `boss-presets/`; this does not create or replace an active template. Editing a preset affects future copies only.

Before copying a preset, the mod checks its configuration and media. The copy can contain up to 96 files and 32 MiB, with one pending job at a time.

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
This format/schema foundation is included in stable 0.2.0 and beta.6. The older `0.1-client-optional.1` jar predates it.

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

The Workshop has two workflows. **Standalone editing** reads local JSON/JSON-with-comments and downloads plain JSON without a server login. **Connected editing** uses a private Minecraft-issued login to work with server-owned drafts, templates and supported media.

1. Choose a new template or bundled preset, or Import an existing file.
2. Edit settings and manage phases/subphases in the browser.
3. For standalone work, **Download JSON**, copy it into the intended template folder as `template.json`, then run `/boss reload`.
4. For connected work, wait for **Save draft**, then **Publish draft**, then run `/boss reload` to apply it to already spawned bosses. Publishing reads the saved draft, not unsaved browser fields.

Standalone edits stay in your browser tab until you download them. Downloads remove handwritten comments and whitespace, but keep unknown addon values, entry order, explicit nulls, unedited number tokens and imported omissions. Choosing a local preview file doesn't upload it to the server.

**Load addon schema** accepts the server's `/boss template schema` export. Connected editing uses that server's live schema. Neither route runs addon Java in the browser; server validation remains authoritative.

The current Workshop supports appearance previews, skin fetching, authenticated sound lists/playback and draft OGG uploads where the connected server provides the capability. Draft uploads do not alter active encounter files until publication. Built-in preset sources remain read-only; create a draft/copy for changes.

See [Workshop](Workshop) for login, media limits and publication, [Workshop troubleshooting](Workshop-Troubleshooting) for conflicts/recovery, and [Versions and release status](Versions-and-Release-Status) for channel support. The locally tested beta.6 face controls are separate from the last verified hosted beta.

## Spawn settings

Spawn position belongs to the template, not a global spawn file. `/boss setspawn <template>` stores the position and dimension. A missing spawn object or `spawn.set: false` makes `/boss spawn` use the command source position.

## Delete a template

```text
/boss template delete my_boss
```

Remove the encounter instances first, including any saved in unloaded chunks. The command refuses to delete a template while loaded bosses use it. Once deletion succeeds, the template leaves the active list and its whole folder is kept under `config/clockwork-bosses/deleted-templates/`.

You can't delete presets with this command. See [Commands](Commands) for boss removal and the rest of the command list.

## Boss templates and test presets

A boss preset helps you build a fight. An Observatory **test preset** says how to test it: players, loadouts, bot decisions, repetitions, limits and expected outcomes. They're separate definitions. The shared test-preset editors are still unfinished development work; see [Boss Observatory and Test Mod](Boss-Observatory-and-Test-Mod).

## Beta.9: update older template documents

Use `/boss template update <template>` for one active template, or `/boss template update all` for the bounded bulk operation. A template literally named `all` needs quotes: `/boss template update "all"`. Presets are not updated. The bulk scan refuses to start writes above 256 templates or 4,096 active-root directory entries; use named updates instead.

The command adds only fields with a promised legacy fallback, an empty catalog, or the selected action's declared defaults. It doesn't fill older files with new-template defaults. Existing values, explicit nulls, unknown addon data, numeric tokens and phase/subphase/roar/reward order stay intact. Generated comments are refreshed; root-only editor transport metadata isn't saved, while identical nested addon keys remain.

Some missing fields must stay missing. Inherited settings, `server_default` fields and disabled legacy sections aren't invented. Missing PvP protection, rewards, fight health and reusable potions aren't enabled. Missing/null dormant Darkness keeps its current-phase behavior; the updater doesn't insert an empty section that would change inheritance.

Before replacing a changed file, the command verifies a byte-for-byte backup under `config/clockwork-bosses/template-update-backups/`. Its name follows `<template>--mod-<lowercase-running-version>--<UTC timestamp>--<UUID>.json`, for example containing `--mod-0.3.0-beta.9--` on beta.9. Backups aren't overwritten. A failed backup, stale-file conflict or unavailable atomic replacement prevents that file's update.

Original and rendered data must pass current validation and retain existing compiled behavior. Missing addons or invalid legacy values are reported, not guessed or silently repaired. This doesn't inspect unchanged media/world geometry or run addon actions. Files already matching the rendered document are left alone without another backup; other valid templates can finish when one fails.

**Running fights do not change.** Future loads read the saved files. Use `/boss reload` separately when you want to apply saved settings to loaded bosses. The named and bulk commands have separate [permission nodes](Permissions-and-LuckPerms).


## Beta.12 candidate sound-example storage

The new bundled `boss-sounds-example` selects shared-library event/voice files.
All nine bundled clips seed missing-only into `config/clockwork-bosses/sounds/`;
new packages contain no preset OGG copies. Existing installed presets/templates
and their local audio are retained. A previously installed sound-example remains
its existing local version until you explicitly edit its sources. JSON exports
contain references; include the shared library separately when moving servers.
See [shared short sounds](Sounds-and-Music#beta12-candidate-shared-event-and-voice-clips).

Announcement cooldown is normalized from the supplied literal 10 to its
existing native effective 20-tick minimum. The native rule and actual encounter
timing stay unchanged; this makes the files satisfy the existing editor schema.


### 0.3.1 development sound example refresh

In **0.3.1-beta.2 development**, new `boss-sounds-example` documents leave the
spawn clip blank, use the refreshed
`death.ogg`, retain the three phase cues, and select four named hit voices:
`cannotdefeat.ogg`, `killyou.ogg`, `smellyou.ogg`, `touchgrass.ogg`.
Existing installed presets and templates keep their configured selections.
The artist skin, `boss1.ogg`/`boss2.ogg` and the four supplied Clockwork Warden
encounter preset files remain unchanged. Those encounters' empty music filenames
stay empty until an owner chooses a track. The earlier beta.12 nine-clip record
above describes that older bundle.
See [the voice-library refresh](Sounds-and-Music#031-development-refreshed-voice-recordings)
for the 14 new recordings, three retained phase clips and the backed-up replacement
needed to change an existing `death.ogg`. Missing-only seeding does not overwrite
it or delete retired files.

</details>
