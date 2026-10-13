# Player support

Open **Arena effects** in the editor to choose **Beacon effects**, **Fight health**, and **Reusable potion**. You can turn each one on or off separately.

Enabled support starts after activation for players inside the boss-bar arena, including during emergence and for late arrivals. Fresh default templates and the six player-count presets enable the 100 HP fight-health floor, first-entry healing, and the reusable potion. Their Beacon effects defaults differ, as shown below. Older files missing the relevant sections remain disabled until you enable them.

## Beacon effects

The supported effects are **Speed, Jump Boost, Regeneration, Strength, and Resistance**. You can't add Haste through these settings.

- **Fresh default templates:** the master switch is off; individual effect entries are enabled at level I. Turn on the master switch and adjust the individual entries for your encounter.
- **Six player-count presets:** the master switch is on, with only Regeneration I enabled.

Set `boss_bar.area_effects.enabled` to `true`, then enable the effects you want with a human-readable `level` from **1–5**. Level 1 means I. Resistance V prevents all damage that native Resistance can reduce.

This partial template enables Regeneration I only:

```json
{
  "boss_bar": {
    "area_effects": {
      "enabled": true,
      "speed": { "enabled": false, "level": 1 },
      "jump_boost": { "enabled": false, "level": 1 },
      "regeneration": { "enabled": true, "level": 1 },
      "strength": { "enabled": false, "level": 1 },
      "resistance": { "enabled": false, "level": 1 }
    }
  }
}
```

Eligible players receive native infinite-duration effects with icons and no particle cloud. Leaving clears only this mod's grants, normally within the existing **10-tick** arena check. Grants also end on player death/disconnect/respawn and boss death/removal/unload/shutdown.

Overlapping active arenas use the strongest configured level. Leaving one arena preserves contributions from another.

Existing potions, beacons, and other mods' effects of the same type take precedence, even if weaker. The area grant resumes when the external effect ends, or after effects are cleared while the player remains eligible. Cleanup preserves those external effects and respects other mods' Fabric permission callbacks.

## Fight health

`boss_bar.player_health.minimum_max_health` accepts **1–1,000 HP** and defaults to **100 HP**. This sets a floor for maximum health; it doesn't add an extra 100 HP. If equipment already gives a player 100 or more maximum HP, that value still applies.

This partial template enables the default health floor and first-entry heal:

```json
{
  "boss_bar": {
    "player_health": {
      "enabled": true,
      "minimum_max_health": 100.0,
      "heal_on_first_entry": true
    }
  }
}
```

`heal_on_first_entry` defaults to `true`: full heal once per player per encounter, including late arrivals. Re-entry, reconnect, and reload do not grant another first-entry heal.

The boss saves a ledger of up to **4,096 player UUIDs**. If it fills, additional players still receive the health floor and potion but no initial heal.

Players keep the same health percentage when the floor changes later or they leave and re-enter the arena. A player leaving with **50/100 HP** returns to **10/20 HP** if their normal maximum is 20. Cleanup removes only this mod's named modifier, leaving base, armor, and other modifiers intact.

Overlapping encounters use the highest health floor.

## Reusable potion

Settings live under `boss_bar.reusable_potion`:

| Field | Allowed value | Default |
| --- | --- | --- |
| `enabled` | `true` or `false` | `true` in fresh defaults and the six player-count presets |
| `heal_hp` | 0–1,000 HP | 20 |
| `cooldown_seconds` | 0.05–600 seconds | 15 |
| `hunger_restored` | Integer 0–20 | 20 |
| `saturation_restored` | 0–20 | 20 |

This partial template uses the default potion policy:

```json
{
  "boss_bar": {
    "reusable_potion": {
      "enabled": true,
      "heal_hp": 20,
      "cooldown_seconds": 15,
      "hunger_restored": 20,
      "saturation_restored": 20
    }
  }
}
```

The potion heals up to the player's maximum HP, restores hunger up to 20, and restores saturation up to the resulting hunger. Normal potion drinking time applies.

The cooldown starts on **successful completion**, uses game time, is shared by copies and overlapping encounters, and survives re-entry, reconnect, and respawn. The server checks the exact current arena both when drinking starts and when it finishes. Leaving before completion does not bypass that check.

When encounters overlap, the mod chooses one complete potion policy: highest healing, then a stable boss-UUID tie break. Doses don't stack, and it doesn't combine the best setting from each policy.

## Offhand and inventory behavior

If the offhand is occupied, its item moves into a free inventory slot when the potion is granted. If the inventory is full, the player gets instructions instead of the potion.

On exit, the original item returns only if its displaced stack is untouched and the offhand is empty. Moving or changing that personal item during the fight leaves it where the player put it. The mod does not overwrite a new offhand item or duplicate the old one.

Owned bottles are removed on arena exit, death, disconnect, and encounter cleanup. Dropped bottles are discarded. Copies stored in containers are not found by a global scan; they remain owner-locked and unusable outside an active arena.

When testing a pack with equipment or inventory mods, check a full inventory, moved/changed offhand items, death, reconnect, and overlapping arenas. Those cases check whether items and support are handled correctly through the fight, beyond whether the potion heals.

## Development source: potion death and grave recovery

The later source fixes a confirmed Universal Graves timing issue. The grave
saved the inventory before the old death cleanup ran, so reclaiming items after
the encounter ended could return the fight potion.

Cleanup now runs just before Minecraft handles a confirmed player's death loot.
It removes temporary inventory/cursor bottles and restores the unchanged
personal offhand before the grave captures it. All of that player's potion
grants end; other players keep theirs. A successful totem or a mod canceling
death keeps the potion. Real death with keepInventory still removes it.

Existing graves are not scanned or rewritten. If an older grave returns a saved
fight bottle, attempting to use it without a current potion grant removes it
and any inventory/cursor copies. Ordinary potions and personal items remain.
Reconnect cleanup also removes stored inventory copies.

No extra tick check or grave dependency was added. The supplied Universal Graves
3.13.0+26.3 was tested through actual death, native respawn and grave recovery
after boss removal. All 33 native tests passed with and without the supplied
server pack. This fix is source only; it has not been packaged or deployed.
See [current verification](Compatibility-and-Testing#development-source-potion-death-and-grave-recovery).

## Development source: removal and schema review

`/boss remove` now also releases potion grants by boss UUID when the loaded
entity has no runtime state. A one-time command-boundary pass removes copied or
restored fight bottles from online inventories/cursors when those players have
no remaining potion grant. Another active encounter retains its grant. Personal
items are preserved; world containers are not scanned. No recurring check was added.
Cleanup sends Minecraft's full inventory state, including offhand/cursor, so it
can correct a stale client slot cache instead of relying only on changed slots.
The orphan pass sends nothing to unaffected players. Isolated native tests pass;
the reported real client's display still needs a retest with a newly packaged jar.
This source change is not in the previously supplied optional-client test jar.
