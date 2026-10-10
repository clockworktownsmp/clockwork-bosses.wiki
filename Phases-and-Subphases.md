# Phases and subphases

**Health phases** decide how the boss behaves as its health changes. **Subphases** run attack or Recovery entries inside the current health phase. Optional **roar interludes** play between those entries.

## Health phases

Open **Manage phases** in the [editor](In-Game-Editor). You can add, remove, and reorder **1–16** health stages. File insertion order is fight order.

Every non-final stage needs a descending leaving-health cutoff from **0–100%**. Equality advances to the next stage. The final stage handles the remaining health and has no cutoff.

| Default phase | Health range |
| --- | --- |
| ANNOYED | Above 75% |
| AGITATED | Above 50%, up to 75% |
| ENRAGED | Above 25%, up to 50% |
| FURY | 25% or less |

A phase can override movement speed, knockback resistance, follow range, scale, melee, Sonic Boom, targeting, glow color, Darkness, and phase-transition effects. New phases inherit base settings until you override them. A phase scale of `null` inherits the top-level scale.

Adding a new final phase gives the previous final stage a cutoff halfway below the preceding cutoff. Other cutoffs stay unchanged. Reordering may require adjusting cutoffs before the editor accepts a Save.

## Attack subphases

Open a phase, then **Subphases**. An Attack child inherits its parent phase, then the base configuration. It can override movement speed, knockback resistance, follow range, melee, Sonic Boom, and targeting.

Children have no health thresholds and cannot contain more children. Health, scale, Darkness, glow, boss-bar identity, and phase-change effects stay under the health phase's control.

`attacks_before_next` accepts **1–1,000**, with a default of **3**. It counts completed attacks:

- Completed melee swings count, including blocked swings.
- Fired Sonic Booms count.
- Cancelled wind-ups and disabled/cooldown-rejected attempts do not count.

A hit does not have to deal damage to advance the sequence. Voice-line rolls use a different rule: they require a successful hit.

## Sequence order

Set `subphase_order` to:

- `sequential`: follow file order, then loop.
- `random`: shuffle the children, run each once, then reshuffle. With at least two children, the round boundary avoids an immediate repeat.

Missing or empty `subphases` keeps ordinary phase behavior. Entering a different health phase, reloading templates, or reloading the entity resets the attack sequence and roar cycle. Sequential starts at its first child; random starts with a fresh shuffle.

## Recovery

Set a child to `type: "recovery"` for a pause. `duration_ticks` accepts **1–12,000**, default **60 ticks**, or **3 seconds** at normal server speed.

Recovery pauses attacks and navigation. Native sensors, cooldown expiry, physics, and health-phase selection continue. A health-phase change or reload cancels the old pause. Hidden combat settings remain saved for switching back to Attack, but do not apply during Recovery.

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

Merge example fields into the matching section of your existing template. Do not replace a complete configuration with a partial example.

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
