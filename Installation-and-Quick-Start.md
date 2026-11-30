# Installation and quick start

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Install the supplied development build

Start with Minecraft **26.3**, Java **25**, Fabric Loader **0.19.5 or newer**
and a compatible Fabric API. The current baseline uses **0.161.0+26.3**.

| Where | Install |
| --- | --- |
| Dedicated server or single-player host | `clockwork_bosses-0.3.1-beta.17+build.5.jar` |
| Client | The matching full JAR **or** `clockwork_bosses-client-0.3.1-beta.17+build.5.jar`. Choose one client distribution. |

The companion declares Mod Menu **21.0.0+** and Text Placeholder API
**3.2.0+26.3**. Use the supplied matching dependencies, and check optional
addons against the exact core build. Stop the game/server before replacing
JARs, then restart. Update the full server too; changing only the companion
won't fix an older server's audio importer or validation.

## Make your first boss

1. Run `/boss template edit`, open **Templates**, then choose **New**.
2. Choose **Ready-to-fight starter**, a boss preset, or **Server default**
   if one is configured. Give the boss an unused lowercase template ID,
   such as `gatekeeper`.
3. Work through the [creation wizard](Creating-a-Boss). Choose where the boss
   spawns, what activates it and where the arena is. Check phases, sounds and rewards.
4. On Review, resolve the listed issues, then choose **Create boss**.
5. Choose **Open template editor** for more detail. Further changes need
   **Save**. Use **Reload saved** for an encounter that is already loaded.

For a disposable test, `/boss spawn gatekeeper gatekeeper_test here` places
an instance at your command location. `/boss activate gatekeeper_test` wakes
it; `/boss remove gatekeeper_test` removes that instance afterward. Saving a
spawn on the template is separate from using `here` for one instance.
The wizard's **Spawn test boss** action requires the relevant spawn permission.

## Use the native editor for this version

You can also use the [matching dev builder](https://dev.clockworkboss.com/),
which now admits exact beta.17 build.5. The website remains development with
no numbered web release. Beta and stable hosts keep their older declarations.

Build.5 still defaults to beta routing. On an already enabled test server,
set `testing_channel=development` while keeping `use_build_channel=true`, run
`/boss workshop reload`, then obtain a fresh `/boss workshop open` link.
[The full connection steps](Workshop#connect-build5-to-development) explain
the owner/session and channel boundaries. Use the native wizard for placement,
guided validation and setting/clearing the server default.

The full JAR hosts the API, so keep it installed on the server. In the web
creation flow, you're working on a detached draft before moving into the full
editor. Save draft and Publish are separate steps. Use [the playtest checklist](Playtest-Checklist)
before opening the fight to players. Public [0.2.2](Public-Release-0.2.2)
keeps its own instructions.

<details>
<summary>Published beta.13 build.23 reference and earlier history</summary>

## Install build.23

Use Minecraft **26.3**, Java **25**, Fabric Loader **0.19.5 or newer** and
compatible Fabric API. The frozen baseline uses Fabric API **0.161.0+26.3**.

| Where | Install |
| --- | --- |
| Dedicated server or single-player host | `clockwork_bosses-0.3.1-beta.13+build.23.jar` |
| Multiplayer client | The matching full JAR **or** `clockwork_bosses-client-0.3.1-beta.13+build.23.jar`. Choose one distribution. |

The companion's declared dependencies include Mod Menu **21.0.0+** and
Placeholder API **3.2.0+26.3**. Use the exact supplied dependency setup.
Optional addon JARs must match the full core they run with. See
[Attack addons](Attack-Addons) before carrying an older addon into this beta.
Restart the server and clients after replacing JARs.

## Make a first boss

Let's make a small encounter first. Open `/boss template edit`, choose
**Templates → New**, and give it an unused lowercase template ID, like
`gatekeeper`. Wait for the move catalog to load, then use **Save** to create
the template. If you'd rather start with commands:

```text
/boss create new gatekeeper
/boss template edit gatekeeper
```

New templates start with a 32-block Radius arena. Before spawning, check the
arena, activation, health phases and player support. Want a starting point
instead? Use **Presets → Create boss**, then change the copied spawn and arena
to fit your world.

Add a simple [saved move](Moves-and-Sequences), save the boss, then place an
instance at your command location:

```text
/boss spawn gatekeeper gatekeeper_test here
/boss activate gatekeeper_test
```

That optional `here` places this instance at your location. To save a spawn
location on the template, use `/boss setspawn gatekeeper`. Keep the last two
editor steps in mind: **Save** writes the boss settings, then **Reload saved**
applies saved changes to encounters that are already loaded.

When finished with the test instance:

```text
/boss remove gatekeeper_test
```

## Navigate the editor

There's a lot you can edit here, so sections start collapsed. Open the group
you need as you go. At GUI scale 3× or higher, the first opening suggests
2× or lower to give the controls more room. Left-click cycles a short option
list forward; right-click goes backward. Five or more choices use a dropdown.

Use [the editor guide](In-Game-Editor) for previews and saving, and
[Libraries](Libraries-and-Assets) for reusable assets. Start with a disposable
encounter and work through [the checklist](Playtest-Checklist).

## Match the beta server and website

Use the delivered build.23 full server and an exact matching full or companion
client. The full server supplies HTTP authoring; the client companion doesn't
serve that API. Optional addon packages still need an exact-core compatibility
check before use with this beta.

The [published beta builder](https://beta.clockworkboss.com/) is Workshop
**0.3.1-rc.2**, admitting exact **0.3.1-beta.13+build.23**. Build.23's packaged
development channel still defaults to dev. On an already enabled test server,
set `testing_channel=beta`, keep `use_build_channel=true`, reload with
`/boss workshop reload`, then obtain a fresh `/boss workshop open` link.
[The connection walkthrough](Workshop#connect-your-build23-server) explains
the settings, owner checks and channel identities. Keep public 0.2.2 on its
[stable guide](https://workshop.clockworkboss.com/wiki/).

<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Installing development build.14

Choose your channel before installing. The stable instructions below are for
**0.2.2**. Current development is **0.3.1-beta.2+build.14** on Minecraft 26.3,
Java 25, Fabric Loader 0.19.5+ and compatible Fabric API (the delivered baseline
is 0.161.0+26.3).

| Installation | Build.14 file |
| --- | --- |
| Dedicated server or single-player host | `clockwork_bosses-0.3.1-beta.2+build.14.jar` |
| Modded multiplayer client | `clockwork_bosses-client-0.3.1-beta.2+build.14.jar` **or** the matching full jar |

Keep **one** client distribution, replace older copies and restart. The companion
doesn't host encounters in single-player. Install the four matching optional
addon jars on the full-core server, replacing the same addon IDs; no extra client
addon jars are required for their native entities. Their compatibility version
suffixes pin build.14 even where the base addon version is unchanged.

Use [Moves and sequences](Moves-and-Sequences) and [the tracking-fireball tutorial](Making-a-Tracking-Fireball)
for the current authoring route. The dev Workshop admits exact builds 12, 13 and
14. It does not install jars. Existing explicit Workshop origin pins stay in
place: use [the channel instructions](Workshop#build14-development-workshop) to
deliberately select development. Keep a separate world/config and backups.

Let's make a boss! We'll start with a reusable preset and turn it into a two-player encounter called `gatekeeper`. **The presets are still placeholders**, so expect to do some tuning. Use a test world or a safe arena while you work on it.

<a id="optional-client-support-in-020"></a>

## Optional client support in 0.2.2

Install `clockwork_bosses-0.2.2.jar` on the server. Players can join without this mod and see the native Warden fallback. That fallback wasn't available in the older 0.1 release.

Players who want the editor, skins, glow, custom sounds, music and enhanced animation timing need the matching 0.2.2 client jar. Players without it still get server combat, phases, native bars/particles, scale, rewards and player support, with vanilla appearance. Other mods/addons may still need their own client installation.

[Compatibility and testing](Compatibility-and-Testing) records automated coverage
and the rendered multiplayer/latency checks that remain manual.

## Requirements

| Component | Version targeted by 0.2.2 |
| --- | --- |
| Minecraft | 26.3 |
| Fabric Loader | 0.19.5 |
| Fabric API | 0.161.0+26.3 |
| Clockwork Bosses | 0.2.2 on server; matching optional client |
| Java runtime | 25 or newer |

Use the universal `clockwork_bosses-0.2.2.jar` on the server and on clients using the enhanced features, with the matching Fabric setup. When upgrading, remove the old companion jar and keep its config/data. Restart the server and every client after replacing the jar. `/boss reload` applies saved settings; it can't load new code or update client metadata.

Core administration defaults to Minecraft game-master permission, normally operator level 2, unless a [permission provider](Permissions-and-LuckPerms) grants or denies the relevant node. Workshop login/reload requires native owner permission, normally operator level 4; ordinary boss permission grants do not grant Workshop ownership.

## 1. Create a template

Run:

```text
/boss create preset 2_players arena_boss
```

This copies the preset's configuration and media into a new active template. For a fresh default instead, use:

```text
/boss create new arena_boss
```

Choose one of these commands for that template name. Templates use lowercase letters, digits, dots, underscores, or hyphens, with no spaces.

## 2. Set the emergence position

Stand where the boss should emerge, then run:

```text
/boss setspawn arena_boss
```

This saves your block position and dimension. The player-count presets come with test-arena coordinates, so set the location and regions for your own world.

## 3. Select the activation and arena box

For a first encounter, use the same box for entry activation and arena membership:

```text
/boss activation arena_boss
/boss arena arena_boss
```

The selector arrow is automatically selected in your hotbar.

- Left-click to set the first corner.
- Right-click to set the second corner.
- Keep each axis at or below 256 blocks.

Select the activation and arena boxes separately. The arena controls boss-bar visibility and configured player support after activation. Saving one selection leaves the other unchanged. See [Arenas and activation](Arenas-and-Activation).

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

The boss starts dormant below its saved emergence position, with no boss bar yet. Spawning is silent; the spawn event sound plays when you activate it.

Walk from outside the activation box into it. If you're already inside when the boss spawns, that doesn't count as an entry. You can also test activation directly:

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

Spawn a fresh encounter when you're ready for another full test. [Compatibility and testing](Compatibility-and-Testing) has a practical pre-launch checklist.

## Try the bundled music in 0.2.2

Start the server or single-player world once. Missing `boss1.ogg` and `boss2.ogg` are copied into `config/clockwork-bosses/music/`; existing files with those names are preserved. Nothing selects a song for you.

Open your active template, choose **Sounds → Music → Source: Library**, pick a track and enable music. **Save**, then **Reload saved** if the boss is already spawned. Activate the encounter and enter its configured boss-bar arena. Set that arena first: selecting a song doesn't create one, and an unset box has no listeners.

Use the same 0.2.2 jar on clients that need custom audio. See [Sounds and music](Sounds-and-Music#shared-music-library-022) for the two sources and shared-file backups.

## Upgrading an existing setup

- Back up your templates, media, shared `music/` and `music-backups/` folders, and world before changing installed versions.
- Update the server and clients that install Clockwork Bosses to matching builds, then restart them. Clients using the native fallback do not need the core jar.
- Existing templates and presets are preserved. Missing new settings do not necessarily become enabled.
- Older development folder layouts need to be moved manually into the [template-local layout](Templates-and-Presets). There is no automatic folder migration.
- Use `/boss reload` after configuration or media edits. Code updates still need a restart.

## Merged workshop upgrade

For stable 0.2.0 and later merged builds, stop the server, back up both jars outside mods, remove the old
core and companion, then install one merged core jar with Fabric API. Loader
rejects an old companion left alongside it before either initializes. Restart
yourself; settings migration occurs on a worker. Existing canonical settings win;
legacy settings are copied byte for byte otherwise. Key/drafts/media/backups stay
where they were. A fresh install keeps workshop access disabled. See [Workshop](Workshop).

Clients with the mod use the same jar; players without it retain native gameplay
fallback. Rendered mixed-client behavior still needs a playtest. The website is
separate and no embedded HTTP server or extra inbound port is introduced.

## Trying the beta

The current locally tested candidate is **0.3.0-beta.9**. Keep it in a separate test installation and use matching jars on the server and modded clients. It is not the published stable release. Hosted beta website **0.3.0-rc.7** now declares beta.9 support. Use a fresh login on the deliberately selected beta connection; the website update doesn't install a Minecraft jar or change a pinned production origin. See [Versions and release status](Versions-and-Release-Status) for stable, beta and unfinished work.


## Beta.12 client companion candidate

The development build now produces two installation choices at the same
**0.3.0-beta.12** version:

| Where | Distribution |
| --- | --- |
| Dedicated server or singleplayer/LAN host | `clockwork_bosses-0.3.0-beta.12.jar` |
| Multiplayer player connecting to the paired server | `clockwork_bosses-client-0.3.0-beta.12.jar` |

Install only one of these per client instance. The full mod includes the client
features for hosts. The companion has Fabric ID `clockwork_bosses_client` and
does not run boss encounters in singleplayer. Addons remain on the server;
players using this companion do not need another shared-library jar.

The companion contains skins/glow/face and animation presentation, sound/music/
voice playback, the native editor and selection tools. The server owns the
encounter, configuration, permissions, validation, rewards, addon actions and
Workshop relay. Server preset/music seed files are omitted from the companion;
needed media arrives through the existing bounded transfers.

Use the paired beta.12 artifacts identified in the candidate manifest. The
version label alone does not establish compatibility with every older private
build. Existing 0.2.2 installation instructions above remain for that release.
Compilation and package inspection passed; native client/server/editor/audio
acceptance of this split is pending. See [compatibility and testing](Compatibility-and-Testing#beta12-client-companion-candidate).

</details>

</details>
