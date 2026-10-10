# Installation and quick start

This walkthrough creates a two-player encounter called `gatekeeper` from a reusable preset. THE PRESETS ARE NOT FINAL, JUST PLACEHOLDERS FOR NOW. Use a test world or a safe arena while you tune it.

## Requirements

| Component | Version targeted by 0.1 |
| --- | --- |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 |
| Fabric API | 0.161.0+26.3 |
| Clockwork Bosses | 0.1, on both server and client |
| Java runtime | 25 or newer |

Install the universal `clockwork_bosses-0.1.jar` in the client and server mod installations, alongside the matching Fabric setup. Restart the server and every client after replacing the jar. `/boss reload` cannot load new code or update client metadata.

All `/boss` commands require Minecraft's native game-master permission, normally operator level 2.

## 1. Create a template

Run:

```text
/boss create preset 2_players arena_boss
```

This copies the preset's configuration and media into a new active template. For a fresh default instead, use:

```text
/boss create new arena_boss
```

Pick one creation route for that name. Templates use lowercase letters, digits, dots, underscores, or hyphens, with no spaces.

## 2. Set the emergence position

Stand where the boss should emerge, then run:

```text
/boss setspawn arena_boss
```

This saves your block position and dimension. Player-count presets include test-arena coordinates, so replace their location and region settings for your world.

## 3. Select the activation and arena box

For a first encounter, use the same box for entry activation and arena membership:

```text
/boss select activation arena_boss true
```

The selector arrow is selected in your hotbar automatically.

- Left-click to set the first corner.
- Right-click to set the second corner.
- Keep each axis at or below 256 blocks.

The final `true` copies this AREA selection to boss-bar visibility too. That arena also controls configured player support after activation. For separate regions, see [Arenas and activation](Arenas-and-Activation).

## 4. Review and save

Open the template:

```text
/boss template edit arena_boss
```

Check the arena, support settings, health phases, and attacks. The two-player preset starts with 1,400 HP and scale 2.0. Use **Save** to write edits. Use **Reload saved** after saving when you want saved changes applied to already loaded bosses.

## 5. Spawn and activate

```text
/boss spawn arena_boss gatekeeper
```

The boss starts dormant below its saved emergence position. It has no boss bar yet. Spawning is silent; the spawn event sound belongs to activation.

Walk from outside the activation box into it. Being inside when the boss spawns does not count as an entry. You can also test activation directly:

```text
/boss activate gatekeeper
```

Player support and encounter music can begin on activation, including during emergence. Darkness has its own lifecycle and pauses during emergence.

## 6. Check the result

```text
/boss list
```

Walk in and out of the arena, try a phase transition, and check the support settings you enabled. When you're finished with the test:

```text
/boss remove gatekeeper
```

Use a fresh encounter for your next full test. [Compatibility and testing](Compatibility-and-Testing) has a practical pre-launch checklist.

## Upgrading an existing setup

- Back up your templates, media, and world before changing installed versions.
- Update the server and all clients together, then restart them.
- Existing templates and presets are preserved. Missing new settings do not necessarily become enabled.
- Older development folder layouts need to be moved manually into the [template-local layout](Templates-and-Presets). There is no automatic folder migration.
- Use `/boss reload` after configuration or media edits. Code updates still need a restart.
