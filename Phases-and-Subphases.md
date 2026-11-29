# Phases and subphases

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Open **Phase moves** to decide what the boss does during that phase, using
sequential or passive actions. Shared sequences expand into stable entries,
so a boss-specific patch keeps following its entry. Attack animations inherit
from the boss, then the phase, then the active move or resolved sequence entry. [Moves and sequences](Moves-and-Sequences)
covers the current workflow and [attack bindings](Saved-Models-and-Animations#attack-animation-bindings)
explains presentation choices.


<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Build.14: author with Move sequence

In current development, **Move sequence** is the editor name for a phase's
subphase sequence. **+ Add move** opens **Choose a move**, with Saved, Built-in
and Addons categories. Ordinary Combat/Recovery/Roar/Burrow, built-in Effect and
Summon, and installed addon actions use this one route. Saved choices link to a
reusable library move; direct choices store action settings on the entry.

Order the entries, Save the boss and Reload saved for loaded encounters.
An entry's supported target/damage options affect this use; **Customize for this
boss** applies to every use of the linked move on that template. Shared-library
edits can affect multiple bosses. [Moves and sequences](Moves-and-Sequences)
explains those scopes; [the fireball tutorial](Making-a-Tracking-Fireball)
shows a complete example.

The file still uses `subphases`; the UI label isn't a key migration. Explicit
Roar moves are used in the newer development sequence, while older stable roar
interlude rules below describe their original version. Installing an addon or
creating a move doesn't silently insert it into existing phases.

Use **health phases** to change the fight as the boss loses or gains HP. Inside each phase, **subphases** let you arrange attacks and Recovery periods into a sequence, with optional **roar interludes** between them.

## Health phases

Open **Manage phases** in the [editor](In-Game-Editor). You can add, remove, and reorder **1–16** health stages. The order in the file is the order used in the fight.

For each stage except the last, choose the HP percentage where the boss moves to the next one. Use **0–100%**, going from highest to lowest in fight order. If you set 75%, the boss changes phases as soon as it reaches exactly 75%. The last stage covers whatever HP is left and doesn't need a cutoff.

| Default phase | Health range |
| --- | --- |
| ANNOYED | Above 75% |
| AGITATED | Above 50%, up to 75% |
| ENRAGED | Above 25%, up to 50% |
| FURY | 25% or less |

Each phase can have its own movement speed, knockback resistance, follow range, scale, melee, Sonic Boom, targeting, glow color, Darkness and phase-transition effects. New phases start with the base settings, so you only need to change the parts you want to behave differently. Set phase scale to `null` to use the top-level scale.

Adding a new final phase gives the previous final stage a cutoff halfway below the preceding cutoff. Other cutoffs stay unchanged. Reordering may require adjusting cutoffs before the editor accepts a Save.

## Local source work: phase authoring rules

**Status:** these authoring rules are included in the beta.9 candidate source and its isolated validation work. The native schema resolves explicit `null` and missing cutoffs virtually rather than rejecting nullable editor choices. Earlier stable/beta jars keep their own behavior; local source/tests do not update a hosted site. See [the beta.9 validation record](Compatibility-and-Testing#local-tested-candidate-030-beta9).

Walk through the phases in file order, starting with an effective previous cutoff of **100**. For each non-final phase:

- An explicit cutoff must be **0–100** and no greater than the effective previous cutoff. Equal cutoffs are allowed; don't reject them just because the values aren't strictly decreasing.
- If the cutoff is omitted or `null`, calculate the native fallback `100 * (N - index - 1) / N`, where `N` is the number of phases and `index` starts at zero. Clamp it to **0 through the effective previous cutoff**.
- Use that result as the effective previous cutoff for the next check. Keep the original omission or `null` in the document; calculating a fallback doesn't mean writing it into the file.

Cutoff bounds are checked exactly before ordering. Ordering then uses Minecraft's native double precision—the precision used to represent the values in the fight. Very close decimals that round to the same native value count as a tie, while their original text stays unchanged. Other numeric comparisons stay exact. Negative zero is normalized only in the virtual clamp bound, not in the saved value.

For example, in a four-phase fight, **75 → missing → 60** fails this authoring check. The missing second cutoff resolves to **50**, so the following **60** rises above it. **75 → 75** is allowed. The final phase still covers the remainder and doesn't need a cutoff.

This is an **authoring rejection**, not a claim that the gameplay loader rejects the same hand-edited file. The loader can normalize hand-edited inputs. Keep editor/save validation and runtime normalization separate when describing a failure.

## Attack subphases

Open a phase, then **Subphases**. An Attack subphase starts with that phase's settings, falling back to the base settings where needed. You can override movement speed, knockback resistance, follow range, melee, Sonic Boom, and targeting.

Subphases don't have their own health thresholds, and you can't nest more children inside them. Health, scale, Darkness, glow, boss-bar identity, and phase-change effects stay under the health phase's control.

`attacks_before_next` accepts **1–1,000**, with a default of **3**. It counts completed attacks:

- Completed melee swings count, including blocked swings.
- Fired Sonic Booms count.
- Cancelled wind-ups and disabled/cooldown-rejected attempts do not count.

An attack can count toward the sequence without hurting anyone. For example, a completed swing still counts when it's blocked. Voice lines only roll after a successful hit.

## Sequence order

Set `subphase_order` to:

- `sequential`: follow file order, then loop.
- `random`: shuffle the children, run each once, then reshuffle. With at least two children, the round boundary avoids an immediate repeat.

Missing or empty `subphases` keeps ordinary phase behavior. Entering a different health phase, reloading templates, or reloading the entity resets the attack sequence and roar cycle. Sequential starts at its first child; random starts with a fresh shuffle.

## Recovery

Set a child to `type: "recovery"` for a pause. `duration_ticks` accepts **1–12,000**, default **60 ticks**, or **3 seconds** at normal server speed.

Recovery pauses attacks and navigation. Native sensors, cooldown expiry, physics, and health-phase selection continue. A health-phase change or reload cancels the old pause. Your combat settings stay saved if you want to switch back to Attack, but they don't apply during Recovery.

This partial template shows an ordered attack/rest/attack pattern:

```json
{
  "phases": {
    "annoyed": {
      "subphase_order": "sequential",
      "subphases": {
        "heavy": { "type": "attack", "attacks_before_next": 3 },
        "rest": { "type": "recovery", "duration_ticks": 60 },
        "light": { "type": "attack", "attacks_before_next": 5 }
      }
    }
  }
}
```

Merge these fields into the matching section of your existing template. This is a partial example, so don't use it to replace the whole configuration.

## Roars between entries

Open **Roars between** inside the phase. Roars have their own list. With `roar_between_subphases: true` and a nonempty `roars` list, an interlude runs after every child, including Recovery and the loop boundary. The first child starts without a preceding roar.

The roar waits for attack recovery, pauses attacks, uses Minecraft's roughly **84-tick** animation, plays its selected sound once, and starts the next child. Disable interludes or empty the roar list to skip them.

- Sequential order cycles the roar list independently: one repeats, two alternate, and a shorter list wraps.
- Random order chooses a roar independently at every transition. Repeated roars are allowed.
- Null sound fields inherit the phase's `roar.sound`, then base `attacks.roar.sound`.
- An empty filename uses the normal Warden roar.
- A custom filename with volume `0` gives a silent roar animation.

Place custom roar OGG files in the template's `sounds/` folder. The normal [event audio limits](Sounds-and-Music) apply.

## A heavy and light pattern

This partial template alternates two heavy swings and four light swings, with the same roar between them:

```json
{
  "phases": {
    "annoyed": {
      "subphase_order": "sequential",
      "roar_between_subphases": true,
      "subphases": {
        "heavy": {
          "type": "attack",
          "attacks_before_next": 2,
          "melee": {
            "enabled": true,
            "damage": 60,
            "charge_time_ticks": 20,
            "recovery_time_ticks": 12,
            "cooldown_ticks": 60
          },
          "sonic_boom": { "enabled": false }
        },
        "light": {
          "type": "attack",
          "attacks_before_next": 4,
          "melee": {
            "enabled": true,
            "damage": 15,
            "charge_time_ticks": 3,
            "recovery_time_ticks": 4,
            "cooldown_ticks": 20
          },
          "sonic_boom": { "enabled": false }
        }
      },
      "roars": {
        "warning": {
          "sound": { "file": "roar.ogg", "volume": 1, "pitch": 1, "range": 32 }
        }
      }
    }
  }
}
```

For cooldown and in-flight attack behavior, continue to [Combat and targeting](Combat-and-Targeting).

## Experimental registered actions

Stable 0.2.0 and beta.6 accept registered action IDs as a subphase's Type. The API remains experimental revision 1; older 0.1 jars lack it. See [Addon API](Addon-API) for scope and compatibility.

| Core action ID | Behavior |
| --- | --- |
| `clockwork_bosses:combat` | Both phase-enabled native attacks. |
| `clockwork_bosses:melee` | Native melee only. |
| `clockwork_bosses:sonic_boom` | Native beam only; disallowed melee cannot block close-range beams. |
| `clockwork_bosses:recovery` | Timed movement/attack pause. |
| `clockwork_bosses:roar` | One native roar with optional sound. |
| `clockwork_bosses:burrow` | Dig, wait underground, emerge near the target, then advance. |

Legacy `attack` and `recovery` types still accept their original root-level budget/duration fields. For namespaced actions, `action_settings` is optional: leave it out or use `{}` for the declared defaults. If present, it must be an object, not `null`, an array or a scalar. Missing/null declared scalar values use that action's defaults, not another action's settings. Returning complete advances the existing order and roar-interlude system; no new subphases are inserted into existing templates automatically.

## Experimental burrow and emerge

Burrow pauses native attacks/navigation, starts a 40-tick digging pose, hides the boss below its saved surface, waits `underground_ticks`, then resolves the eligible target's latest position. An unavailable target falls back to an eligible arena player under the existing targeting policy; it does not force a switch away from a still-valid current target.

One bounded search checks up to eighty nearby floor candidates. It checks loaded chunks, scaled standing dimensions, arena/world-border limits, native walkable terrain, solid support, collision and liquids. With no eligible player, no safe spot or a vetoed replacement target, the boss emerges at its starting surface. It destroys no blocks and loads no chunks for this search.

`underground_ticks` accepts 1–12,000 and defaults to 60. That's how long the boss waits underground; digging and emerging take additional time. `depth` accepts 1–32 blocks and defaults to 5. It increases automatically for a scaled boss, up to the 32-block cap.

The boss faces its accepted target and performs native emergence. Put a combat entry next to attack afterward; a configured recovery or roar next still runs as configured. Attack cooldowns and other mods' target-assignment vetoes remain relevant.

Radius arenas retain their saved surface anchor while the entity is underground, so burial does not temporarily drop membership, support or music. After relocation, that radius follows the new surface. Cleanup and save/restart recovery retain the latest committed surface and restore the original flags, rather than undoing a completed relocation.

This partial object shows burrow followed by ordinary combat without a roar interlude:

```json
{
  "phases": {
    "annoyed": {
      "subphase_order": "sequential",
      "roar_between_subphases": false,
      "subphases": {
        "relocate": {
          "type": "clockwork_bosses:burrow",
          "action_settings": { "underground_ticks": 60, "depth": 5 }
        },
        "attack_target": {
          "type": "clockwork_bosses:combat",
          "action_settings": { "attacks_before_next": 3 }
        }
      }
    }
  }
}
```

Burrow is included through the experimental action catalog in stable 0.2.0 and beta.6. Keep terrain, scale, interruption, save/restart and moving-radius playtests tied to the exact installed build; old 0.1 results do not verify this action. See [Compatibility and testing](Compatibility-and-Testing) and [the playtest checklist](Playtest-Checklist).


## Beta.12: voice lines and explicit roars

These core features require **0.3.0-beta.12 on server and modded clients**. They are not added to the released 0.2.2 core. The 0.2.2 addon pack contains the combat changes only.

Every subphase has an optional `voice_line` object next to `type` and `action_settings`. Its file is a lowercase OGG Vorbis basename in that template's `sounds/` folder, separate from the random hit `sounds/voice-lines/` catalog. The cue is attempted once when the action starts, not once per target/strike/volley. Blank `file` disables it. `volume` is 0-4 (default 1), `pitch` 0.5-2 (default 1), and `range` 0-512 (default 0, automatic arena sound distance). Missing/null values use these declared defaults, not parent-phase values.

```json
{
  "type": "clockwork_lightning_example:lightning",
  "voice_line": {"file": "lightning.ogg", "volume": 1, "pitch": 1, "range": 0},
  "action_settings": {"target_mode": "random", "target_count": 2, "strike_count": 3}
}
```

The cue uses the existing validated audio cache, native volume controls and bounded media delivery. It shares the boss's one-voice gate: a boss already speaking skips a new cue rather than overlapping. Pending file/delivery work is cancelled when its action closes; a clip already playing may finish. No filesystem read or directory scan runs in the action's tick.

Automatic **Roar between** controls and interludes are removed in beta.12. Add an explicit **Roar** subphase wherever it belongs in the sequence, then set **Action settings -> Sound filename**, volume, pitch and range. A blank roar filename keeps the native roar. Legacy `roar_between_subphases` and separate `roars` data are preserved on save/export but ignored by this beta; they are not silently converted or deleted. Existing 0.2.2 behavior is unchanged.

Native editor definitions and the exported schema include these fields. The separately hosted beta Workshop needs the matching schema, controls and compatibility metadata before it can be claimed ready for beta.12; its handoff is prepared separately. No website deployment is part of this source update.

This section describes an uncommitted beta.12 candidate. Earlier published-version behavior and historical checks elsewhere on this page apply to their original versions. Current compilation/package evidence and unrun native acceptance are recorded with the candidate.

</details>
