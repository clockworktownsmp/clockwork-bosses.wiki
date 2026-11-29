# Player support

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

The reference below retains earlier version-specific details. For this beta's
current editor and transferable assets, start with [Libraries](Libraries-and-Assets),
[the editor](In-Game-Editor) and [portable boss projects](Portable-Boss-Projects).
Use the installed build's schema, action catalog and permission checks when
authoring or integrating an addon. The action API remains experimental and
requires exact-core compatibility. [Testing](Compatibility-and-Testing)
records the current beta evidence and its limits.


<details>
<summary>Earlier version reference and checkpoint notes</summary>

Want to balance a fight around 100 HP without working out how to give everyone 100 HP yourself? Open **Arena effects** and set up **Fight health**. You can also give players **Beacon effects** and a **Reusable potion**, with a separate switch for each.

Once the boss activates, players inside its boss-bar arena get the support you've enabled. That includes players there during emergence and anyone who joins the fight late.

New default templates and the six player-count presets start with a 100 HP fight-health floor, healing on first entry, and the reusable potion enabled. Their Beacon effects defaults are different; see below. If an older file is missing these sections, you still need to enable them yourself.

## Beacon effects

The supported effects are **Speed, Jump Boost, Regeneration, Strength, and Resistance**. You can't add Haste through these settings.

- **Fresh default templates:** the master switch is off; individual effect entries are enabled at level I. Turn on the master switch and adjust the individual entries for your encounter.
- **Six player-count presets:** the master switch is on, with only Regeneration I enabled.

Set `boss_bar.area_effects.enabled` to `true`, then choose the effects you want. Use a `level` from **1–5**: level 1 is I. Resistance V prevents all damage that Minecraft's Resistance can reduce, so keep that in mind when tuning the fight.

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

Eligible players get Minecraft's infinite-duration effects, with icons and no particle cloud. When they leave, the mod removes only the effects it granted, normally on the existing **10-tick** arena check. Those grants also end on player death/disconnect/respawn and boss death/removal/unload/shutdown.

If arenas overlap, players get the strongest configured level. Leaving one arena won't remove support they're still getting from another.

Effects from potions, beacons, and other mods take priority over the arena's effect of the same type, even if they're weaker. When that effect ends, the arena effect can resume. It can also resume after effects are cleared, as long as the player is still eligible. Cleanup leaves those outside effects alone and respects other mods' Fabric permission callbacks.

## Fight health

`boss_bar.player_health.minimum_max_health` accepts **1–1,000 HP** and defaults to **100 HP**. It raises a player's maximum to at least that amount. It doesn't add another 100 HP on top, and it won't lower a maximum that equipment already raised to 100 or more.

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

The boss remembers up to **4,096 player UUIDs** for first-entry healing. If that record fills up, additional players still get the health floor and potion, but no initial heal.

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

This partial template uses the default potion settings:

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

The cooldown starts when you **finish drinking successfully** and uses game time. Bottle copies and overlapping encounters share it, and leaving/re-entering, reconnecting or respawning won't reset it. The server checks the current arena when you start drinking and again when you finish, so leaving halfway through doesn't bypass the arena requirement.

If encounters overlap, the mod uses the potion settings from the boss with the highest healing amount. Ties are resolved consistently by boss UUID. You don't get stacked doses or a super-potion made from the best settings of every boss.

## Offhand and inventory behavior

**Stable 0.2.0:** the earlier potion policy can temporarily displace the offhand item and owns its restoration. The beta policy below leaves personal equipment in place; do not apply that beta guarantee to the stable jar.

**Local beta.6 (introduced in beta.2):** if your offhand is empty and usable, the bottle goes there. If it isn't, the potion goes into a free inventory slot so you can drink it from your main hand. If your inventory is full, you won't get a bottle; you'll get a message explaining that you need to free a slot and reenter. The mod won't move, overwrite, or drop your equipment to make room.

Better Combat's two-handed weapons can report an empty offhand while a shield is still stored there. Placement and cleanup read actual backing inventory, and one optional weapon lookup also avoids empty-but-unusable hands. No personal-item restoration snapshot is needed because equipment stays in place. This replaces the released 0.2.0 displacement behavior; it is not deployed yet.

Owned bottles are removed on arena exit, death, disconnect, and encounter cleanup. Dropped bottles are discarded. Copies stored in containers are not found by a global scan; they remain owner-locked and unusable outside an active arena.

### Beta.12 companion: bottle after drinking

The matching current beta.12 client companion now keeps a marked reusable fight
potion after a completed drink in either hand, matching the full client. The
server still approves healing, hunger and cooldowns; client handling does not
grant doses. The server also sends its actual inventory after completion so
vanilla/older clients can correct a predicted glass bottle. It does not recreate
items after an encounter has ended. Ordinary potions retain normal consumption.

This is a local build correction. No new native/multiplayer tests were run;
check main/offhand drinking, cooldown reuse, interruption and arena exit in game.

When testing a pack with equipment or inventory mods, check a full inventory, moved/changed offhand items, death, reconnect, and overlapping arenas. Those cases check whether items and support are handled correctly through the fight, beyond whether the potion heals.

## Development source: potion death and grave recovery

The later source fixes a confirmed Universal Graves timing issue. The grave
saved the inventory before the old death cleanup ran, so reclaiming items after
the encounter ended could return the fight potion.

Cleanup runs just before Minecraft handles a confirmed player's death loot.
It removes temporary inventory/cursor bottles. Stable 0.2.0 also restores the unchanged displaced personal offhand before the grave captures it; beta.6 keeps personal equipment in place throughout. All of that player's potion
grants end; other players keep theirs. A successful totem or a mod canceling
death keeps the potion. Real death with keepInventory still removes it.

Existing graves are not scanned or rewritten. If an older grave returns a saved
fight bottle, attempting to use it without a current potion grant removes it
and any inventory/cursor copies. Ordinary potions and personal items remain.
Reconnect cleanup also removes stored inventory copies.

No extra tick check or grave dependency was added. The supplied Universal Graves
3.13.0+26.3 was tested through actual death, native respawn and grave recovery
after boss removal. All 33 native tests passed with and without the supplied
server pack. That is historical verification of the earlier fix, now included in stable 0.2.0. It does not establish actual gravestone integration with beta.6 and Better Combat.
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
This cleanup is included in stable 0.2.0 and beta.6; the older optional-client test jar predates it.

## Development preview: encounter PvP protection (0.3.0-beta.1)

Set `boss_bar.pvp_protection.enabled` per template. New templates and bundled
presets explicitly enable it; absent/null legacy settings disable it. Opening
or saving an older file does not opt it in. The native editor places the toggle
under **Arena effects → PvP protection**. The separate website candidate has
**Arena & players → PvP protection**; its update has not been published yet.

Protection starts on activation, including emergence, inside the boss-bar
arena's box or moving radius. If either player is inside any protected active
encounter, player-caused harm is blocked in both directions. Exiting or ending
the encounter takes effect immediately, without waiting for the support watcher.
Overlapping encounters retain their own protection independently.

Melee, sweeps, owned projectiles, Channeling lightning, harmful splash/lingering potions and attributed
blast damage/knockback are covered. Boss/environmental harm, self-inflicted harm,
helpful buffs/healing and authorized `/effect` commands remain native.
Pre-existing effects are not purged. Placed fire/lava and other hazards without
native player attribution remain environmental. This is encounter protection,
not a general claim that every third-party mod supplies sufficient attribution.

It adds no tick listener or persistent player membership cache. Native harm
events use fresh compiled arena geometry. Projectile/cloud/TNT UUID attribution
survives owner logout/save/read while matching the native owner. Effect-call
context is released even when a callback throws. The existing support watcher,
fight-health floor and potion placement behavior are unchanged.

This preview is separate from the 0.2.0 release/checkpoint and is not deployed.
See [verification and limits](Compatibility-and-Testing#development-preview-encounter-pvp-protection-030-beta1).


## Development preview: basic Better Combat compatibility (0.3.0-beta.2)

Normal native drinking, interruption, owner/arena validation and the single
server-side cooldown are preserved. Both hands and bottle copies share that
deadline. Existing PvP protection is unchanged. No combat animation, damage
replay or additional tick listener is added.

The exact Better Combat 3.2.2+26.3-fabric server fixtures pass; real client
animations, latency and your grave mod with Better Combat remain manual.
Clockwork is client optional, but Better Combat's server requires its own
client configuration channel. See [current testing and limits](Compatibility-and-Testing#development-preview-basic-better-combat-compatibility-030-beta2).

## Current checkpoint and test limits

The beta.6 native fixtures cover backing inventory, two-handed equipment, full inventories, both-hand cooldowns, interruption, death, exit and removal. They do not prove actual gravestone-mod recovery, real client animations or poor-connection behavior with Better Combat. Earlier grave-mod tests used an earlier build. See [Compatibility and testing](Compatibility-and-Testing#local-tested-checkpoint-030-beta6).

## Development source: effect callback cleanup

Arena buffs recheck their owning encounter after native effect callbacks finish. If another mod removes the boss during effect application, the abandoned grant is removed by identity and its recovery tag is cleared. Other encounters’ grants and external potion effects remain owned separately. Native removal vetoes are still respected, with recovery metadata retained. This local source fix is not published.

### Development source: encounter teardown ownership

Death, removal, unload, and shutdown share one guarded cleanup owner for music, the boss bar, and player support. Repeated cleanup is harmless; incomplete release still has a fallback. Each support service indexes its player UUIDs by encounter, so ending one fight visits only that fight’s participants and keeps overlapping encounters’ effects, health, and potion ownership. No global per-tick scan is added. This local source change is not published.

Cleanup retires a participant’s index entry only after native effect, health, or inventory reconciliation succeeds. A runtime exception from another mod’s callback keeps that participant retryable while cleanup still attempts the other participants; the original exception remains visible. Reentrant contributions stay indexed, and the manager’s existing fallback can finish a one-shot failure without claiming an incomplete release succeeded. No timer or automatic unbounded retry is added.

</details>
