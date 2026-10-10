# Configuration reference

This page collects the documented locations, inheritance rules, and limits for 0.1. The generated `template.json` comments and editor field descriptions provide the field-by-field guide for the installed build.

## File format

Active templates live at:

```text
config/clockwork-bosses/boss-templates/<template>/template.json
```

The file supports JSON with `//` comments through Gson. Strict JSON also works. Generated note blocks group explanations above each section. Saves preserve unknown values and regenerate comments, so hand-written comment wording is not retained exactly.

The JSON examples in this wiki are valid **partial objects**. Merge their fields into the named sections of an existing template; they are not complete replacement templates.

Use **Save** for editor changes, then **Reload saved** to apply saved templates to loaded bosses. For external file edits, use `/boss reload`. Neither action loads a new jar.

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
| Empty roar filename | Use the normal Warden roar. |
| Empty music filename | Disable encounter music. |

Missing health/potion support sections in older files stay disabled. Missing loot stays disabled. Do not assume that opening and saving an old file enables newly introduced features.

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
| Voice volume / pitch / range | 0–4 / 0.5–2 / 1–128 blocks; defaults 1 / 1 / 32 |
| Music volume / fade | 0–4 / 0–10 seconds; default fade 2 seconds |
| Eye Scale X/Y | 0.5–4, rounded to 1–8 atlas pixels; default 1 gives 2×2 |
| Eye coordinates | Integers 0–15 in the editor; rendered X/Y clamp to 16 minus current width/height |
| Eyebrow coordinates | Integers 0–12; fixed 4×4 masks |
| Phase particle count | Capped at 128; default 128 at size 0.65 |

Ticks use game time. At normal server speed, 20 ticks is one second. Seconds-based audio limits and file byte limits are listed on [Sounds and music](Sounds-and-Music).

The target time gate can postpone forced rotation beyond `max_attacks`. Minimum native melee scheduling can also prevent a small configured cooldown from producing equally fast attacks. Numeric validity and actual combat timing are different things.

## Naming and media limits

- Template identifiers: lowercase ASCII letters, digits, dots, underscores, or hyphens; no spaces.
- Media references: single lowercase filenames, no directory paths.
- Custom skin: PNG, exactly 128×128, at most 512 KiB.
- Event/voice sound: OGG Vorbis, at most 1 MiB minus 1 KiB and 30 seconds.
- Music: OGG Vorbis, at most 8 MiB minus 1 KiB and 10 minutes.
- Voice discovery: up to 64 valid files in the direct `voice-lines/` folder.

Linked template/media parents and linked files are rejected. Use regular files inside the owning template folder.
