# Arenas and activation

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Set up the arena and activation before you spawn the boss. The arena decides
who participates and sees the boss bar; activation decides what starts the
encounter. New command-created bosses and library drafts start in **Radius**
mode with **32 blocks** of radius. Older files without an explicit arena shape
keep their box behavior. Radius arena distance is 3D from the Warden, while a
radius activation trigger measures from the saved emergence position. See [Commands](Commands#region-selection) and [the quick start](Installation-and-Quick-Start).


<details>
<summary>Earlier version reference and checkpoint notes</summary>

Activation is **what starts the fight**. The arena controls **who sees the boss bar and gets the player support you've enabled**. You can use the same box for both, or give them separate areas.

## Select a box

```text
/boss activation my_boss
/boss arena my_boss
```

Run the selector you need, then left-click for corner one and right-click for corner two. The arrow is automatically selected in your hotbar. It belongs to your active selector session; ordinary arrows still work normally.

Activation and arena save independently. To use the same box for both, run each command and select the same corners twice. There is no combined true/false option.

For activation selection, sneak + right-click switches between yellow **AREA** and red **REDSTONE** mode. Arena selection always stays in AREA mode. To stop selecting:

```text
/boss cancel
```

Each box axis is limited to **256 blocks**. Invalid or oversized boxes in hand-edited files are ignored. Holding the selector button does not repeatedly select or start mining after completion; a fresh click restores normal input.

## Activation behavior

| Trigger | What starts the encounter |
| --- | --- |
| Player area | A player crosses from outside the configured box to inside. |
| Player radius | A player crosses into a sphere centered on the emergence position. |
| Redstone | The selected block changes from an off signal to an on signal. |
| Command | `/boss activate <name>` manually activates the dormant boss. |

Spawning while players are already inside does not activate the boss. Reloading changed triggers resets which players count as already inside.

The boss checks for activation every **10 game ticks**, about half a second at normal speed. Keep a redstone pulse on for at least **10 ticks** so the boss can catch the change from off to on.

## Radius regions

Choose the shape in the editor, or edit these fields in your template. This example only shows the fields you need:

```json
{
  "activation": {
    "type": "player_enter_radius",
    "radius": 32.0
  },
  "boss_bar": {
    "visibility_area": {
      "shape": "radius",
      "radius": 32.0,
      "dimension": ""
    }
  }
}
```

Both radii are full 3D distances, including height, bounded to **1–256 blocks**.

- The activation sphere stays centered on the emergence position.
- A radius boss-bar arena follows the Warden and shares membership with player buffs.
- The selection arrow saves box mode. In **beta.9 build.4**, use `/boss arena my_boss radius 64` for radius mode (1–256 blocks). Activation, saved corners and any dimension restriction are preserved. Use `/boss reload` for existing bosses.

Save file changes and run `/boss reload` to apply them.

## Dormant and emerging

A newly spawned boss waits invisibly below its saved emergence position, with AI disabled. Its hidden depth scales with size: **5 blocks at scale 1**, **10 at scale 2**, and **20 at scale 4**.

Activation moves it back to the saved position before Minecraft's emergence sequence. Dormant bosses have no boss bar. Their configured underground Darkness can still affect nearby players from the actual hidden position.

Once you activate the boss, players in the arena receive the support you enabled, even during emergence or if they arrive late. Encounter music also starts on activation. Darkness itself has no aura during emergence.

## Arena membership matters

Your boss-bar area also sets the boundaries for player support and encounter music. It helps determine who the boss can target, with [follow range and beam range](Combat-and-Targeting) adding their own limits.

Walk around the edges and test the height too. With a sphere, someone standing high above the fight can be outside the arena even when they look close enough on the map.

</details>
