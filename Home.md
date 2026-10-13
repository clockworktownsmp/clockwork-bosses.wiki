# Clockwork Bosses

Clockwork Bosses lets you build complex boss fights around vanilla mobs (wardens for now). You can set arena triggers, health phases, attack sequences, custom skins and audio, player buffs/potions, and loot. This wiki covers **release 0.2.0** and earlier 0.1/beta evidence for **Minecraft 26.3 on Fabric**.

Start with a preset, make an arena, place the encounter in your arena, then tune it in the in-game editor. You can get a fight running without opening any configs, and you can edit bosses on the fly!

## Current release

The current release is **0.2.0**. One Clockwork Bosses jar now contains
gameplay and the optional hosted workshop, including sound uploads. Remove the
old companion jar when upgrading; keep its config/data. The website stays on
Cloudflare. Workshop failures pause browser access while fights continue.

[Workshop setup and migration](Workshop) explains `/boss workshop open`, its
temporary aliases, owner permissions and byte-preserving settings migration.
Native command/file work is asynchronous; chat reports completion after loading.

The release passed 5,216 core audit assertions, all workshop suites and 40
native GameTests both without and with Lithium. Packaged-server checks cover
disabled/unavailable workshop, migration, commands and clean shutdown. Client
checks cover native models and glow-mask pixels with tested EMF/ETF versions.
Melee wind-up now continues while either combatant moves; reach and visibility
are checked at impact. The tendril tint mask excludes body/face UVs.

Rendered multiplayer chase/latency and the reported whole-skin flash still need
an in-game confirmation. [Compatibility and testing](Compatibility-and-Testing)
separates current checks from earlier beta relay and release evidence. A new
jar requires a server/client restart; this preparation did not deploy it.

## Experimental addon development

The development source after 0.1 adds **experimental API revision 1**. Addons can register actions and their editor settings, then use the existing encounter systems. Core attacks, recovery, roar and burrow use that same contract.

- [Addon API](Addon-API): what an API is, what addons own, interruption cleanup and compatibility promises.
- [Lightning addon walkthrough](Lightning-Addon-Walkthrough): follow the actual example from registration through execution and cleanup.
- [API reference](API-Reference): exact contracts, setting limits, capabilities and encounter events.

These features require an API development core on the server; clients installing it must use a matching build. The latest source also adds a native Warden fallback for players without the core client. Neither change is in the released 0.1 jar or covered by its checks. The earlier test installation used `0.2.beta.1`, including the API, optional-client fallback, template schema, potion fixes, permissions and compact editor. New runtime checks remain pending; no stable API compatibility is promised yet.

## Start here

The development source also adds [LuckPerms and other Fabric v1 permissions](Permissions-and-LuckPerms).
You can delegate template editing, preset editing and encounter control separately.
Without a provider answer, administrative access still defaults to operator level 2.
This change compiles and is included in `0.2.beta.1`; permission-provider playtests are pending.

The development source also adds a [compact workshop-colored editor](In-Game-Editor#development-source-compact-workshop-layout):
smaller spacing and adaptive field columns retain Minecraft's normal text size.
It compiles and is included in the installed `0.2.beta.1` build; in-game layout checks are pending.

Core `0.2.beta.2` adds [adjustable pupils](Skins-and-Face-Controls#development-source-pupil-controls) to the native editor and renderer. The matching controls/preview are published at [the Cloudflare workshop](https://workshop.clockworkboss.com). The website is separate from the mod jar; connected editing needs the updated server schema. New in-game checks remain pending.

1. [Install the mod and run your first encounter](Installation-and-Quick-Start).
2. [Choose a template or player-count preset](Templates-and-Presets).
3. [Use the editor](In-Game-Editor) to adjust the fight.
4. [Set activation and arena boundaries](Arenas-and-Activation).
5. [Work through the in-game playtest checklist](Playtest-Checklist) before opening it to players.

## Build your encounter

- [Phases and subphases](Phases-and-Subphases): health stages, attack patterns, Recovery, and roar interludes
- [Combat and targeting](Combat-and-Targeting): attack timing, target rotation, and warnings
- [Player support](Player-Support): arena buffs, minimum max health, and reusable potions
- [Skins and face controls](Skins-and-Face-Controls): player skins, custom PNGs, eyes, and eyebrows
- [Sounds and music](Sounds-and-Music): event clips, voice lines, and encounter tracks
- [Darkness and visual effects](Darkness-and-Visual-Effects): auras, glow, and phase transitions
- [Loot](Loot): searchable item rewards and datapack loot tables

## Keep these three things in mind

- **Match installed client/server builds.** Released 0.1 needs the mod on every client. The later source adds [optional-client support](Compatibility-and-Testing#development-source-optional-client-support); clients without it see native visuals. Restart installations after a code update.
- **Save and Reload saved do different jobs.** Save writes the file. Reload saved applies saved templates to loaded bosses. Save first.
- **Templates and presets are separate.** Editing a preset changes future copies, not encounters already using an active template.

For exact syntax, see [Commands](Commands). For file edits, see [Configuration reference](Configuration-Reference). If something looks off, start with [Troubleshooting](Troubleshooting).

## Release scope

The 0.1 release recorded 4,384 config/media assertions, 1,038 native GUI assertions, and 28/28 native server tests both with and without the supplied server pack. A packaged production jar also passed startup and a spawn/activate/save/remove check in a disposable local pack server.

Those checks do not cover every modpack, real multiplayer latency, or full-pack client play. See the [testing page](Compatibility-and-Testing) for what those checks cover and what still needs testing.
