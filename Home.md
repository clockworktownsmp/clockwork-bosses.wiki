# Clockwork Bosses

Clockwork Bosses turns vanilla Wardens into configurable boss encounters: dormant arena triggers, health phases, attack sequences, custom skins and audio, player support, and rewards. This wiki covers **version 0.1** for **Minecraft 26.3 on Fabric**.

Start with a preset, place the encounter in your arena, then tune it in the in-game editor. You can get a fight running without hand-editing JSON.

## Start here

1. [Install the mod and run your first encounter](Installation-and-Quick-Start).
2. [Choose a template or player-count preset](Templates-and-Presets).
3. [Use the editor](In-Game-Editor) to adjust the fight.
4. [Set activation and arena boundaries](Arenas-and-Activation).
5. [Test the encounter](Compatibility-and-Testing) before opening it to players.

## Build your encounter

- [Phases and subphases](Phases-and-Subphases): health stages, attack patterns, Recovery, and roar interludes
- [Combat and targeting](Combat-and-Targeting): attack timing, target rotation, and warnings
- [Player support](Player-Support): arena buffs, minimum max health, and reusable potions
- [Skins and face controls](Skins-and-Face-Controls): player skins, custom PNGs, eyes, and eyebrows
- [Sounds and music](Sounds-and-Music): event clips, voice lines, and encounter tracks
- [Darkness and visual effects](Darkness-and-Visual-Effects): auras, glow, and phase transitions
- [Loot](Loot): searchable item rewards and datapack loot tables

## Keep these three things in mind

- **Use matching 0.1 jars on the server and every client.** Restart both sides after a code update.
- **Save and Reload saved do different jobs.** Save writes the file. Reload saved applies saved templates to loaded bosses. Save first.
- **Templates and presets are separate.** Editing a preset changes future copies, not encounters already using an active template.

For exact syntax, see [Commands](Commands). For file edits, see [Configuration reference](Configuration-Reference). If something looks off, start with [Troubleshooting](Troubleshooting).

## Release scope

The 0.1 release recorded 4,384 config/media assertions, 1,038 native GUI assertions, and 28/28 native server tests both with and without the supplied server pack. A packaged production jar also passed startup and a spawn/activate/save/remove check in a disposable local pack server.

Those checks do not cover every modpack, real multiplayer latency, or full-pack client play. The [testing page](Compatibility-and-Testing) explains the useful limits without making you read a development diary.
