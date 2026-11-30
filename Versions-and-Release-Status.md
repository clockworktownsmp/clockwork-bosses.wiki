# Versions and release status

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current development source

The current supplied core is **0.3.1-beta.17+build.5** for Minecraft 26.3/Fabric.
Use that exact full/server build with the matching full or companion client.
It is development work awaiting Modrinth before official beta promotion.
This wiki publication does not publish native JARs or create a download release.

| Surface | Current scope |
| --- | --- |
| Current native development | Supplied beta.17 build.5: creation wizard, revised libraries, animation appearance, particle controls and category-aware audio imports. |
| Development wiki | This documentation follows the current native development source. |
| Hosted development builder | The verified dev capture admits exact 0.3.1-beta.17+build.5. `web_version` is null: development, not a numbered beta release. |
| Published beta builder | Workshop 0.3.1-rc.3 admits beta.13 build.23 and build.24. It does not admit beta.17 build.5. |
| Published beta wiki | [The separate beta wiki](https://beta.clockworkboss.com/wiki/) retains its reviewed beta.13 build.23 snapshot. |
| Stable release | [0.2.2](https://workshop.clockworkboss.com/wiki/) and Workshop 0.2.4 remain separate. Stable Workshop declares 0.2.0/0.2.1/0.2.2 support. |

These hosted declarations were checked for this documentation update. A
website version, native filename and wiki label are different identities.
Read the installed server's status and the selected site's metadata before
connected editing. The current source checkpoint is local development;
this guide does not invent a public source/download link for it.

## Development checkpoints since beta.13 build.23

| Checkpoint | Change |
| --- | --- |
| beta.13 build.24 | Packaged Workshop links default to beta; this routing choice is not permission to edit through an incompatible builder. |
| beta.13 build.25–27 | Optional EMF/ETF coexistence, painted-glow face overlays and fractional animation timing at high world ages. |
| beta.14 build.1–3 | Per-object visibility windows, keyed opacity and EMF body-part opacity. |
| beta.15 build.1 | Particle Ground collision, off by default. |
| beta.16 build.1–2 | Per-property Randomness ranges and effects audit fixes. |
| beta.17 build.1–2 | Guided boss creation, selected default template and vertical library navigation/toolbars. |
| beta.17 build.3–4 | Secondary-shape animation validation, per-page wizard resets, clearer titles and Open template editor after creation. The wizard's attack-animation picker was removed; use the full editor. |
| beta.17 build.5 | Audio review and confirmation both respect Voice/Music category; the audio Browse list shows folders and case-insensitive .ogg files. Existing finite limits and server decoding stay in force. |

Use [Creating a boss](Creating-a-Boss), [animation appearance](Animation-Visibility-and-Opacity)
and [particle controls](Particle-Randomness-and-Ground-Collision) for the steps.
The current release identity and source hashes are retained in this wiki's
[source record](https://dev.clockworkboss.com/wiki/source.json). Older results
below keep their original version scope; they are not current acceptance.

## Matching the development website

The deployed dev website uses the current build.5 schema. Native JARs and
core source are unchanged by that website publication, and official beta
promotion is still pending. The JAR's packaged beta default also remains.
For dev testing use `testing_channel=development`, then
`/boss workshop reload` and a fresh `/boss workshop open`.
[Workshop](Workshop#connect-build5-to-development) gives the full steps.

Browser default-template use and creation are detached-draft operations.
Default setting/clearing and native placement/guided validation remain in-game.
The website's automated and isolated software-browser results are recorded in
[Testing](Compatibility-and-Testing#verified-dev-website-evidence); they do
not establish authenticated owner, native gameplay or hardware GPU acceptance.

<details>
<summary>Published beta.13 build.23 reference and earlier history</summary>

## Current official beta

The official native beta is **0.3.1-beta.13+build.23**, still on the 0.3.1 line.
Use matching server and client builds for these tests. The full server JAR
hosts the shared-library HTTP contract; the client companion is an alternative
client distribution and does not host that API.

| Surface | Current scope |
| --- | --- |
| Native build.23 | Frozen test JARs with the named skin-library picker, safe skin references and refreshed library catalogs on resumed drafts. |
| Published beta website | [Workshop 0.3.1-rc.2](https://beta.clockworkboss.com/) admits exact native 0.3.1-beta.13+build.23. Its immutable builder capture contains 223 assets and the reviewed 12-row library Browse/drop matrix. |
| Public 0.2.2 | Published separately on [the stable Workshop wiki](https://workshop.clockworkboss.com/wiki/) and [GitHub](https://github.com/clockworktownsmp/clockwork-bosses/wiki). Both remain separate from this beta. |

Build.23 keeps build.22's parsed schema definitions and server API. The raw
generated schema bytes differ because object ordering changed; that is not
a new settings contract. The GLB import cap remains **8 MiB**, and newly
created bosses still start with a **32-block Radius arena**.

## What's ready to test

The native skin page can open the named Skins library beside its filename
dropdown. It selects compatible independent Warden skins while keeping the
boss's saved value as a PNG reference. See [the skin walkthrough](Skins-and-Face-Controls#choose-a-library-skin-in-native-build23).

The published beta builder puts the selected Warden setup or GLB and its
equipment into the Boss Sheet, setup/skin and library previews. Its shared
scene combines body, equipment, authored clips and cosmetic effects.
[Previewing models and effects](Previewing-Models-and-Effects) explains the
preview controls and what still needs Minecraft.

Linked sequences keep private per-boss patches separate from a separately
confirmed shared-library Save. Model/prop metadata uses nested Apply into a
private asset draft before that shared Save. These authoring workflows are available
on the beta website; server-backed operations require the matching owner session.

## Test evidence and release gate

The build.23 receipt records focused native/headless, exact-JAR, recovery,
skin-document and HTTP checks. The local web review records source, CPU,
simulated-DOM, actual Three objects/native fixtures and renderer-spy checks.
None establishes current browser Canvas2D/WebGL, authenticated owner, GPU,
gameplay, multiplayer or performance acceptance.

The final local editor run records 1,155 passes with 18 historical optional
skips; the relay records 114 passes with one optional skip, both with zero
failures. A separate bounded browser smoke covers the default Warden,
emergence/portal timeline, camera and Cancel. It does not accept authenticated
library/GLB/owner workflows or game, shader, context-loss and performance paths.

Tyson has designated this the official beta and authorized its wiki publication.
The builder and documentation have separate immutable captures. Stable 0.2.2
remains separate. See [Compatibility and testing](Compatibility-and-Testing)
for the publication evidence, bounded browser observation and unrun checks.

<details>
<summary>Earlier version reference and checkpoint notes</summary>

This update is on the wiki's **dev branch**. [Public release 0.2.2](Public-Release-0.2.2)
has a separate page; the public wiki's `master` branch is unchanged by this
development documentation update. Read each historical checkpoint in its own scope.

## Current version selection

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

Not sure which instructions apply to your build? Start here. The mod, Workshop website, and testing tools have their own releases. Their version numbers don't have to match, but the website does need to explicitly support the mod you're running.

## Historical status: beta.9 checkpoint

The current stable core is **0.2.2**, published from release commit `6dda8fb2b353ed17d77f3396cd48a7ac8641280c`. Production Workshop **0.2.4** supports core 0.2.0, 0.2.1 and 0.2.2.

The October 16 core candidate is **0.3.0-beta.9**, at local `dev` commit `cdba80576826ab63331e6b90719f0508c3e3cd04`. Its fresh rebuild matches the accepted candidate byte for byte. Beta website **0.3.0-rc.7** is deployed and explicitly supports beta.9; its public root metadata was independently read for this wiki update.

The beta.9 and unrelated development records below keep their own checkpoints. The older rc.4/rc.5 records are history. Updating the website and installing a Minecraft jar are still separate steps.

| Component | Recorded version | What that means |
| --- | --- | --- |
| Stable Clockwork Bosses | **0.2.2** | Music-only backport onto 0.2.1: shared library, bundled tracks and native/Workshop music controls. Retains the existing gameplay, optional-client fallback and experimental addon API revision 1. |
| Current local core candidate | **0.3.0-beta.9** | Built and isolated core/native/editor checks passed. Adds maximum target time, edited-event previews and template-update commands. Committed locally and rebuilt with jar/sources/schema byte-identical to the accepted candidate; no core push, live installation or stable-release claim. |
| Production Workshop website | **0.2.4** | Publication receipt records deployed production support for core 0.2.0, 0.2.1 and 0.2.2. Shared music management requires a connected 0.2.2 server advertising that capability. |
| Beta Workshop website | **0.3.0-rc.7** | Deployed beta; exact support is beta.9, beta.6, beta.5, beta.4, beta.3 and 0.2.0; required capabilities are empty. Deployment does not install the core jar. |
| Workshop beta source | Beta.9 schema/controls | Local commit `b46a128e824c8539dc26279f82b19519810e6245`; deployed rc.7 capture and public browser preview verified by the publisher. Real-owner authenticated Save/Publish and gameplay acceptance remain separate. |
| Test Mod / Boss Observatory | **0.4.1-dev** | Basic selected-template browser combat workflow verified in a local disposable profile, with exact beta.5 core dependency. Native F8 GUI/runtime and broader acceptance remain unverified; no live install or publication. |

A website that supports beta.4 doesn't automatically support beta.6. The mod checks for its exact version and the capabilities it needs before allowing changes. See [Workshop](Workshop#website-compatibility) for how that check works.

## Stable 0.2.2: shared encounter music

The [0.2.2 release commit](https://github.com/clockworktownsmp/clockwork-bosses/commit/6dda8fb2b353ed17d77f3396cd48a7ac8641280c) adds a shared library, two supplied OGG tracks and source/file controls. The verified universal jar is `clockwork_bosses-0.2.2.jar`; its exact artifact identity is recorded locally. Install matching client/server copies and restart after replacing them.

This backport preserves 0.2.1 gameplay: pupils, its burrow visibility cleanup and full native emergence sequence, and the existing saved arena bounds. It does not add later shortened emergence/impact damage, targeting deadlines, eyebrow event rules, PvP protection, Better Combat potion placement, template-update commands or beta channel routing. The addon API remains experimental revision 1.

Existing templates keep using their own music folder when `music.source` is absent or null. Choosing a library song saves a reference to that file without copying it into the template. Neither bundled song is selected automatically. [The music guide](Sounds-and-Music#shared-music-library-022) explains how to select one and manage shared files.

The core source push and Workshop publication are separately recorded. Workshop 0.2.4's publication record binds its captured build and source commit `fb567bc86b97b0daea3592cc1d570a0d81740f30`. Neither action installs a Minecraft jar. Recorded automated checks and remaining listening, Windows and multiplayer limits are on [Compatibility and testing](Compatibility-and-Testing#stable-022-music-backport).

## Beta texture restoration: 0.3.0-rc.5

This beta-only release has its exact artifact identity retained locally. The publisher reports all 29 hosted asset hashes verified, all four Warden PNGs returning HTTP 200 with CRC/decompression checks passed, and a fresh browser showing the textured vanilla preview.

Public rc.4 code/assets are unchanged; the release adds the four original PNGs through private inputs and an ignored capture. They were not tracked or pushed to GitHub. Future beta uploads need that private texture overlay after public-source preparation; keep the images and texture-containing capture out of wiki/GitHub.

Declared mod support and required capabilities are unchanged. The publisher reports exact-jar HTTP and SDK/Java/workerd checks with 0.2.0 and beta.6, including the actual beta.6 Java HTTPS reader returning `writable=true`. These are website/API checks, not new gameplay compatibility or player-login evidence. Production remains reported at 0.2.2 with all 27 asset hashes unchanged; no Minecraft jar was installed or server restarted.

## Beta website update: 0.3.0-rc.4

The historical rc.4 beta build is recorded separately, with no required capabilities in its public declaration. The release receipt reports all 25 hosted asset hashes matching the capture, a schema matching the exact beta.6 jar export, and that jar's Java HTTPS client returning `writable=true`.

The receipt also records 41 editor and 40 relay checks, plus disposable real-HTTPS login-link exchange, save/upload/publish, permissions, isolation and recovery checks. These are API/relay/SDK results, not a new authenticated Minecraft login, combat playtest or real speaker-output test. No Minecraft jar was installed or server restarted.

The October 13 **rc.3** checkpoint remains historical: it excluded beta.6 and lacked those face controls. The website update resolves that declared support gap; it does not deploy the beta.6 mod or finish Observatory.

## Beta.9 candidate behavior

Maximum target time defaults to 100 ticks (five seconds), with 0 disabling it. An eligible alternative can interrupt pending combat at expiry; no alternative means the current attack continues. Both editors preview the event expression and angles being edited, with skin controls below the model. `/boss template update` handles named/bulk active templates with version-labelled exact backups and preserved legacy data, without reloading fights.

The preserved 0.3.0 jar was a metadata-only promotion from rc.3. The beta.9 candidate includes newer gameplay/editor changes and has its own checks. Earlier Observatory runs against frozen 0.3.0 do not validate these changes. See [the beta.9 checkpoint](Compatibility-and-Testing#local-tested-candidate-030-beta9) and the feature guides.

## What stable 0.2.0 includes

These are the inherited features of 0.2.2 as well; the music additions are described above.

Install one universal core jar with Fabric API. No separate web companion is needed. Optional Workshop access uses an outbound TLS WebSocket to a separate Cloudflare relay; no website or inbound web listener is bundled.

Players without the core use native presentation/gameplay fallback. Modded clients need the matching core for the native editor, custom appearance/audio and enhanced presentation. Other installed mods/addons can still require client copies.

The addon API is **experimental revision 1 even in a stable core release**. Exact core pins and addon-specific testing still apply; there is no arbitrary-mob or cross-version binary compatibility promise.

## What beta.6 adds

- Encounter PvP protection with fresh arena checks; attributed player harm is blocked while boss/environmental harm remains separate.
- Potion placement that reads actual inventory and leaves personal equipment in place, including Better Combat two-handed cases. Full inventories fail safely.
- Angry, Neutral, Curious and Sad eyebrow shapes, independent rotation and optional cosmetic rules for attacks, hits and target changes.
- Automatic template-list/autocomplete refresh after successful publication. Running encounters still require `/boss reload` to apply changed settings.

The checkpoint passed 56 native server tests without Better Combat and 63 with it, including a separate 63-test Better Combat/Lithium run, native face/editor checks and 68 local website checks. [Compatibility and testing](Compatibility-and-Testing#local-tested-checkpoint-030-beta6) records exact versions, additional results and limits. These are not real networked multiplayer tests.

## Unfinished work

Observatory **0.4.1-dev** now has a verified local profile/browser workflow: choose a real template and sword/axe test preset, Save, Start and read saved results. Restart recovery and cancellation cleanup are covered. This doesn't validate the native F8 GUI's runtime/login/rendering, Better Combat combos or a live deployment. Its exact core dependency remains beta.5, not beta.6 or stable. See [the Observatory checkpoint](Boss-Observatory-and-Test-Mod#verified-local-checkpoint-041-dev) for artifact identifiers, measured runs and limits.

Combat reactions, stagger/vulnerability, expanded combat APIs, and support for arbitrary mobs are still planned. A boss changing its expression when you hit it is just a visual effect for now.

## Coordinated validation source work

The agreed changes preserve opaque unknown-number tokens across browser editing and core-web draft Save/Publish, while retaining checks for declared numeric fields. Phase authoring checks use effective native fallback cutoffs, allow equality and preserve raw omission/null values.

The earlier implementation-only/UNRUN note is superseded by the beta.9 candidate build and isolated core/local Workshop validation. The committed core rebuild is verified byte-identical to the accepted jar, sources and schema. Hosted beta rc.7 deployment is verified within its asset/metadata/API scope, not real-owner live browser or gameplay acceptance. Older stable/beta artifacts and immutable website checkpoints are not retroactively fixed; use their exact compatibility declarations.

See [unknown number handling](Configuration-Reference#local-source-work-preserve-unknown-number-tokens) and [phase authoring rules](Phases-and-Subphases#local-source-work-phase-authoring-rules) for concrete examples. The beta.9 checks have the limited scope recorded in [Compatibility and testing](Compatibility-and-Testing#local-tested-candidate-030-beta9); they are not Windows, real multiplayer or full-modpack acceptance.

## Reading old evidence

Earlier release and preview sections keep their original counts and results. If one says “source only” or “current,” read it as a description of that checkpoint. Use this summary and the later results for the exact artifact you're running when following current instructions.

The migration preserved artifacts/history and passed compilation/UI checks without a fresh runtime playtest. It did not commit, push, install or deploy the projects. [The playtest checklist](Playtest-Checklist) records the human checks still required.


## Private 0.3.0-beta.11 candidate

The development candidate now uses `0.3.0-beta.11` to distinguish the incoming
player-damage fix, existing audit fixes and addon example work from older
beta.10 jars. This version bump does not change gameplay logic. The test pack
records the exact commit, jar hashes and applicable checks; it is not a public
release or live deployment. Addon jars have exact core-version requirements, so
the 0.2.2 upload set and beta.11 playtest set are separate. Published 0.2.2 core
artifacts are unchanged.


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

This section describes an uncommitted beta.12 candidate. Earlier published-version behavior and historical checks elsewhere on this page apply to their original versions. Current compilation/package evidence and unrun native acceptance are recorded with the candidate.


## Beta.12 client distribution split

The client-companion candidate retains **0.3.0-beta.12**. No Git release tag was
created or moved. It produces a full server/singleplayer jar and an alternative
optional multiplayer client jar. Earlier beta.12 jars and released 0.2.2 remain
separately preserved. This source is uncommitted and is not a public release.

The shared visual-data layout and packet definitions are compiled into both
distributions. Client code compiles independently of server implementation
classes. This candidate also fixes the common `voice_line` visibility rule so
voice fields are exposed for all actions, including registered addons, Recovery,
Burrow and explicit Roar. The schema difference from the previous beta.12 export
is limited to removing those five presentation restrictions.

Both distributions and their sources/schema compiled under the guarded build.
The companion omits server commands, encounter workers, relay code, factories,
presets and music seeds. No new regression suite or native/audio acceptance was
run. [The candidate check scope](Compatibility-and-Testing#beta12-client-companion-candidate)
separates artifact inspection from remaining gameplay checks.


## Beta.12 shared short-sound candidate

The current development candidate retains **0.3.0-beta.12** and adds explicit
template/shared sources for short event/voice/Roar audio and per-boss voice pools.
The exact paired full/client artifacts are required; the version label alone
does not identify these new protocol capabilities. Compilation/package review
passed; new native/audio acceptance and matching Workshop work are separately
tracked. Released 0.2.2 and frozen earlier beta.12 artifacts are preserved.


### Matching shared-sound beta website deployed

Website **0.3.0-rc.10** now serves the paired beta.12 shared-sound candidate.
The captured schema matches full jar `012137584718...` and companion
`8024eb53a1f1...`. Beta deployment/served-asset checks and isolated authoring
fixtures passed. The subsequent rendered file-picker/upload checks also passed.
A genuine hosted owner session and native Minecraft/audio acceptance remain pending. This is a beta playtest
handoff, with no new core release or installed-server update. See
[the qualification scope](Compatibility-and-Testing#subsequent-shared-sound-workshop-qualification).

</details>

</details>
