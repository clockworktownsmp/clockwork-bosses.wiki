# Attack addon settings

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Select the installed addon through the move picker and edit its declared
fields. Required settings and compatibility come from that server's action
catalog. Use the exact-core addon build and restart after a JAR change.
The retained tables below describe the action behavior with their own version
labels. [Attack addons](Attack-Addons) covers installation and selection.


<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Build.14 settings and authoring

The four current delivered addons pin **0.3.1-beta.2+build.14** exactly and expose
**54 scalar settings** in the matching schema. The tables below document their
retained behavior and IDs; compatibility rebuilds don't invent a new action.
Select an action through the unified **Choose a move → Addons** picker, or save
it in the **Moves** library. [Moves and sequences](Moves-and-Sequences) explains
shared edits, boss-specific patches and supported per-use options.

Baby Zombies `count` is **1–64**, default **4**, for the total wave. The independent
built-in Summon mobs action has its own controls. Returnable Fireball projectiles
remain non-homing after launch; [the tracking Effect tutorial](Making-a-Tracking-Fireball)
uses a different built-in action. Keep the stable 0.2.2, beta 0.3.0 and build.14
addon sets matched to their corresponding server cores.

Choose **Type -> Action settings** in a matching core client. The server advertises the installed addon's scalar definitions; no new editor control is hard-coded. Twenty ticks is one second at normal server speed; two HP is one heart. Native armor, immunity and other mods' damage vetoes still apply.

**Private builds:** check coverage is scoped to each exact addon version. Earlier results do not validate later changes.

**Baby Zombies 0.2.1:** `count` accepts whole numbers 1–64; the default remains 4. This is a total wave size, not a per-player multiplier or an even-distribution guarantee. The 20 October 2026 focused checks passed against core 0.2.2 and 0.3.0-beta.12: full 64-zombie waves with 16 embedded server players; Save backend/reopen and JSON roundtrip; generated editor/schema bounds; invalid 65 rejected without changing the saved file; target retention and complete resource cleanup after expiry, interruption, reload-stop, boss removal, or removal of all minions. These are isolated Linux server checks, not actual GUI clicks, hosted Workshop Save, Windows gameplay, or a human 16-player performance test.

There are **54 configurable fields**: lightning 9, fireball 14, skull 16 and zombies 15. Missing/null declared values use their defaults.

## Example lightning 0.3.0

Select up to `target_count` distinct eligible players per round. Random mode draws a fresh group for every round; players can be selected again in later rounds. Each new group receives the full `warning_ticks` before its strike, so `strike_interval_ticks` is a minimum. Current mode keeps its initial group and repeat cadence. `strike_count` is the number of rounds. Only the player assigned to each mark receives that mark's damage attempt; overlapping marks do not duplicate a hit. Follow target applies within each selected group.

| Setting | Default | Allowed values | Meaning |
| --- | --- | --- | --- |
| `warning_ticks` | `40` | Whole number 1-200 | Time to react before the strike; 20 ticks = one second. |
| `damage` | `8` | Number 0-100 | Native damage amount, before armor and other mods adjust it. |
| `target_mode` | `"current"` | `current`, `random` | Current includes the boss's target first; remaining targets are random and distinct. |
| `target_count` | `1` | Whole number 1-8 | Maximum distinct players in a group; random mode draws a fresh group each round. |
| `strike_radius` | `2` | Number .5-8 | The marked player dodges by leaving this radius in blocks. |
| `track_target` | `false` | true / false | False keeps the original mark; true follows the selected player until each strike. |
| `strike_count` | `1` | Whole number 1-8 | Rounds of strikes at every selected mark. Up to eight targets times eight rounds. |
| `strike_interval_ticks` | `10` | Whole number 1-200 | Time between strikes after the first warning; 20 ticks = one second. |
| `recovery_ticks` | `5` | Whole number 5-200 | Pause after the last strike; at least five ticks keeps its owned bolt visible. |


## Returnable fireball 0.2.0

Fire one ghast-style fireball per selected player per volley. Random mode draws a fresh distinct group before every volley; a player may be selected again later. Current mode retains its initial group. `shot_count` is the number of volleys, not the combined total: two targets and three volleys means up to six shots. Each eligible player can return a fireball to its firing boss. Projectiles never home after launch.

| Setting | Default | Allowed values | Meaning |
| --- | --- | --- | --- |
| `warning_ticks` | `30` | Whole number 1-200 | Wind-up before aiming and firing. |
| `damage` | `6` | Number 0-100 | Direct-hit native damage to an eligible player. |
| `reflected_damage` | `20` | Number 0-200 | Damage to the firing boss after a player returns this shot. |
| `speed` | `.65` | Number .15-2 | Launch velocity; Minecraft's native inertia and acceleration then apply. |
| `lifetime_ticks` | `160` | Whole number 20-400 | Maximum flight time for each shot; 20 ticks = one second. |
| `max_distance` | `96` | Number 8-96 | Discard a shot farther than this distance from its firing boss. |
| `target_mode` | `"current"` | `current`, `random` | Current includes the boss's target first; remaining targets are random and distinct. |
| `target_count` | `1` | Whole number 1-8 | Maximum distinct players in a group; random mode draws a fresh group each round. |
| `track_target` | `true` | true / false | True aims at the player's latest position for each shot; false aims at the position captured when casting starts. |
| `shot_count` | `1` | Whole number 1-8 | Volley rounds; each selected player is aimed at once per round. Up to 64 owned shots. |
| `shot_interval_ticks` | `10` | Whole number 1-100 | Minimum time between volley rounds after the initial warning; no catch-up volleys. |
| `spread_degrees` | `0` | Number 0-30 | Random yaw and pitch offset, each within this angle. Zero aims directly. |
| `return_speed_multiplier` | `1` | Number .25-3 | Scale native deflection velocity: 1 keeps Minecraft's normal return; subsequent native acceleration still applies. |
| `recovery_ticks` | `0` | Whole number 0-200 | Pause after every shot has ended, before the next subphase. |


## Wither skull shot 0.2.0

Fire one skull per selected player per volley. Random mode draws a fresh distinct group before every volley; players may be selected again later. Current mode retains its initial group. `shot_count` is the number of volleys. Accepted native hits can apply configured Wither duration, strength and chance. Particle visibility is configurable; the status-effect icon is always on. Rejected damage does not apply Wither.

| Setting | Default | Allowed values | Meaning |
| --- | --- | --- | --- |
| `warning_ticks` | `20` | Whole number 1-200 | Wind-up before aiming and firing. |
| `damage` | `8` | Number 0-100 | Direct-hit damage before native adjustments. |
| `wither_ticks` | `100` | Whole number 0-1200 | Effect duration after an accepted hit; zero disables it. |
| `wither_amplifier` | `0` | Whole number 0-2 | Zero is Wither I; one is Wither II. |
| `speed` | `.7` | Number .15-2 | Launch velocity; native skull inertia and acceleration then apply, without homing. |
| `lifetime_ticks` | `120` | Whole number 20-400 | Maximum flight time for each shot; 20 ticks = one second. |
| `max_distance` | `96` | Number 8-96 | Discard a shot farther than this distance from its firing boss. |
| `target_mode` | `"current"` | `current`, `random` | Current includes the boss's target first; remaining targets are random and distinct. |
| `target_count` | `1` | Whole number 1-8 | Maximum distinct players in a group; random mode draws a fresh group each round. |
| `track_target` | `true` | true / false | True aims at the player's latest position for each shot; false aims at the position captured when casting starts. |
| `shot_count` | `1` | Whole number 1-8 | Volley rounds; each selected player is aimed at once per round. Up to 64 owned skulls. |
| `shot_interval_ticks` | `10` | Whole number 1-100 | Minimum time between volley rounds after the initial warning; no catch-up volleys. |
| `spread_degrees` | `0` | Number 0-30 | Random yaw and pitch offset, each within this angle. Zero aims directly. |
| `recovery_ticks` | `0` | Whole number 0-200 | Pause after every shot has ended, before the next subphase. |
| `wither_chance` | `100` | Number 0-100 | Chance to apply Wither after an accepted hit. Zero disables the effect; 100 always attempts it. |
| `wither_particles` | `true` | true / false | Show native effect particles on an affected player. The status icon is always enabled. |


## Summon baby zombies 0.2.1

Cast a temporary baby-zombie wave, then allow the Warden's normal melee and sonic attacks while the wave lives. Phase/subphase combat enablement, warnings and cooldowns still apply. Each minion keeps its selected player while that player is alive and eligible. It searches again only after losing that player; there is no periodic retarget control. The wave remains the current subphase until its minions die or its lifetime expires; it does not advance other addon subphases in the background.

| Setting | Default | Allowed values | Meaning |
| --- | --- | --- | --- |
| `warning_ticks` | `30` | Whole number 1-200 | Casting time before the wave appears. |
| `count` | `4` | Whole number 1-64 | Maximum zombies in this wave (total, not per player). |
| `spawn_radius` | `3` | Number 1-8 | Extra distance beyond the boss's body, in blocks. |
| `lifetime_ticks` | `400` | Whole number 20-2400 | Maximum time after spawning; 20 ticks = one second. |
| `health` | `12` | Number 1-1000 | Maximum and starting health for each baby; two HP = one heart. |
| `damage` | `3` | Number 0-100 | Damage before native player armor and other adjustments. |
| `speed_multiplier` | `1` | Number .1-3 | 1 = normal baby-zombie speed, 0.5 = half, 2 = double. Keeps the native baby speed bonus. |
| `attack_interval_ticks` | `20` | Whole number 5-200 | Minimum time between native melee attempts; 20 ticks = one second. Reach and sight still apply. |
| `armor` | `2` | Number 0-30 | Native armor points for each minion before damage mitigation. |
| `armor_toughness` | `0` | Number 0-20 | Native armor toughness for each minion. |
| `knockback_resistance` | `0` | Number 0-1 | 0 = normal knockback, 1 = full resistance. |
| `size_multiplier` | `1` | Number .5-2 | 1 = normal baby size. Floor, collision and world-border checks use the configured size. |
| `target_mode` | `"nearest"` | `nearest`, `random`, `boss_target` | Choose once: nearest, random, or the boss's target with nearest fallback. Keep that player while eligible. |
| `target_range` | `35` | Number 4-48 | Acquire eligible players within this distance of the minion; also sets its native follow range. |
| `max_distance` | `48` | Number 8-48 | Remove a minion farther than this distance from the boss. Checked each action tick. |


## Whole-action cooldown and repeat

The core's subphase order repeats actions. Add a Recovery entry for the gap between them. This partial example runs a tougher, faster summon wave, then rests for 60 ticks before looping. `duration_ticks` on legacy Recovery accepts 1–12,000. The ordinary combat `attacks_before_next` field does not set an addon repeat count. An addon stays active until its own completion rules are met.

```json
{
  "phases": {
    "annoyed": {
      "subphase_order": "sequential",
      "subphases": {
        "summon": {
          "type": "clockwork_baby_zombies:baby_zombies",
          "action_settings": {
            "health": 30,
            "damage": 6,
            "speed_multiplier": 1.5,
            "attack_interval_ticks": 30
          }
        },
        "rest": {
          "type": "recovery",
          "duration_ticks": 60
        }
      }
    }
  }
}
```

## Targeting, limits and cleanup

Ranged `target_count` accepts 1-8 and defaults to 1. Current mode chooses the boss's target plus random distinct additional players once. Random mode chooses a fresh group each round, without replacement within a group; players can be selected again in later rounds. A smaller eligible population means fewer targets. Lightning does not replace a departing player during that group's warning. A launched projectile can hit another eligible player who intercepts it.

`strike_count`/`shot_count` accepts 1-8 rounds, with one strike/shot per selected player per round: at most 64 owned entities. Each new random lightning group gets a full warning, so its round interval is at least both `warning_ticks` and `strike_interval_ticks`. Projectile volleys share the initial casting warning and use `shot_interval_ticks`. Delayed callbacks do not generate catch-up volleys. Failed/unloaded positions skip that shot. Projectile recovery waits for all launched shots, including returns, to finish.

The summon action leaves native navigation running, blocks attacks during its casting warning, then permits ordinary melee and sonic combat while zombies are present. Minions do not generate vibrations that could build the Warden's anger toward its own summons; they remain audible, visible and damageable. They retain native reach, sight and navigation, cannot pick up loot, break doors, reinforce, convert in water, burn in sunlight, or drop loot/XP. At most 64 minions exist per wave, with loaded collision-safe floor placement, a 48-block maximum leash and a finite lifetime. Target searches retry at most once every ten ticks for missing/invalid targets; eligible current targets are not rerolled.

Every entity is adopted before publication. The core owns cleanup on completion, phase/subphase interruption, reload, death, removal, unload, shutdown and failure. Beta.12 retains concurrent addon waves across forced native target rotation, cancelling only the outgoing pending melee/sonic charge. Owned entities cannot save or transfer dimensions. No global task, tracking map, chunk ticket, client renderer, terrain explosion or fire placement is added. Hard process termination cannot run callbacks.

The API remains experimental revision 1, with at most 16 scalar fields per action. These changes need no new core API. Core 0.2.2 retains its existing shared incoming-hit window and other release behavior.

## Existing templates

The addon does not rewrite installed templates or configs. Missing/null `target_count` uses 1. Existing strike/shot counts therefore retain their previous single-target result. In copied templates, set `target_count: 2` and `strike_count: 3` (lightning) or `shot_count: 3` (projectiles) for three rounds at two players.

`target_update_ticks` is no longer declared or executed by the zombie addon. `wither_icon` is no longer declared or executed by the skull addon; the icon is always enabled. Older saved fields are preserved by the core's unknown-data roundtrip and can be removed manually from a copy. They do not restore the removed behavior.

## Build and use

Use Java 25, Minecraft 26.3, Fabric Loader 0.19.5 and Fabric API 0.161.0+26.3. The independent projects pin the exact core version read from the selected jar. Keep the 0.2.2 and 0.3.0-beta.12 addon sets separate. The independent projects' `core-jars` retains older inputs and now includes the original uploaded 0.2.2 and frozen beta.11 inputs as the defaults.

From an addon folder:

```powershell
.\gradlew.bat --offline jar sourcesJar -PcoreFamily=0.2.2
.\gradlew.bat --offline jar sourcesJar -PcoreFamily=dev
```

These tasks compile/package without tests. `-PclockworkCoreJar=<matching-core.jar>` selects another exact input; `-PaddonBuildDir=<fresh-directory>` isolates output. Install one matching addon set in the server's `mods` folder, replacing old copies of the same addon IDs, then restart. Use a matching core client for **Type -> Action settings**, Save, reopen and Reload saved. Addon implementations are server-side and use native entity types; no addon client renderer is required. Source/package evidence does not establish native or mixed-client acceptance.

## Playtest checklist

- Compare one target with two or more; verify repeats per target, distinct selections, fixed/random initial choice, warnings and cadence.
- Leave/die/disconnect during warnings and flight; existing returned fireballs should finish their return trip.
- During a summon wave, check Warden melee/sonic permission, sticky minion pursuit and replacement after an invalid target. Check ordinary native cooldowns and zombie attack intervals.
- Check dodge radius, direct/returned damage, Wither application/particles/icon, safe spawn skips, cleanup after interruption/reload and two bosses at once.
- Save/reopen the new target count and roundtrip old removed/unknown fields through the matching editor.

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

</details>
