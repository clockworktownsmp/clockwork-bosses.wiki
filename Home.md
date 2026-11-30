# Clockwork Bosses development

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Let's build a boss. Start with the native creation wizard, get a small fight
working, then add your models, moves, music and rewards. This wiki follows the
supplied **0.3.1-beta.17+build.5** development build. Its version name contains
beta, but promotion to the official beta is still waiting on Modrinth.

1. [Install matching server and client JARs](Installation-and-Quick-Start).
2. [Create a boss](Creating-a-Boss) from the starter, a preset or your server default.
3. Give it [phases and moves](Moves-and-Sequences), then try the encounter.
4. Add [animation visibility and opacity](Animation-Visibility-and-Opacity)
   and [particle randomness or ground collision](Particle-Randomness-and-Ground-Collision).
5. [Import the right audio category](Sounds-and-Music#current-development-audio-import),
   save your boss, reload saved settings and [playtest it](Playtest-Checklist).

The libraries now run down the left side. New/Import/Export and Organize sit
above the browser. Reusable assets offer Duplicate and Trash/Restore;
template libraries use Hide/Show, and Presets offer Create boss. Search, Drafts and Refresh
share their own row. [Libraries and assets](Libraries-and-Assets#current-native-library-layout)
shows where things moved.

## Native version and hosted builder are separate

The [dev builder](https://dev.clockworkboss.com/) now admits exact native
**0.3.1-beta.17+build.5**. It remains an unnumbered development website
(`web_version: null`), separate from official beta promotion. Beta Workshop
**0.3.1-rc.3** still admits **beta.13 builds 23/24**; stable stays separate.

Build.5 is packaged with beta routing. To test through dev, use
`testing_channel=development`, reload Workshop and obtain a fresh owner link.
[The connection steps](Workshop#connect-build5-to-development) explain the
exact settings and save scopes. Reading this wiki alone doesn't connect a server.

Want to start in the browser? It can use your server default for a detached
draft. Set or clear that default in-game. Work through the eight pages, use
Reset, preview the setup and listen to the sounds, then choose **Open template editor**
to keep going in the full editor. Placement and guided validation stay in-game.
See [Workshop](Workshop) and [the testing record](Compatibility-and-Testing).

## What's new since the earlier wiki

- Native creation wizard, per-page resets, a selected server default and a
  direct route into the full editor after creating the boss.
- Vertical library navigation, revised actions/search/drafts and an OGG-only
  audio Browse list. Music review and Confirm now use the same chosen category.
- Per-object animation windows and keyed opacity, including native EMF body parts.
- Ground collision and per-property Randomness ranges for particles.
- EMF/ETF coexistence, painted-glow face overlays, smoother custom animation
  at high world ages, secondary-shape validation and bounded effects fixes.

[Compatibility and testing](Compatibility-and-Testing) records what was checked
and what still needs players, native graphics or performance testing.

<details>
<summary>Published beta.13 build.23 reference and earlier history</summary>

Let's build a boss. Start with a template, give it a model and some moves,
then place the encounter in your world. You can start small and build up the
fight as you go. The native test baseline is **0.3.1-beta.13+build.23**; the matching hosted builder is **Workshop 0.3.1-rc.2**.

1. [Install the matching server and client](Installation-and-Quick-Start).
2. Open [Templates and Presets](Templates-and-Presets), choose **New**, and save
   your first template.
3. Build an attack in [Moves](Moves-and-Sequences), or follow
   [the tracking-fireball tutorial](Making-a-Tracking-Fireball).
4. Add a model, animation and equipment through [Libraries](Libraries-and-Assets).
5. Set the arena and activation, spawn the encounter, then run
   [the playtest checklist](Playtest-Checklist).

New bosses start with a **32-block Radius arena**. Existing templates keep
their saved arena behavior. Use [Arenas and activation](Arenas-and-Activation)
to change the arena or entry trigger deliberately.

The beta adds a common library browser, reusable sequences, imported GLB
bodies, authored animations and props, visual emergence, independently animated
shapes and particle emitters. [Saved models and animations](Saved-Models-and-Animations)
explains which settings affect presentation and which opt into controlled
weapon damage. [Portable boss projects](Portable-Boss-Projects) explains how
to move a whole encounter with its dependencies.

The [beta boss builder](https://beta.clockworkboss.com/) is now published as
**Workshop 0.3.1-rc.2**, supporting exact native **0.3.1-beta.13+build.23**.
Use [the beta connection steps](Workshop#connect-your-build23-server) for your
server. Installing JARs, connecting the website and reloading a saved encounter
remain separate operations.

Photon is unsupported for this beta. Focused Wardigo checks passed with shader
mods absent, shaders off and Complementary. The two-player multiplayer pass
is deferred. See [Compatibility and testing](Compatibility-and-Testing) for
the evidence and its scope.

## Build.23 authoring catch-up

The native skin page now opens the named Skins library beside the filename
dropdown. Choose a compatible independent Warden skin, save the boss and reload
saved settings for a loaded encounter. [The walkthrough](Skins-and-Face-Controls#choose-a-library-skin-in-native-build23)
shows the steps.

The published beta builder adds a shared model/equipment/effect scene, authored
animation playback, typed asset metadata editors and private linked-sequence
customization. Read [Previewing models and effects](Previewing-Models-and-Effects)
and [the save scopes](Moves-and-Sequences#customize-a-linked-sequence-in-the-local-web-candidate)
before editing shared content. The final local capture and 12-row upload/drop
matrix are now verified. The standalone kit and bounded browser smoke are
separate from authenticated server editing and gameplay. Publication does
not complete the remaining owner, native, graphics or performance checks.

<details>
<summary>Earlier version reference and checkpoint notes</summary>

The current native stage is **0.3.1-beta.4+build.1**: [surface layers and easing](Surface-Layers-and-Easing). It adds independently animated beams/rings and shared easing controls. Website publication remains separate.

The **0.3.1-beta.3+build.1** checkpoint adds
[client graphics settings](Client-Graphics-Settings), Mod Menu access and
`/boss config`. The published build.14 documentation below remains the website
baseline until the separate hosting update. Packaged client checks and the
dedicated-server effect checks passed; this documentation commit does not
publish a new site.

This is the **dev branch** guide for **0.3.1-beta.2+build.14**. The public release
is still **0.2.2**, with its own [public-release page](Public-Release-0.2.2).
These development changes stay on `dev`; this update leaves the published
[public wiki](https://github.com/clockworktownsmp/clockwork-bosses/wiki) on
`master` unchanged. Earlier beta checkpoints below are labelled separately.

## Current development guide: build.14

**0.3.1-beta.2+build.14** is the current development delivery. Start with
[Moves and sequences](Moves-and-Sequences), then [make a tracking fireball](Making-a-Tracking-Fireball).
The full server, matching full/companion client and optional addon set must match.
Use one client distribution, restart after jar changes, and keep the 0.2.2 stable,
0.3.0 beta and current development installations separate.

| Channel | Core | Workshop |
| --- | --- | --- |
| Public/stable | 0.2.2 | [Production Workshop](https://workshop.clockworkboss.com/) |
| Separate beta baseline | 0.3.0 | [Beta Workshop](https://beta.clockworkboss.com/) |
| Development | 0.3.1-beta.2+build.14 | [Development Workshop](https://dev.clockworkboss.com/), explicitly admitting builds 12, 13 and 14 |

The development build adds the Moves library, unified action picker, attack
wizard, timeline/cues, moving/detonating effects and expanded particle controls.
Build.13 keeps shared-media listing usable around non-media archives; build.14
makes mouth height/forward placement follow captured boss scale. Existing moves
need no recreation. These are development features, not new stable promises.

The delivered checks cover source/build, geometry and exact-jar authoring paths;
they aren't fresh rendered gameplay, real-owner login, multiplayer or performance
acceptance. See [Versions](Versions-and-Release-Status) and
[Compatibility and testing](Compatibility-and-Testing). Earlier sections below
retain their own checkpoints and don't describe every later delivery.

## Earlier beta.12 skin/preset checkpoint

The shared-skin and revised-preset implementation is complete locally. This
candidate adds the shared Clockwork Warden skin, new face/glow
defaults, and four supplied eight-phase presets for 2/3/4/10 players plus the
sounds example. The former six player-count presets no longer ship; installed
files stay intact. See [Templates and presets](Templates-and-Presets) and
[Skins and face controls](Skins-and-Face-Controls#beta12-candidate-shared-skins-and-new-face-defaults).

The core source is committed and pushed on `dev` at
[4de7f1e](https://github.com/clockworktownsmp/clockwork-bosses/commit/4de7f1ef65e19ac4527584cc8ce77cc7a7ce8ad4).
The matching local Workshop implementation and scoped browser/API checks are
complete. It is still a private development capture, not a declared or deployed
beta website release. Native Minecraft delivery/rendering, fights, genuine owner
login and listening remain unverified, and a Windows draft-PNG rename failure
still needs resolution/retesting. This is a documentation handoff, not full
release acceptance or a stable 0.2.2 update. Older checkpoint sections below keep
their own version and evidence limits.


Create a boss template, customize its fight, then spawn bosses from it wherever you need them. Clockwork Bosses uses vanilla mobs (Wardens for now), with settings for arena triggers, health phases, attack sequences, custom skins and audio, player buffs/potions, and loot. This development guide targets **0.3.1-beta.2+build.14** for **Minecraft 26.3 on Fabric**. The public **0.2.2** release has [its own page](Public-Release-0.2.2); **0.3.0 beta** and earlier checkpoints keep their version labels.

Start with a preset, make an arena, place your boss, then adjust the fight in the in-game editor. You can get it running without opening a config file. Templates are reusable, too, so you don't have to set everything up again for every boss!

## Public release: 0.2.2

Use [the separate 0.2.2 page](Public-Release-0.2.2) for the public release,
matching jars and shared music. Moves, the attack wizard and the tracking-fireball
tutorial in this branch describe development builds.

## Earlier beta.9 public-beta checkpoint

**0.3.0-beta.9** is built and has passed isolated core/native/editor checks. Try it in a separate test installation with matching client and server jars. It adds a maximum target time, previews that follow the expression you're editing, and commands for updating older template documents safely.

The stable release is **0.2.2**. A candidate build isn't a live-server installation or a stable release. Workshop beta **0.3.0-rc.7** is now deployed and explicitly supports beta.9. That website update doesn't install or restart a Minecraft jar. [Versions and release status](Versions-and-Release-Status) separates the artifact and website checkpoints; [Compatibility and testing](Compatibility-and-Testing#local-tested-candidate-030-beta9) records what passed and what still needs human testing.

## Experimental addon development

The action API is included in stable 0.2.0 and beta.6, but it's still **experimental revision 1**. You can add your own actions and editor settings and use the encounter systems already in the mod. The mod being stable doesn't mean an addon built for one version will work with another.

- [Addon API](Addon-API): what addons own, interruption cleanup and compatibility limits.
- [Lightning addon walkthrough](Lightning-Addon-Walkthrough): the example from registration through execution and cleanup.
- [Optional attack addons](Attack-Addons): the local lightning update, returnable fireball, wither skull and baby-zombie wave, with exact-core builds and pending playtests.
- [Attack addon settings](Attack-Addon-Settings): damage, minion stats, speed, cadence, defaults and limits.
- [API reference](API-Reference): methods, settings, capabilities and encounter events.

Build an addon against the exact core version it will run with. Some addons also require a client installation; native-only server addons do not automatically require one.

## Start here

1. [Install the mod and run your first encounter](Installation-and-Quick-Start).
2. [Choose a template or player-count preset](Templates-and-Presets).
3. [Use the in-game editor](In-Game-Editor), or [connect the hosted Workshop](Workshop).
4. [Set activation and arena boundaries](Arenas-and-Activation).
5. [Work through the playtest checklist](Playtest-Checklist) before opening the encounter to players.

Stable 0.2.2 retains optional client support, permission nodes, the compact editor, pupils, shared schema and spatial audio. [Permissions and LuckPerms](Permissions-and-LuckPerms) explains delegated access. Provider-specific playtests still need their own results.

**Local beta.6** adds encounter PvP protection, safer potion placement with Better Combat and cosmetic eyebrow expressions. It is packaged and automatically tested, but has not been deployed. The hosted beta compatibility gap remains recorded separately. [Versions and release status](Versions-and-Release-Status) is the starting point for those distinctions.

[Boss Observatory and Test Mod](Boss-Observatory-and-Test-Mod) covers the separate development testing tool. Its local stability runner and report viewer are available in source; the complete native GUI/shared-service workflow is unfinished.

## Build your encounter

- [Phases and subphases](Phases-and-Subphases): health stages, attack patterns, Recovery, and roar interludes
- [Combat and targeting](Combat-and-Targeting): attack timing, target rotation, and warnings
- [Player support](Player-Support): arena buffs, minimum max health, and reusable potions
- [Skins and face controls](Skins-and-Face-Controls): player skins, custom PNGs, eyes, and eyebrows
- [Sounds and music](Sounds-and-Music): event clips, voice lines, and encounter tracks
- [Darkness and visual effects](Darkness-and-Visual-Effects): auras, glow, and phase transitions
- [Loot](Loot): searchable item rewards and datapack loot tables

## Keep these three things in mind

- **Match installed client/server builds.** Stable 0.2.2 supports clients without Clockwork Bosses through the native fallback. Clients using the editor, custom visuals or audio need the matching core build. Other mods can still require clients. Restart after a jar update.
- **Save and Reload saved do different jobs.** Save writes the file. Reload saved applies saved templates to loaded bosses. Save first.
- **Templates and presets are separate.** Editing a preset changes future copies, not encounters already using an active template.

For exact syntax, see [Commands](Commands). For file edits, see [Configuration reference](Configuration-Reference). If something looks off, start with [Troubleshooting](Troubleshooting).

## Release scope

The earlier **0.1** release recorded 4,384 config/media assertions, 1,038 native GUI assertions, and 28/28 native server tests both with and without the supplied server pack. A packaged production jar also passed startup and a spawn/activate/save/remove check in a disposable local pack server.

Those checks do not cover every modpack, real multiplayer latency, or full-pack client play. See the [testing page](Compatibility-and-Testing) for what those checks cover and what still needs testing.

<a id="031-beta1-api-development"></a>

## 0.3.1-beta.2 API development

The current numbered delivery is **build.14**. [Moves and sequences](Moves-and-Sequences)
covers reusable actions and boss-specific edits; [the fireball tutorial](Making-a-Tracking-Fireball)
walks through a tracking projectile-style Effect. [Effects and typed action fields](Effects-API)
keeps the advanced controls and experimental API limits together. Development
Workshop publication doesn't install a Minecraft jar or turn this into stable
0.2.2. Older checkpoint results remain tied to their original artifacts.

</details>

</details>
