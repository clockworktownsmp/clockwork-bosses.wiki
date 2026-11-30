# Lightning addon walkthrough

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Want to try the lightning example? Keep its earlier version-specific details
with the reference below. For this beta's current editor and transferable
assets, start with [Libraries](Libraries-and-Assets), [the editor](In-Game-Editor)
and [portable boss projects](Portable-Boss-Projects).

When you build or integrate an addon, use the installed build's schema, action
catalog and permission checks. The action API is still experimental and needs
exact-core compatibility. Check [Testing](Compatibility-and-Testing) for the
current beta evidence and its limits.


<details>
<summary>Earlier version reference and checkpoint notes</summary>

Let's walk through a complete addon. We'll register the lightning action,
give selected players a warning, strike their marks, then clean up. If
interfaces, factories or callbacks are new to you, [Addon API](Addon-API)
explains those pieces first.

**Experimental revision 1:** the API is included from stable 0.2.0 onward. This separate lightning candidate is **0.3.0**, targeting exact core **0.2.2** or **0.3.0-beta.12**. **Private candidates:** these source changes have not had native Minecraft/editor acceptance. Prior addon results apply to the previous versions. Compilation and packaging status is recorded with the new delivery artifacts; it is not gameplay evidence. It is not bundled or automatically installed with the core.

## What the attack does

First, here's the attack we're building. Each round selects up to
`target_count` distinct eligible players. Random mode draws a fresh group
every round, and a player can be picked again later. Each new group gets the
full `warning_ticks` to react, so `strike_interval_ticks` is a minimum.
Current mode keeps its original group and repeat cadence. `strike_count`
sets the number of rounds.

Each mark attempts damage on its assigned player only. Overlapping marks
won't give that player extra hits. Follow target follows the players within
the selected group.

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

## The project files

Open `examples/lightning-addon/` from the core source checkout as a separate
Gradle project in IntelliJ, using Java 25. Here's what each file is for.

| File | Purpose |
| --- | --- |
| `settings.gradle` | Identifies the independent project and Fabric plugin repository. |
| `build.gradle` | Defines Minecraft/Fabric dependencies, Java 25 and the local core jar dependency. |
| `gradle.properties` | Gradle settings for this project. |
| `src/main/resources/fabric.mod.json` | Mod ID, version, dependencies and discovery entrypoint. |
| `src/main/java/clockwork/example/LightningAddon.java` | Registers and implements the mechanic. |

Its mod ID is `clockwork_lightning_example`; its registered action ID is `clockwork_lightning_example:lightning`. The configuration uses these IDs; the editor shows the readable label **Example lightning**.

## The discovery entrypoint

The metadata contains this entry inside `entrypoints`:

```json
{
  "entrypoints": {
    "clockwork_bosses": ["clockwork.example.LightningAddon"]
  }
}
```

That class implements `BossAddon`. At startup, Clockwork Bosses calls
`register(...)` once, before it loads templates. We're making the action
available here; the attack itself hasn't started yet.

## The existing implementation

Here's the example source for this version. Read it through if you like,
then we'll go through the important pieces in the same order.

```java
package clockwork.example;

import clockwork.bosses.api.BossAction;
import clockwork.bosses.api.BossActionContext;
import clockwork.bosses.api.BossActionRegistry;
import clockwork.bosses.api.BossActionType;
import clockwork.bosses.api.BossAddon;
import clockwork.bosses.api.BossSetting;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.UUID;
import net.minecraft.core.particles.ParticleTypes;
import net.minecraft.resources.Identifier;
import net.minecraft.server.level.ServerPlayer;
import net.minecraft.world.entity.EntitySpawnReason;
import net.minecraft.world.entity.EntityTypes;
import net.minecraft.world.phys.Vec3;

/** No mixins, core implementation imports or client entrypoint. The server
 * advertises this schema to the editor; every execution receives a fresh action. */
public final class LightningAddon implements BossAddon {
    @Override public void register(BossActionRegistry.Registrar actions) {
        actions.register(new BossActionType(
                Identifier.fromNamespaceAndPath("clockwork_lightning_example", "lightning"),
                "Example lightning", "Mark distinct participants, then strike each mark. Move away to dodge it.",
                List.of(
                        BossSetting.number("warning_ticks", "Warning ticks", "Time to react before the strike; 20 ticks = one second.", 40, 1, 200, true),
                        BossSetting.number("damage", "Damage HP", "Native damage amount, before armor and other mods adjust it.", 8, 0, 100, false),
                        BossSetting.text("target_mode", "Target choice", "Current includes the boss's target first; remaining targets are random and distinct.", "current", List.of("current", "random"), 16),
                        BossSetting.number("target_count", "Target count", "Maximum distinct players in a group; random mode draws a fresh group each round.", 1, 1, 8, true),
                        BossSetting.number("strike_radius", "Strike radius", "The marked player dodges by leaving this radius in blocks.", 2, .5, 8, false),
                        BossSetting.bool("track_target", "Follow target", "False keeps the original mark; true follows the selected player until each strike.", false),
                        BossSetting.number("strike_count", "Strikes per target", "Rounds of strikes at every selected mark. Up to eight targets times eight rounds.", 1, 1, 8, true),
                        BossSetting.number("strike_interval_ticks", "Strike interval (ticks)", "Time between strikes after the first warning; 20 ticks = one second.", 10, 1, 200, true),
                        BossSetting.number("recovery_ticks", "Recovery (ticks)", "Pause after the last strike; at least five ticks keeps its owned bolt visible.", 5, 5, 200, true)),
                Set.of(), Lightning::new)); // No Warden-specific capability is required.

    }

    /** One bounded UUID/mark map per execution. All targets share the warning,
     * repeat cadence and recovery; each gets one native damage attempt per round. */
    private static final class Lightning implements BossAction {
        private final Map<UUID, Vec3> targets = new LinkedHashMap<>();
        private boolean active = true;
        private long lastStrikeAt = -1;
        private int strikesFired;
        private boolean selectNextRound;
        private long selectedAt;
        @Override public void start(BossActionContext context) {
            selectTargets(context);
        }

        private void selectTargets(BossActionContext context) {
            // Within one group, UUIDs are distinct. Random mode can choose a
            // different group for a later round, including previous players.
            targets.clear();
            var pool = new ArrayList<>(context.participants());
            ServerPlayer primary = context.settings().text("target_mode").equals("current")
                    ? context.target().filter(ServerPlayer.class::isInstance).map(ServerPlayer.class::cast).orElse(null) : null;
            if (primary != null) {
                targets.put(primary.getUUID(), primary.position());
                pool.removeIf(player -> player.getUUID().equals(primary.getUUID()));
            }
            var random = context.controller().mob().getRandom();
            int count = context.settings().integer("target_count");
            while (!pool.isEmpty() && targets.size() < count) {
                ServerPlayer player = pool.remove(random.nextInt(pool.size()));
                targets.putIfAbsent(player.getUUID(), player.position());
            }
        }

        @Override public void stop(BossActionContext context, StopReason reason) {
            active = false;
            targets.clear();
            // The core closes every owned entity, even if start/tick failed.
        }

        @Override public Result tick(BossActionContext context) {
            long elapsed = context.elapsedTicks();
            if (strikesFired >= context.settings().integer("strike_count"))
                return elapsed - lastStrikeAt >= context.settings().integer("recovery_ticks") ? Result.COMPLETE : Result.RUNNING;
            boolean random = context.settings().text("target_mode").equals("random");
            if (selectNextRound) {
                selectTargets(context);
                selectedAt = elapsed;
                selectNextRound = false;
            }
            var level = context.level();
            var players = level.getServer().getPlayerList();
            var iterator = targets.entrySet().iterator();
            while (iterator.hasNext()) {
                var target = iterator.next();
                ServerPlayer player = players.getPlayer(target.getKey());
                if (player == null || !context.isParticipant(player)) iterator.remove();
                else if (context.settings().bool("track_target")) target.setValue(player.position());
            }
            if (targets.isEmpty()) return Result.COMPLETE;
            long due = lastStrikeAt < 0 ? context.settings().integer("warning_ticks")
                    : lastStrikeAt + context.settings().integer("strike_interval_ticks");
            // A fresh random group gets its own full warning. The configured
            // strike interval is a minimum, not permission for an unmarked hit.
            if (random) due = Math.max(due, selectedAt + context.settings().integer("warning_ticks"));
            if (elapsed < due) {
                if (elapsed % 5 == 0) for (Vec3 mark : targets.values())
                    level.sendParticles(ParticleTypes.ELECTRIC_SPARK,
                            mark.x, mark.y + .15, mark.z, 12, .6, .1, .6, .02);
                return Result.RUNNING;
            }
            // One round per callback. No catch-up strikes after a delayed tick.
            lastStrikeAt = elapsed;
            strikesFired++;
            var boss = context.controller().mob();
            double radius = context.settings().number("strike_radius");
            for (var target : targets.entrySet()) {
                ServerPlayer player = players.getPlayer(target.getKey());
                if (player == null || !context.isParticipant(player)) continue;
                Vec3 mark = target.getValue();
                if (!level.hasChunkAt(net.minecraft.core.BlockPos.containing(mark))) continue;
                var bolt = EntityTypes.LIGHTNING_BOLT.create(level, EntitySpawnReason.COMMAND);
                if (bolt == null) continue;
                bolt.setVisualOnly(true); // No fire or duplicate native lightning damage.
                bolt.snapTo(mark.x, mark.y, mark.z, 0, 0);
                context.ownEntity(bolt);
                if (!level.addFreshEntity(bolt) || !active) {
                    bolt.discard();
                    if (!active) return Result.RUNNING;
                    continue;
                }
                // Another target's mark never adds a second hit to this player.
                if (player.position().distanceToSqr(mark) <= radius * radius)
                    context.damage(player, boss.damageSources().mobAttack(boss), (float) context.settings().number("damage"));
                if (!active) return Result.RUNNING; // Damage may interrupt this scope.
            }
            if (random && strikesFired < context.settings().integer("strike_count")) selectNextRound = true;
            return Result.RUNNING;
        }
        // At most 8 targets * 8 rounds = the core's 64 owned-resource limit.
    }
}
```

## Registration describes the mechanic

Start with `new BossActionType(...)`. This is where you give the action its
unique ID, editor label, description, setting definitions, required
capabilities and factory.

Take `BossSetting.number("warning_ticks", ..., 40, 1, 200, true)` as an
example. It starts at 40, accepts whole numbers from 1 to 200, and uses its
label and help in the editor and generated comments. For `target_mode`, we
supply a list of choices, so the editor gives it a dropdown.

`Set.of()` declares no Warden-specific animation requirement. The action uses generic boss and participant operations, although today's core backend still controls Wardens only.

The factory is `Lightning::new`. Every run gets a fresh `Lightning`
instance, with its own target and timer. Two bosses can use the same action
without borrowing each other's state.

## One execution owns its targets and timing

Keep the selected players and their marks in `targets`, a bounded,
insertion-ordered UUID-to-mark map. Current mode picks its group once.
Random mode picks a fresh distinct group before each round's full warning;
the same player can appear again in a later round. `selectedAt` tracks the
group's warning deadline, and `lastStrikeAt` keeps the minimum spacing
between rounds.

On each `tick()`, resolve those UUIDs through the current player list and
remove anyone who left or is no longer eligible. Follow target updates the
remaining marks. Random selection waits until the next round to change the
group; it won't swap players during a warning. Each round creates a
visual-only bolt at each mark and attempts damage on that mark's player
only. Overlapping marks don't add extra hits.

For a concrete example, two targets and three rounds produce up to six
bolts: `strike_count` counts rounds per target. The maximum of eight targets
and eight rounds uses the core's 64 owned resources. If a callback is late,
attempt one round and record the actual elapsed tick. Don't fire a burst
of missed rounds to catch up.

Visual-only native bolts do not create fire or native lightning damage. The selected player can dodge a fixed mark by leaving `strike_radius`. Native defenses and damage vetoes still apply.

## Ownership comes before publication

Register the temporary bolt with `context.ownEntity(bolt)` before calling
`addFreshEntity(bolt)`. That way the core already owns it when it enters the
world. If the next step fails or the boss gets interrupted, cleanup can still
find the bolt.

The scope keeps the bolt out of native persistence and discards that exact
loaded entity during cleanup. It won't search unloaded chunks. Use this for
temporary entities like our bolt; persistent summoned minions need a
different lifecycle.

## Damage uses the core helper

Use `context.damage(...)` for the hit. It checks participant eligibility
again, then calls native server damage with a mob-attack source. Armor,
invulnerability and another mod's damage veto still apply.

The helper emits an accepted-hit notification when applicable and reuses existing voice/target-rotation handling. The action decides when it's complete, without needing access to `ClockworkBossManager` or private encounter state.

The return value after a strike remains `RUNNING`. It may schedule the next strike, or finish after the configured recovery, whose minimum is five ticks. If damage triggers an interruption, the runtime's ownership check prevents this old execution from advancing a new subphase.

## Stop and cleanup

In `stop()`, mark this execution inactive and clear its target map. The core
still handles world cleanup for up to 64 bolts. The inactive flag matters in
the multi-target loop: if a damage callback interrupts the action, stop that
loop immediately.

If the action is interrupted during the warning, that strike never
happens. If the bolt already exists, closing the action cleans it up.
Phase change, reload, death, removal, unload and shutdown all close the
same scope. A runtime failure also attempts cleanup and leaves that
execution stopped until a transition or reload.

An addon changing another temporary resource would register restoration with `onCleanup(...)` before making the change. Crash recovery for persistent world mutations requires more than a callback; see [API reference](API-Reference).

## Build and install the example

From the core checkout, package the core first, then the independent example:

Windows:

```text
.\gradlew.bat jar sourcesJar
.\gradlew.bat -p examples/lightning-addon jar sourcesJar
```

Linux/macOS:

```text
bash ./gradlew jar sourcesJar
bash ./gradlew -p examples/lightning-addon jar sourcesJar
```

These commands compile/package the example without running tests. The
shared build script uses the core jar named by `gradle.properties`, or the
exact jar you supply through `clockworkCoreJar`, and checks its API metadata.
If that matching jar is missing, the build stops. It won't pick an older one
for you. Find the addon under `examples/lightning-addon/build/libs/`; the
core isn't bundled inside it.

Install the latest development core and example addon on the server. Install the matching core client where you want the editor and enhanced boss presentation; this example needs no addon client installation. With the latest optional-client server source, players without the core client can also see its native particle warning and lightning. Mixed-client gameplay remains untested. Restart, edit a template from a modded client, add a subphase and select **Example lightning**, then Save and Reload saved.

Current source identifies addon **0.3.0**. The shared build reads the selected core jar's metadata and pins its exact version. Keep the core 0.2.2 and 0.3.0-beta.12 sets separate. **Private candidates:** these source changes have not had native Minecraft/editor acceptance. Prior addon results apply to the previous versions. Compilation and packaging status is recorded with the new delivery artifacts; it is not gameplay evidence. See [all settings](Attack-Addon-Settings) and [the other optional attacks](Attack-Addons).

## Configure it in a phase

Add this partial object to an existing template. It shows the phase settings
for our action; don't replace the whole template with it:

```json
{
  "phases": {
    "annoyed": {
      "subphases": {
        "lightning": {
          "type": "clockwork_lightning_example:lightning",
          "action_settings": {
            "warning_ticks": 40,
            "damage": 8,
            "target_mode": "current",
            "strike_radius": 2,
            "track_target": false,
            "strike_count": 1,
            "strike_interval_ticks": 10,
            "recovery_ticks": 5,
            "target_count": 1
          }
        }
      }
    }
  }
}
```

Existing sequential/random order and optional roar interludes still apply. Returning `COMPLETE` uses that transition path.

## Make your own addon

1. Copy this independent project and choose your own mod ID and Java package.
2. Update metadata, entrypoint class name, artifact name and action namespace consistently.
3. Describe the mechanic's settings and required capabilities.
4. Supply a fresh action factory, then implement its start/update/cleanup behavior.
5. Use only public `clockwork.bosses.api` imports plus supported Minecraft/Fabric APIs; avoid core implementation classes.
6. Compile/package against the matching development core.
7. Use an isolated instance to check both successful execution and interruptions before distribution.

Then test what happens when the fight doesn't go as planned. Try two bosses
at once, no eligible player, target exit/death/disconnect, a phase change
during warning, reload, removal, chunk unload/restart and another mod
rejecting damage. With the addon installed only on the server, check the
editor fields and rejection of invalid saves too. These checks remain
pending for this example.

For exact signatures, stop reasons, capabilities and field limits, continue to [API reference](API-Reference).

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
