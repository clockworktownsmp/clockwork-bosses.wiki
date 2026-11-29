# Combat and targeting

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Changing an attack animation's speed or duration changes how it looks.
Ordinary melee and sonic attacks still use their existing server timing,
reach and damage settings. To make a prop hit something, opt into a controlled
prop cue. That cue uses server-owned capsule collision, damage windows,
repeat-hit rules and matching-client readiness. The controller suppresses
native melee during the cue's damage interval. [Models and animations](Saved-Models-and-Animations)
covers this separate workflow.


<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Development move targeting and damage

Build.14 custom Effects have their own Target/Aim point/Tracking choices, movement
and detonation clocks. They don't replace the encounter's ordinary target
rotation rules. A move can aim at a selected player while the boss follows its
own allowed AI/movement policy. [The Effect reference](Effects-API#targets-and-moving-effects)
explains selection, tracking loss, explicit re-aim/change-target cues and boss
attachment. [The tracking-fireball tutorial](Making-a-Tracking-Fireball) separates
travel damage, explosion area damage and visual-only explosion particles.

Native damage immunity, defenses and mod vetoes remain authoritative. Damage
and accepted custom knockback are separate; a push without accepted damage must
be chosen explicitly. These are development controls, not a change to stable
0.2.2 combat or proof of every combat-mod interaction.

Clockwork Bosses uses Minecraft's own health and Warden combat systems, then applies your settings to the bosses you create. Normal Wardens keep doing normal Warden things.

## Health and scale

You can give a boss **1–1,000,000 HP**. Minecraft's normal modifiers, damage, healing, saving and synchronization still apply, with the final modified maximum kept inside that range.

Reloading keeps the boss at the same percentage of health. Loading a saved boss keeps its saved HP, so a boss capped by an older build won't get a free heal.

Scale accepts **0.25–4.0**. `1.0` is normal Warden size. A phase can override scale or inherit it with `null`.

## Attack timing

Base settings live under `attacks.melee` and `attacks.sonic_boom`. Phases and Attack children can override them. **20 game ticks = 1 second** at normal server speed.

| Setting | Range | Default | Effect |
| --- | --- | --- | --- |
| Melee `charge_time_ticks` | 0–12,000 | 0 | Delays the native impact during the wind-up. |
| Melee `recovery_time_ticks` | 0–12,000 | 4 | Extends the remainder of the swing after impact. |
| Sonic Boom `charge_time_ticks` | 0–1,000,000 | 40 | Controls beam wind-up; 0 fires immediately. |
| Sonic Boom `recovery_time_ticks` | 0–12,000 | 26 | Controls post-shot recoil; extends cooldown when longer. |

Before swinging again, the boss has to finish its recovery and the successful-hit cooldown recorded for that attack. Blocked swings still have recovery. Minecraft also schedules native melee at least **18 ticks** apart, so lowering the cooldown below that won't necessarily make it swing faster.

### Close range

When melee is enabled, close targets take priority for melee and cancel Sonic Boom charging. Disable `phases.<phase>.melee.enabled` in the desired phase to let an enabled Sonic Boom charge and fire at close range. Its cooldown, charge time, ranges, and line-of-sight rules still apply.

### Pending attacks

In 0.2.0, a pending melee hit records its target and deadline. The Warden keeps navigating, and either actor can move without restarting the timer. Native reach and visibility are checked at impact; an escaped or hidden opponent receives no damage, and returning later cannot revive the missed hit. Target loss/replacement, death, unload, phase changes, reload and action interruption still cancel pending work. The mod does not load a chunk to resolve a hit. The last completed swing keeps its captured cooldown/recovery across transitions.

A Sonic Boom captures its complete definition when charging starts: timing, damage, cooldown, range, line of sight, knockback, and close-range melee rule. An uninterrupted charge uses that captured definition.

**Stable 0.2.0 and beta.6:** phase transitions, including healing into another phase, and reload interrupt the owning action and cancel its pending beam. A replacement charge gets its full wind-up. Completed attacks retain their cooldown. The earlier pre-API implementation could let a captured beam finish after reload; that is historical behavior, not the current contract. See [recorded native evidence](Compatibility-and-Testing#development-source-removal-and-schema-review) and the later [beta.6 checkpoint](Compatibility-and-Testing#local-tested-checkpoint-030-beta6).

Lost, switched, or invalid targets and the captured obstruction/range rules can cancel the beam. A roar or melee taking over also cancels it. An old beam's completion cannot advance a replacement subphase sequence. Unload/removal clears runtime attack state.

## Follow range

`follow_range: 0` means automatic arena sizing:

- Radius arena: use its boss-centered radius.
- Box arena: use its full 3D diagonal.
- Cap the automatic result at **256 blocks**.
- Unset arena: fall back to **24 blocks**.

Set a positive value to choose the follow range yourself. Existing templates may still have positive phase overrides; clear those to use the automatic base range. Follow range controls how far the boss detects and navigates toward targets. Sonic Boom has its own shot range.

## Target rotation

These are the base defaults. Each field can be overridden by a phase; Attack children can override targeting too.

```json
{
  "targeting": {
    "switch_chance": 0.5,
    "mode": "random",
    "min_target_ticks": 60,
    "min_attacks": 1,
    "max_attacks": 4,
    "announcement": {
      "enabled": true,
      "text": "RUN, <player>!",
      "cooldown_ticks": 60,
      "display_ticks": 20
    }
  }
}
```

- `switch_chance` is **0–1** in JSON, or **0–100%** in the GUI.
- `mode` is `nearest`, `random`, or `farthest`.
- `min_target_ticks` holds a valid target for at least **60 ticks** by default. `0` disables this time gate.
- `min_attacks` defaults to **1** completed attack before switch-chance rolls.
- `max_attacks` defaults to **4**, must be at least `min_attacks`, and forces a switch to another eligible player once the time gate allows it.

**A switch chance of 0 does not guarantee permanent targeting.** `max_attacks` can still force rotation. The time gate takes priority, so fast attacks may exceed the maximum until a later eligible completion.

A real target change resets the counts; changing health phases doesn't. Completed melee swings count even when blocked, and fired beams count too. Cancelled charges, disabled attacks and attempts rejected by cooldown don't count. Dead, disconnected, removed or ineligible opponents can be replaced without waiting for the hold.

The boss uses whichever targeting settings are active when the attack finishes. Minecraft still chooses the first target. If the switch roll fails, or there's nobody else eligible, the boss keeps chasing the same player.

## Beta.9: maximum target time

Want to stop one player kiting the boss forever? Set `targeting.max_target_ticks`. It accepts whole ticks **0–12,000** and defaults to **100 ticks—5 seconds at 20 TPS**. **0 disables it.** The normal switch chance, minimum time and attack-count settings still govern ordinary rotation.

At expiry, another eligible opponent can interrupt a pending melee swing or Sonic Boom and take over immediately. The maximum overrides the ordinary minimum-time/count gates and switch chance. If nobody else is eligible, or native target assignment is vetoed, the current attack continues; the boss doesn't interrupt itself just to pick the same player.

For example, with two eligible players and the default 100 ticks, a player running out of melee reach can't hold the boss indefinitely just by preventing attack completion. With one eligible player, there is nobody to switch to.

Missing or `null` **base** values use 100. Missing/null phase overrides inherit the base; subphase overrides inherit their parent phase. Explicit 0 disables the maximum at that scope. Actual target changes reset tenure; phase/subphase changes and repeated assignment of the same target don't restart it. Imported omissions/nulls stay intact in the file, but the new base fallback still applies when the encounter runs.

This is beta.9 behavior, not a change to stable 0.2.0 or the frozen older candidate. Isolated deadline/veto checks passed; real multiplayer, network delay and full combat-pack acceptance remain separate.

## Eligible targets

The previous/current opponent is excluded by UUID when choosing an alternative. Native eligibility excludes creative, spectator, dead, disconnected, allied, and invulnerable players.

The configured encounter region and native follow range bound the ordinary pool. An unset region falls back to follow range. An invalid or dimension-mismatched configured region does not expand the pool.

For ranged rotation, the completed beam's saved horizontal/vertical ranges and optional line-of-sight rule decide which targets it can reach, instead of follow range. Arena boundaries still apply.

## Target warnings

Announcements name the actual new target, including first acquisition, and go to that player plus current boss-bar viewers. The boss doesn't announce the same target again when it reassigns them.

Defaults hold the title for **20 ticks**, with **2/4-tick fades** and at least **60 ticks** between ordinary titles per recipient across bosses. Suppressed titles are not queued and do not delay attacks. A newly targeted player can receive a personal warning after a recent audience warning about somebody else; recent personal warnings remain throttled across bosses.

These titles share Minecraft's normal title HUD. Disable `announcement.enabled` if another feature needs to own it.

## Animation and sound

The bundled base charge is **40 ticks**. Captured Sonic Boom charge time scales its native wind-up animation: **68 ticks** is half the speed of the native **34-tick** charge, and **17 ticks** is twice as fast. Its native charge sound keeps normal pitch and duration, so it may finish before a long charge or outlast a short one.

Clients that start tracking the boss late use its current synchronized progress. Network delays can still make feedback late or skip a short intermediate animation; damage remains server-authoritative.

## Development source: Sonic Boom particle recipients

Beam particles select players in a conservative corridor once per beam, then use Minecraft’s own per-particle recipient distance and dimension checks. The particle count, sample positions, packet flags, and vanilla-client format are unchanged. This reduces repeated full dimension-player selection; it is not a measured TPS improvement. The source change is not published.

### Development source: burrow impact work

An emergence with zero damage or radius does not build damage candidates. With ground particles disabled, it does not query the supporting block. Enabled damage uses a bounded-radius native entity query, freezes nearby player identities before callbacks, and rechecks connection, life state, participation, and distance before each hit. The radius edge remains inclusive. This is a source optimization, not a measured TPS claim or published release.

### Development source: Sonic Boom eligibility checks

A charged beam uses the eligibility and solid-block line-of-sight result from its due-tick check, while still verifying charge ownership and generation before impact. An instant beam rechecks after its charge sound because a synchronous mod callback can change the target. This avoids a duplicate normal-impact raycast without removing the immediate route’s protective validation. The source change is not published.


## Development: independent incoming player hits

The current development candidate lets marked Clockwork bosses take every
legitimate player melee or player-owned projectile hit through the native damage
pipeline. It bypasses the shared victim damage-cooldown comparison for those
hits. Weapon charging, attack speed, damage scaling, shields, armor, absorption,
damage vetoes, attribution and intentional protected boss states still apply.
Ordinary mobs, players, unmarked Wardens, environmental damage and outgoing boss
attack cooldowns retain their rules. This is not a replacement for the published
0.2.2 jar.

The Better Combat 3.2.2 adapter removes repeated marked-boss target IDs within one
request before sweep scaling. Separate requests and intentional sub-hits still
count, including in the same tick. A native rocket's collision/expiry double
explosion cannot damage an eligible boss twice; separate rockets still count.
Arrows and tridents reuse their native consumed-impact state. There is no
per-player cooldown or same-attacker/same-tick deduplication rule.

The source repository's `INCOMING_DAMAGE.md` explains ownership, cleanup and
regression coverage. Native server tests check actual health loss without
manually clearing victim cooldowns. Better Combat evidence exercises its real
server request handler; physical client input, Windows/full-modpack acceptance
and encounter balance still need playtesting. Other combat integrations without
a reliable request/impact identity must not discard hits by guessing duplicates.
The exact optional adapter is verified against Better Combat 3.2.2; a changed
implementation needs fresh compatibility checks.

</details>
