# Arenas and activation

Activation decides **when the fight starts**. The arena decides **who sees the boss bar and receives configured encounter support**. They can share a box or use separate regions.

## Select a box

```text
/boss select activation my_boss
/boss select arena my_boss
```

Run the selector you need, then left-click for corner one and right-click for corner two. The arrow is automatically selected in the hotbar and belongs to your active selector session; ordinary arrows stay ordinary.

To use the same box for both settings:

```text
/boss select activation my_boss true
```

For activation selection, sneak + right-click switches between yellow **AREA** and red **REDSTONE** mode. Combined activation/arena selection stays in AREA mode. To stop selecting:

```text
/boss select cancel
```

Each box axis is limited to **256 blocks**. Invalid or oversized boxes in hand-edited files are ignored. Holding the selector button does not repeatedly select or start mining after completion; a fresh click restores normal input.

## Activation behavior

| Trigger | What starts the encounter |
| --- | --- |
| Player area | A player crosses from outside the configured box to inside. |
| Player radius | A player crosses into a sphere centered on the emergence position. |
| Redstone | The selected block changes from an off signal to an on signal. |
| Command | `/boss activate <name>` manually activates the dormant boss. |

Spawning while players are already inside does not activate the boss. Trigger edits on reload establish a fresh occupancy baseline.

Dormant activation is checked every **10 game ticks**, about half a second at normal speed. Keep redstone pulses on for at least **10 ticks** so the check can observe the rising edge.

## Radius regions

Use the editor's shape controls or edit these fields. This is a partial template example:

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
- The selection arrow saves box mode. Use the editor or configuration for radius mode.

Save file changes and run `/boss reload` to apply them.

## Dormant and emerging

A newly spawned boss waits invisibly below its saved emergence position, with AI disabled. Its hidden depth scales with size: **5 blocks at scale 1**, **10 at scale 2**, and **20 at scale 4**.

Activation moves it back to the saved position before Minecraft's emergence sequence. Dormant bosses have no boss bar. Their configured underground Darkness can still affect nearby players from the actual hidden position.

Configured player support begins after activation for players in the arena, including during emergence and for late arrivals. Encounter music also starts on activation. Darkness itself has no aura during emergence.

## Arena membership matters

The boss-bar region also bounds configured support and encounter music. It helps bound target selection; [follow range and beam range](Combat-and-Targeting) add their own limits.

Test region edges and height, not just the floor outline. A sphere is spherical. Someone standing well above the fight may be outside even when their map position looks right.
