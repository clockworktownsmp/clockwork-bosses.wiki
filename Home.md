# Clockwork Bosses 0.2.2

**Public release 0.2.2 · Minecraft 26.3 / Fabric.** [Release boundaries](Versions-and-Release-Status#release-boundaries).

Let's build a boss. Start with a template, set up its arena, give it health
phases and attacks, then try the encounter in your world. You can change
skins, sounds, player support and loot in the in-game editor without opening
a configuration file.

This wiki is for **public release 0.2.2**, on **Minecraft 26.3 / Fabric**.
It mirrors the release documentation alongside the
[GitHub wiki](https://github.com/clockworktownsmp/clockwork-bosses/wiki).
The hosted [Workshop builder](https://workshop.clockworkboss.com/) stays at the
site root. Its login and server connection are separate from reading this wiki.

## Start here

1. [Install matching 0.2.2 jars and make your first boss](Installation-and-Quick-Start).
2. [Choose a template or preset](Templates-and-Presets).
3. [Select the activation and arena](Arenas-and-Activation).
4. [Edit the fight](In-Game-Editor), then **Save → Reload saved → test**.
5. [Work through the playtest checklist](Playtest-Checklist) before inviting players.

## What's in 0.2.2

The release adds shared encounter music and the bundled `boss1.ogg` and
`boss2.ogg` tracks. Choose a Library source and filename in **Sounds → Music**;
neither song is selected automatically. [Sounds and music](Sounds-and-Music#shared-music-library-022)
explains the source, limits and backups.

Gameplay retains the 0.2.1 baseline: pupils, the burrow visibility fix, full
native emergence timing and saved-box arenas. The core and Workshop connection
come in one universal jar. Clients using the editor, custom visuals or audio
need the matching jar; clients without it use the native fallback, subject to
other installed mods' requirements.

The newer Moves library, scripted attack builder, imported boss models,
custom animation authoring and portable boss projects are outside this release.
See [release boundaries](Versions-and-Release-Status#release-boundaries).

## Build your encounter

- [Phases and subphases](Phases-and-Subphases): health stages and attack sequences.
- [Combat and targeting](Combat-and-Targeting): native attacks, reach and target changes.
- [Player support](Player-Support): arena buffs, fight health and reusable potions.
- [Skins and face controls](Skins-and-Face-Controls): PNG skins, eyes and pupils.
- [Sounds and music](Sounds-and-Music): event clips, voices and encounter tracks.
- [Darkness and visual effects](Darkness-and-Visual-Effects): auras and phase changes.
- [Loot](Loot): item rewards and datapack loot tables.

## Save, reload and share

**Save** writes the selected template. **Reload saved** applies saved templates
to loaded bosses. Editing a preset changes future copies; it doesn't update
templates already copied from it. A JSON export keeps shared music references,
so bring the selected audio files separately when moving servers.

Use [Commands](Commands) and [Configuration reference](Configuration-Reference)
for exact syntax and limits. [Workshop](Workshop) covers connected editing;
[Troubleshooting](Troubleshooting) covers common problems. The
[release record](Public-Release-0.2.2) and [testing evidence](Compatibility-and-Testing#stable-022-music-backport)
keep recorded checks separate from fresh gameplay acceptance.
