# Compatibility and testing

Version 0.1 targets Minecraft 26.3, Fabric Loader 0.19.5, and Fabric API 0.161.0+26.3. Install the same Clockwork Bosses version on the server and every connecting client.

## What the release checked

The 0.1 release recorded:

- **4,384** config/media assertions
- **1,038** native GUI assertions
- **28/28** native server tests, both with and without the supplied server pack
- A production-jar startup and spawn/activate/save/remove check in a disposable local pack server, followed by normal shutdown

Native GUI assertions are not a substitute for a person using every GUI scale and preview control. These results do not establish real multiplayer latency behavior, full-pack client play, or compatibility with every mod combination.

## Targeted compatibility work

Earlier targeted checks in the same release line covered:

- Native server tests with and without **Lithium 0.26.2+mc26.3**
- **2,700 native model comparisons** in an isolated client with **Sodium 0.9.2+mc26.3**, **ETF 7.2.4**, **EMF 3.3.8**, and Lithium
- Offhand ownership and transfer cases, including copied stacks, changed counts/data, replacement offhand items, and ordinary-totem conversion in the supplied pack

Recovery guards native `Brain.tick` behavior calls while preserving Lithium's optimized implementations, memory expiry, and sensors. Only marked recovering bosses pause behavior execution.

Normal Wardens and foreign emissive textures keep their own rendering/AI paths. Custom file audio uses native channels without a resource-pack SoundInstance, so mods that process only `SoundEngine.play` may not apply their effects to these clips.

Better Combat, Combat Roll, visual encounters, real connection loss, and full multiplayer interactions still need hands-on checks in the intended pack. The supplied pack result is evidence for that tested setup, not a blanket compatibility list.

## Pre-launch checklist

Use a disposable world or a backed-up test copy of the intended setup.

1. **Load and permissions:** join with matching jars; verify operator commands and that ordinary users cannot edit.
2. **Lifecycle:** create/copy a template, set spawn, select regions, spawn dormant, activate, save/reload, and remove.
3. **Activation:** test outside-to-inside entry, already-inside spawn, redstone edges, dimensions, and region height.
4. **Combat:** cross every health cutoff; check melee/beam timing, close-range priority, target rotation, blocked swings, and cancelled wind-ups.
5. **Sequences:** test ordered/random subphases, Recovery, roar interludes, and phase/reload interruption.
6. **Support:** test late entry, exit/re-entry, health-percentage restoration, overlapping arenas, full inventory, moved offhand items, potion cooldown, death, and reconnect.
7. **Media and UI:** test the skin/eye/brow preview at your GUI scale, first-use audio downloads, phase/death sounds, music exit/fade, resource reload, and live glow.
8. **Rewards:** verify enabled source, expected default items, quantity/chance settings, vanilla-drop policy, and a single reward execution on death.
9. **Multiple clients:** repeat important cases with actual players and the network conditions you expect.

A successful isolated check is a good start. The last step is where packet timing and overlapping player behavior get their turn.

## Compatibility capture

Capture is operator-only, bounded, and disabled by default:

```text
/boss debug on
/boss debug status
/boss debug dump
/boss debug off
/boss debug clear
```

Use it around a focused reproduction of attack/support behavior. It does not add a periodic AI snapshot system or diagnostic packet stream. Configuration, skin, sound, and encounter errors still provide normal warnings.

## Build from source

Build requirements: **Java 25** and the repository's **Gradle 9.7.0 wrapper**. Fabric/Minecraft versions are defined in `gradle.properties`.

Windows:

```text
.\gradlew.bat build
```

Linux/macOS:

```text
bash ./gradlew build
```

The universal client/server jar is written to `build/libs/`. `build` includes the dependency-free `auditChecks` suite. Native GameTests are a separate check.

Portable local checks on Windows:

```text
.\gradlew.bat auditChecks runGametest
```

Linux/macOS:

```text
bash ./gradlew auditChecks runGametest
```

GameTests create a disposable world under `build/combat-gametest`; they do not require a production server. The separate `runClientcheck` task loads native model assets, compares transformed poses, reports its result, and closes. Development test mods are excluded from the universal jar.

Keep source, bundled presets/assets, regression fixtures, and wrapper files in version control. Keep runtime worlds, private server configuration, credentials, logs, caches, and generated builds out.
