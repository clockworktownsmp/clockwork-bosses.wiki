# Optional attack addons

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Want to add Lightning, Returnable Fireball, Wither Shot or Baby Zombies?
Those are the four optional addon actions. Install builds compiled for your
exact full core version. Their Java implementations are separate from the
portable asset packages, so importing a boss won't install its addon code.
The built-in **Summon mobs** action supports its allowed native mob choices,
including chickens. Tyson confirmed chicken summoning with the intended
template. Choose that template and its saved action settings before testing.
See [Moves](Moves-and-Sequences) and [addon settings](Attack-Addon-Settings).


<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Current development compatibility set: build.14

Use the four delivered server addons matched to the full
**0.3.1-beta.2+build.14** core. Their IDs and behaviors are retained; the filenames
include an exact-core compatibility suffix. Replace older copies and restart;
these native-entity addons need no extra client addon jars. The schema contains
**54 current scalar settings**: Lightning 9, Fireball 14, Wither Shot 16 and
Baby Zombies 15. Older totals of 53 are stale.

Select them through **Move sequence → + Add move → Addons**, or create a saved
move from an addon action in **Moves → New move**. [Moves and sequences](Moves-and-Sequences)
explains reuse and boss-only customization. Built-in **Summon mobs** is separate
from the baby-zombie addon; both bound a wave to **64**, not 64 per player.

**Returnable fireball** doesn't home after launch. For a continuously tracking
fireball that detonates on contact or a timer, follow [the built-in Effect tutorial](Making-a-Tracking-Fireball).
This compatibility rebuild isn't a new behavior release for the four addons.
The exact delivered jars passed registration/freeze and actual move
save/reopen/export/import checks, not fresh live-combat or multiplayer acceptance.
Earlier version/build records below retain their own scope.

Four independent addons add lightning, returnable fireballs, Wither skulls and baby-zombie waves. They use experimental API revision 1 and pin one exact core version each. Install the matching server addon jars, restart, then select an action under **Type -> Action settings**. Installing an addon does not add its action to existing templates.

| Project | Candidate version | Change |
| --- | --- | --- |
| lightning-addon | 0.3.0 | Distinct target count and repeated strikes per target. |
| fireball-addon | 0.2.0 | Distinct targets and repeated returnable-fireball volleys. |
| wither-shot-addon | 0.2.0 | Distinct targets and repeated skull volleys; Wither icon fixed on. |
| baby-zombies-addon | 0.2.1 | Warden fights during the wave; minions retain valid targets. |

**Private builds:** check coverage is scoped to each exact addon version. Earlier results do not validate later changes.

**Baby Zombies 0.2.1:** `count` accepts whole numbers 1–64; the default remains 4. This is a total wave size, not a per-player multiplier or an even-distribution guarantee. The 20 October 2026 focused checks passed against core 0.2.2 and 0.3.0-beta.12: full 64-zombie waves with 16 embedded server players; Save backend/reopen and JSON roundtrip; generated editor/schema bounds; invalid 65 rejected without changing the saved file; target retention and complete resource cleanup after expiry, interruption, reload-stop, boss removal, or removal of all minions. These are isolated Linux server checks, not actual GUI clicks, hosted Workshop Save, Windows gameplay, or a human 16-player performance test.

[All settings](Attack-Addon-Settings) explain defaults, units and bounds. [The lightning walkthrough](Lightning-Addon-Walkthrough) explains ownership and execution. The core's included `examples/` mirror the independently editable addon projects.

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

Use Java 25, Minecraft 26.3, Fabric Loader 0.19.5 and Fabric API 0.161.0+26.3. The independent projects pin the exact core version read from the selected jar. Keep the 0.2.2 and 0.3.0-beta.12 addon sets separate. `core-jars` retains older inputs and now includes the original uploaded 0.2.2 and frozen beta.11 inputs as the defaults.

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
