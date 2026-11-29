# Configuration reference

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current development additions

The native move editor's `particle_motion.ground_collision` defaults to false.
Per-property `particle_motion.randomness` and matching emitter/explosion fields
carry enabled/min/max ranges. Compiled effect nodes use `motion` instead;
[the particle guide](Particle-Randomness-and-Ground-Collision) distinguishes them.

Animation visibility uses format 2 windows; opacity uses format 3 tracks
with saved normalized 0–1 values. The editor displays opacity percentages.
[The animation guide](Animation-Visibility-and-Opacity) gives ownership and
unchanged budgets. Use the installed full server's schema, not a stale hosted
bundle, when authoring this development build. The build.23 definition
comparison below is historical; it does not say later additions are absent.

## Staged beta: select the existing live format

Legacy bosses use `boss-templates/<name>/template.json`; a live project uses
`boss-templates/<name>/project/boss.json` plus `project/manifest.json` under the
same configuration root. Shared media remains owned by the boss folder.
An existing invalid project produces an error instead of selecting stale JSON.

Conversion is explicit and retains an exact legacy backup. Normal Save does
not silently migrate or privatize shared dependencies. The portable `.cwboss`
archive is import/export, not the live editable JSON. See
[portable boss projects](Portable-Boss-Projects). This staged beta behavior does
not change the public 0.2.2 file instructions below.

## Attack animation fields

In this beta, `attack_animations` is available on the boss root, a phase or an
active entry under the phase's `subphases`. A shared sequence stores it in
each entry's `settings`. The supported trigger keys are `start`, `melee`
and `sonic`. Missing or null slots inherit the parent binding. An empty
`asset` explicitly selects native/default presentation for that trigger.

This fragment sets a Move start clip, inherits the Melee swing choice and
resets Sonic charge to native/default. Replace the example asset ID with
the ID of a saved clip matching the boss's model.

```json
{
  "attack_animations": {
    "start": {
      "asset": "clockwork:00000000-0000-4000-8000-000000000001",
      "duration_ticks": 0,
      "speed": 1
    },
    "melee": null,
    "sonic": { "asset": "" }
  }
}
```

A binding object supports `asset`, `duration_ticks` and `speed`. Duration
is a whole number from 0 to 12,000, and speed is finite from 0.05 to 8.
Duration 0 and speed 1 are defaults. Auto duration is the ceiling of clip
length divided by speed and must fit within 12,000 ticks. The template
compiler accepts up to 64 distinct attack animation clips per boss.

Boss-specific shared sequence overrides are keyed by sequence asset ID
and stable entry ID under `custom_sequence_overrides`. This example clears
that entry's shared Sonic choice so it can inherit the phase or boss, while
leaving the entry's other trigger choices in place. Replace the sample IDs
with the sequence and entry IDs you are customizing.

```json
{
  "custom_sequence_overrides": {
    "clockwork:00000000-0000-4000-8000-000000000002": {
      "entry_example": {
        "attack_animations": {
          "sonic": null
        }
      }
    }
  }
}
```

## Build.23 skin references and unchanged definitions

The named native picker stores the selected PNG reference under `skin.file`
with custom type and library source. It does not embed image bytes or convert
the boss's file format. A generated managed alias identifies the exact saved
library asset; keep that identity intact rather than renaming it manually.

Parsed build.23 schema definitions equal build.22; different generated JSON
object ordering is not a new setting. Sequence customization still uses
`custom_sequence_overrides` keyed by sequence/entry identity. See
[the sequence workflow](Moves-and-Sequences#customize-a-linked-sequence-in-the-local-web-candidate).

<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Current development settings: build.14

For **0.3.1-beta.2+build.14**, the delivered server schema owns the current types,
defaults and limits. Move library documents have a stable ID, action ID and
`settings`; a linked phase entry uses `clockwork_bosses:custom_move` with an
`action_settings.move` ID. Boss-specific patches live in
`custom_move_overrides`. [Moves and sequences](Moves-and-Sequences) explains which
settings are shared and which are local to one boss or use.

Effect settings contain movement/targeting, detonation, a separate explosion,
boss motion, timeline cues, shape/material/color and independent particle groups.
Times are stored as whole ticks even when the editor shows seconds. Shape,
particle and explosion damage/knockback policies are distinct. Native particle
providers are visual-only for damage. Use [the current Effect reference](Effects-API#build14-particle-movement-and-editor-reference)
and [the schema-checked move example](Making-a-Tracking-Fireball#copyable-move-document)
instead of mixing fields from an older private beta.2 build.

Build.14 captures boss scale for mouth height/forward placement only. Stored
moves need no migration; dimensions/speed/reach stay authored and the preview
actor remains normal-size. Stable 0.2.2 settings and older checkpoint notes below
keep their own version scope.

## Beta.12 candidate: skin references and included appearance

For a custom 128×128 PNG, `skin.source` selects `template` or `library`.
Missing/null means template-local; creation defaults explicitly choose the
shared `clockworkwarden.png`. Imports and unrelated native Save operations do
not insert the new skin into older omitted configurations. Exported JSON keeps
the source/filename reference; it does not include the image or copy shared media
into each template folder. Provide the selected library PNG separately when
moving the template. Player and vanilla skin types retain their existing meaning;
a missing library image never selects a template image of the same name.

The bundled defaults and new Clockwork Warden presets use eyes (1,3)/(13,3),
Angry brows (2,0)/(10,0), zero rotations, and enabled Auto pupils. All scales are
1. Existing explicit values win. Gold base effects progress to deep red in the
last phase. See [Skins and face controls](Skins-and-Face-Controls),
[Templates and presets](Templates-and-Presets), and
[Darkness and visual effects](Darkness-and-Visual-Effects) for the exact values,
ownership, limits, preservation behavior and candidate acceptance status.

Use the matching full server jar and matching full **or** companion client, never
both client variants. The shared-skin channel `boss_library_skin_v1` and the
independently gated `shared_skin_library` capability distinguish this candidate
from older beta.12 builds. Version spelling alone does not establish support.

Exact identities for this earlier beta.12 candidate are retained with its local
release evidence. Use the current numbered build for current authoring.

The matching historical Workshop capture is local dev **0.3.0-dev.shared-skins**,
with its exact identity retained locally.
It is not a new stable compatibility declaration or a deployed beta website.
Its measured local checks are separate from source-derived example fixtures and
the unrun native/owner checks. See [the remaining acceptance limits](Skins-and-Face-Controls#local-checks-and-remaining-acceptance),
including the unresolved Windows draft-PNG rename observation.


Looking for a setting, its limits, or what it inherits? This page covers stable 0.2.2, with later beta fields labelled separately. Your generated `template.json` comments and the editor's field descriptions explain the fields available in the build you're actually running.

## File format

Active templates live at:

```text
config/clockwork-bosses/boss-templates/<template>/template.json
```

You can use JSON with `//` comments through Gson, or keep using strict JSON. Generated notes explain each section. Saving keeps unknown values and regenerates those notes, so it won't preserve your handwritten comments exactly.

The JSON examples in this wiki are valid **partial objects**. Copy their fields into the named sections of your existing template. Don't replace the whole template with one of these examples.

Use **Save** for editor changes, then **Reload saved** to apply saved templates to loaded bosses. For external file edits, use `/boss reload`. Neither action loads a new jar.

## Stable 0.2.2 music source

Choose where the music comes from with root `music.source`. Use `template` for `sounds/<file>` inside the active template, or `library` for `config/clockwork-bosses/music/<file>`. Leaving the source out or setting it to null keeps `template`. The mod won't try the other folder if a file is missing. Leave `music.file` blank to disable playback.

The music defaults are still volume **0.75**, looping **true**, fade-out **2 seconds**, and channel **music**. New files leave the filename blank, so neither bundled song starts until you choose it. Exporting a template keeps its library reference; it doesn't put the song inside the JSON. See [the music example and limits](Sounds-and-Music#shared-music-library-022).

Other gameplay and omission rules retain the 0.2.1 baseline. Later beta fields below are not part of this music-only update. In particular, 0.2.2 retains the older web policy that rejects a giant exponent in an unknown addon value before saving a draft; native Save preserves those values. The newer 0.3 unknown-number policy is documented separately.

## Development source: shared definitions

The experimental schema foundation reuses the existing core defaults/help,
client/server editor types and bounds, and API `BossSetting` declarations.
It exports JSON Schema Draft 2020-12 with `x-clockwork` annotations for inheritance,
override scopes, ordered collections, percentage display and action settings.
No separate list of website limits is introduced. `x-clockwork.numeric_input` also exports the real decimal parser limits for declared edits; ordinary JSON Schema checks values rather than lexical input bounds.

Schema defaults describe creation/form values; importing a template must not
automatically populate missing fields. Null phase overrides use base settings;
Attack-child overrides use their parent. Null dormant-darkness fields inherit
the first phase's compiled darkness. Unset phase darkness uses its legacy base
fallback, not dormant darkness. Registered action settings use their own declared
defaults rather than inheriting another action object.

Schema revision **2** adds `x-clockwork.omitted` rules separately from creation
defaults. For example, omitted `loot.source` means `table`, while newly created
templates explicitly choose `entries`. `server_default` gives no portable literal;
keep that field absent when saving an imported file. Missing support sections
remain disabled. Null `subphase_order` means sequential, null
`roar_between_subphases` enables interludes when roars exist, and null `loot`
disables template rewards while retaining vanilla drops.

`visible_when` shares the game editor's action/geometry selectors with tooling.
Legacy attack counts, recovery duration and combat overrides appear only where
used; registered actions use their declared `action_settings`. Hidden values
remain stored. The core roar's file field accepts a lowercase OGG basename up
to 68 characters, or blank/null for the native roar. Actual media/addons/registries/
world checks are explicitly listed in `server_only_checks`.

Spatial range fields export `x-clockwork.automatic` separately from creation
defaults and legacy omission. Null inherited overrides remain null; missing
imported fields stay missing on save. Automatic audio uses arena geometry,
not activation geometry; music keeps its arena audience. See [Sounds and music](Sounds-and-Music).

The schema handles portable types, ranges and structure. Server validation still
checks cutoff order, inherited attack budgets, reward quantity relationships,
geometry, addon availability, registry IDs and media contents. These remaining
checks are listed in `x-clockwork.runtime_checks`. A first experimental browser
editor now uses these definitions; it does not replace server validation. This
schema and automatic sound distance are included in stable 0.2.0 and beta.6. Installation and connected schema availability are separate. See
[Templates and presets](Templates-and-Presets#experimental-browser-editor).

## Settings map

| Area | Documented location or editor route | Guide |
| --- | --- | --- |
| Spawn | `spawn`; `/boss setspawn <template>` | [Templates and presets](Templates-and-Presets) |
| Base attacks | `attacks.melee`, `attacks.sonic_boom` | [Combat and targeting](Combat-and-Targeting) |
| Targeting | `targeting`; phase/Attack-child overrides | [Combat and targeting](Combat-and-Targeting) |
| Health stages | `phases`; Manage phases | [Phases and subphases](Phases-and-Subphases) |
| Subphase pattern | Phase `subphases`, `subphase_order`, `roars`, `roar_between_subphases` | [Phases and subphases](Phases-and-Subphases) |
| Activation | `activation` | [Arenas and activation](Arenas-and-Activation) |
| Arena | `boss_bar.visibility_area` | [Arenas and activation](Arenas-and-Activation) |
| Beacon effects | `boss_bar.area_effects` | [Player support](Player-Support) |
| Fight health | `boss_bar.player_health`; Arena effects | [Player support](Player-Support) |
| Reusable potion | `boss_bar.reusable_potion`; Arena effects → Reusable potion | [Player support](Player-Support) |
| Appearance | `skin`; Skin preview / eyes | [Skins and face controls](Skins-and-Face-Controls) |
| Native mob volume | `sounds.mob_volume` | [Sounds and music](Sounds-and-Music) |
| Event sounds | `sounds.spawn`, `sounds.phase_change`, `sounds.death` | [Sounds and music](Sounds-and-Music) |
| Voice and music | Root `voice_lines` and `music` | [Sounds and music](Sounds-and-Music) |
| Darkness | `dormant_darkness`; `phases.<phase>.darkness` | [Darkness and visual effects](Darkness-and-Visual-Effects) |
| Glow | `warden_effects.color`; phase overrides | [Darkness and visual effects](Darkness-and-Visual-Effects) |
| Rewards | Root `loot`; Loot → Entry editor or Datapack table | [Loot](Loot) |

## Inheritance

The general combat chain is **Attack child → health phase → base settings**. Children can override movement speed, knockback resistance, follow range, melee, Sonic Boom, and targeting. Health, scale, Darkness, glow, boss-bar identity, and phase-transition effects remain health-phase concerns.

| Value | Meaning |
| --- | --- |
| Phase `scale: null` | Use the base scale. |
| Missing phase attack override | Use the base attack setting. |
| Null/missing phase targeting field | Use its base value. |
| Null/missing phase-change sound field | Use the shared phase-change sound field. |
| Phase-change sound `file: ""` | Mute that transition. |
| Explicit phase-change filename | Use that choice even if the file is missing; do not fall back automatically. |
| Null roar sound field | Inherit phase `roar.sound`, then base `attacks.roar.sound`. |
| Event/voice/custom-roar `range: 0` | Automatic arena/boss-bar radius or inclusive 3D box diagonal, capped at 512; no usable arena falls back to 32. |
| Omitted/null legacy base audio range | Keep 32 blocks; newly created files explicitly choose 0. |
| Registered core roar `action_settings.range` omitted/null | Use its declared Auto default 0. |
| Empty roar filename | Use the normal Warden roar. |
| Empty music filename | Disable encounter music. |

If an older file has no health/potion support sections, those features stay disabled. Missing loot stays disabled too. Opening and saving the file doesn't automatically turn on new features.

Fresh default templates have the Beacon effects master switch off, with individual level-I effect entries enabled. The six player-count presets have the master switch on with only Regeneration I enabled. Both enable the 100 HP fight-health floor, first-entry healing, and the default reusable potion.

## Numeric limits and units

| Setting | Documented range or default |
| --- | --- |
| Boss maximum health | 1–1,000,000 HP |
| Scale | 0.25–4.0; 1.0 is normal size |
| Health-phase count | 1–16 |
| Non-final phase cutoff | 0–100%, descending; equality advances |
| `attacks_before_next` | 1–1,000; default 3 |
| Recovery `duration_ticks` | 1–12,000; default 60 |
| Melee charge | 0–12,000 ticks; default 0 |
| Melee recovery | 0–12,000 ticks; default 4 |
| Sonic Boom charge | 0–1,000,000 ticks; bundled base default 40; 0 fires immediately |
| Sonic Boom recovery | 0–12,000 ticks; default 26 |
| Automatic `follow_range` | 0 selects arena sizing, capped at 256 blocks; unset arena falls back to 24 |
| Target switch chance | JSON 0–1 / GUI 0–100%; default 0.5 / 50% |
| `min_target_ticks` | Default 60 ticks; 0 disables the time gate |
| Target `min_attacks` / `max_attacks` | Defaults 1 / 4; max must be at least min |
| Arena/activation radius | 1–256 blocks, 3D |
| Selection box | Maximum 256 blocks per axis |
| Beacon-effect level | 1–5, using human-readable levels |
| Player minimum max health | 1–1,000 HP; default 100 |
| Potion `heal_hp` | 0–1,000 HP; default 20 |
| Potion `cooldown_seconds` | 0.05–600 seconds; default 15 |
| Potion `hunger_restored` / `saturation_restored` | 0–20 each; hunger must be an integer; defaults 20 / 20 |
| Loot entry count / key length | Maximum 32 entries; keys 1–48 lowercase letters, digits, underscores, or hyphens |
| Loot item ID | Registered non-air item ID, maximum 256 characters |
| Loot `min_count` / `max_count` | Inclusive integer quantities 1–64; min must not exceed max |
| Loot `chance` | File 0–1 / GUI 0–100%; independent rolls |
| Native mob volume | 0–1; default 0.25 |
| Voice chance | 0–1; default 0.25 |
| Voice volume / pitch / range | 0–4 / 0.5–2 / 0–512; new defaults 1 / 1 / 0 (automatic) |
| Custom-sound range | 0 uses arena radius/inclusive box diagonal; positive is manual, maximum 512; legacy omitted base value 32 |
| Music volume / fade | 0–4 / 0–10 seconds; default fade 2 seconds |
| Eye Scale X/Y | 0.5–4, rounded to 1–8 atlas pixels; default 1 gives 2×2 |
| Eye coordinates | Integers 0–15 in the editor; rendered X/Y clamp to 16 minus current width/height |
| Eyebrow coordinates | Integers 0–12; fixed 4×4 masks |
| Phase particle count | Capped at 128; default 128 at size 0.65 |

Ticks use game time. At normal server speed, 20 ticks is one second. Seconds-based audio limits and file byte limits are listed on [Sounds and music](Sounds-and-Music).

The target hold time can delay a forced switch beyond `max_attacks`. Minecraft's minimum melee interval can also stop a short cooldown from making attacks happen that quickly. The editor may accept a value without the fight running at exactly that interval.

## Local source work: preserve unknown number tokens

**Status:** the earlier unrun source-work note is superseded by the beta.9 candidate build and isolated checks. Core and local browser/API verification have progressed; that does not change older jars or certify a deployed website. See [the beta.9 validation record](Compatibility-and-Testing#local-tested-candidate-030-beta9) for exact scope and remaining limits. The local committed core rebuild is verified byte-identical to the accepted candidate; hosted beta rc.7 now declares beta.9 support, with gameplay and real-owner browser acceptance still separate.

Unknown values are kept exactly as written. The editor validates the fields it understands. A number token is the number's original text in the JSON file. Keeping an unknown token opaque means preserving that text without converting it, rounding it or doing arithmetic on it.

Keep **inspection** separate from **editing**. The core source patch inspects known comparison/constants/integer values within its existing bounds: raw number tokens up to 128 characters, normalized exponent magnitude at most 9,999, and defensive scale −9,999 through 10,127. Comparison guards keep enormous values from being expanded during inspection. It doesn't impose edit precision on an unedited legacy known value such as `1e-120`. Known numeric edits still use the existing 128-character, 64-significant-digit and scale −64 through 64 limits, plus the field's own range. Opaque unknown tokens use document budgets, not those arithmetic limits. Malformed JSON is still invalid; no silent data loss has been established.

This applies to standalone Import/Download and connected **Save draft** as well as **Publish draft**. The core-web parser reads the document before choosing the draft or publication path, so a browser-only fix wouldn't cover connected drafts. The source patch separates lexical template parsing through `parseDocument` from generic relay/control parsing, whose prior numeric guard stays in place. Keep unknown tokens and imported omission/null values intact across the template paths.

For health cutoffs, use the agreed [phase authoring rules](Phases-and-Subphases#local-source-work-phase-authoring-rules). Don't apply their defaults to unrelated addon values.

## Beta.9: maximum target time

`targeting.max_target_ticks` is an integer **0–12,000**, default **100**. At 20 TPS, 100 ticks is five seconds; 0 disables it. Missing/null base values use 100, phase overrides inherit base, and subphase overrides inherit the parent phase. Explicit 0 disables the limit at that scope.

This limit measures how long the boss has kept the same opponent. Charging a new attack doesn't restart it. When it expires, another eligible opponent can interrupt pending combat before the usual minimum/count/chance rules would allow a switch. If there's nobody eligible to switch to, the current attack continues. See [Combat and targeting](Combat-and-Targeting#beta9-maximum-target-time) for examples and reset rules.

## Naming and media limits

- Template identifiers: lowercase ASCII letters, digits, dots, underscores, or hyphens; no spaces.
- Media references: single lowercase filenames, no directory paths.
- Custom skin: PNG, exactly 128×128, at most 512 KiB.
- Event/voice sound: OGG Vorbis, at most 1 MiB minus 1 KiB and 30 seconds.
- Music: OGG Vorbis, at most 8 MiB minus 1 KiB and 10 minutes.
- Voice discovery: up to 64 valid files in the direct `voice-lines/` folder.

Use regular files inside the template's own folder. Linked template/media parents and linked files are rejected.

## Experimental action configuration

Stable 0.2.0 and beta.6 resolve a subphase's `type` through the registered action catalog. An addon introduces the mechanic; the template selects its ID and supplies its declared `action_settings` values. See [API reference](API-Reference) and [Lightning addon walkthrough](Lightning-Addon-Walkthrough).

Settings support numbers, booleans and bounded text/options. For registered actions, `action_settings` is optional: leave it out or use `{}` for the declared defaults. If present, it must be an object, not `null`, an array or a scalar. Within that object, missing or `null` declared scalar fields use their defaults. Native combat inheritance stays separate; a custom action does not inherit another action's settings.

Unknown setting keys survive saves but are not exposed as arbitrary controls or execution settings. Missing action IDs fail validation. Client catalog metadata is virtual and is not written into templates. Switching Type replaces `action_settings` with the new mechanic's defaults.

Existing legacy `attack` and `recovery` types keep their original root-level `attacks_before_next` and `duration_ticks` fields. For namespaced core IDs, those values belong inside `action_settings`. Generated comments and the editor show each registered field's description, default and limits.

**Build.14 development:** the delivered Effect definitions include the shared
`particle_emission`, `particle_motion`, `particle_lifetime`, `particle_program`
and conditional `native_particle` groups, plus separate explosion-particle
groups. The earlier awaiting-delivery status is superseded. Explicit saved
values remain; omitted spread/speed/offset defaults follow the surface without
extra drift. See [the current field groups and limits](Effects-API#build14-particle-movement-and-editor-reference).
This does not change the released 0.2.2 or separate 0.3.0 beta baseline.

## Development preview: encounter PvP protection (0.3.0-beta.1)

Partial example:

```json
{
  "boss_bar": {
    "pvp_protection": { "enabled": true }
  }
}
```

This boolean is encounter-wide, not a phase/subphase override. Missing/null
sections or missing/null `enabled` mean disabled; new files explicitly use true.
The schema exports creation true separately from omitted false. String values
such as `"true"` are rejected by editors; use a JSON boolean. `/boss reload`
applies edits to loaded bosses. It uses `boss_bar.visibility_area`, not the
activation trigger. See [Player support](Player-Support#development-preview-encounter-pvp-protection-030-beta1).

## Development source: eyebrow expressions and combat events

The later source adds fields under `skin.glowing_eyebrows`. They are packaged
in local checkpoint **0.3.0-beta.6**, not deployed. See [Skins and face controls](Skins-and-Face-Controls) for the
editor workflow, example and current validation limits.

- `expression`: angry (default), neutral, curious or sad.
- `left_rotation`, `right_rotation`: whole degrees -45–45, default 0; positive clockwise.
- `events.enabled`: false by default; missing/false preserves the static face.
- `events.melee`, `sonic_boom`, `roar`, `hurt`, `target_change`: each holds
  `expression` (inherit, a named shape, or random) and nullable left/right rotation overrides.
  Inherit always means the base shape; null angles use the base angles, not a previous event.
- `events.hit_duration_ticks` / `target_duration_ticks`: 1–12000, default 20.
- `events.hit_cooldown_ticks` / `target_cooldown_ticks`: 0–12000, default 20.
- `events.random_between_attacks`: false by default; when enabled, resting
  expressions roll once after a completed melee swing/sonic beam.
- `events.random_pool`: angry/neutral/curious/sad booleans, default true; all false uses base.

Hit overrides attack/roar, then new target, then rest. Expiry reuses the ten-tick
watcher and may add up to nine game ticks. These fields affect glow appearance
only. All seven bundled presets include disabled event defaults; existing omitted
settings keep the legacy look. Native fixture/editor/atlas checks passed in
beta.6 at its earlier checkpoint. Hosted rc.7 now declares beta.6 and beta.9 support; real multiplayer and core installation remain separate from that website deployment. See [Compatibility and testing](Compatibility-and-Testing).

Announcement cooldown is normalized from the supplied literal 10 to its
existing native effective 20-tick minimum. The native rule and actual encounter
timing stay unchanged; this makes the files satisfy the existing editor schema.

</details>
