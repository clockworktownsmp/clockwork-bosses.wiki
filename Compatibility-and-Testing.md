# Compatibility and testing

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current development evidence

This wiki follows the supplied **0.3.1-beta.17+build.5** source. It is local
development awaiting official beta promotion, not a newly published Modrinth
artifact. The current documentation pass reads source, artifacts and receipts;
it does not run a new native regression or publish JARs.

| Recorded build.5 check | Result and boundary |
| --- | --- |
| Library adapter checks | 58 assertions covering category/size/corruption/cancellation and existing adapter contracts. |
| Native import flow | The OGG-only picker, uppercase .OGG and folder navigation; review without publication before Confirm; Music Confirm publication and byte-identical reopen on an isolated integrated server. |
| Existing wizard smoke | Page resets, wizard/editor distinction, default selection, preview, audio audition and saved values; library layout/search/drafts/preview checked. |
| Full/companion parity | 693 matching common classes, all 20 shared client mixins registered and four matching shader resources. |

The reported long-track case was about 7 MiB and 6:08. It passed the full
decoder, then the actual native Browse/review/Confirm flow with exact-byte
reopen. No private filename is needed to describe that result. The limits
remain finite: music 8 MiB minus 1 KiB / 600 seconds; voice/effects 1 MiB
minus 1 KiB / 30 seconds. The full server still owns final validation.

## Earlier development changes

Source inspection confirms the EMF API 11 coexistence adapter, painted-glow
face-overlay fix, high-world-age fractional animation clock, object visibility/
opacity, particle ground stopping/ranges, effects fixes and creation/library
workflows. Source confirmation is not a fresh runtime pass for every feature.
Earlier focused/native fixtures retain their original checkpoint identities.
The animation/ground-collision source docs describe their separate bounded
tests; they do not establish current shader-pack or multiplayer acceptance.

## Hosted compatibility remains separate

The verified dev builder admits exact **0.3.1-beta.17+build.5**. Its
`web_version` remains null: unnumbered development, not official beta promotion.
Beta Workshop rc.3 still admits beta.13 builds 23/24, and stable is unchanged.
The wiki is independently captured under `/wiki`; this status update does
not replace builder bytes, APIs/relay or stable/beta services.

## Still needed

A fresh broad regression, intended multiplayer sessions, GPU/shader/context-
loss coverage and measured performance remain separate. Some multiplayer
checks are deferred until players are available. Native focused checks and
distribution parity do not certify those paths. Photon remains outside the
accepted setup; earlier Wardigo/Complementary results do not certify every
new mesh, opacity combination or driver.

Use [the current checklist](Playtest-Checklist). The previous beta/web evidence
below is retained with its exact older version rather than promoted to current
native or authenticated-owner acceptance.

## Verified dev website evidence

The separately frozen dev site uses the current build.5 schema and retains
native/core/JAR identity. Its recorded runs report:

| Recorded website check | Result and boundary |
| --- | --- |
| Editor | 1,192 total: 1,138 passed, zero failed, 54 individually listed optional historical/native-fixture skips. |
| Relay | 121 total: 120 passed, zero failed, one optional skip. |
| Exact local Worker | 456 root/scoped asset responses checked against the frozen capture. |
| Isolated software browser | Default Warden rendering, all eight creation pages, byte-preserving Cancel, page Reset, explicit finish into a named local draft and narrow-dialog layout. |
| Synthetic GLB shader probe | Alpha 255 → 128 → 0 → 255 with no WebGL errors in isolated software Chromium. |

Those checks do not establish authenticated real-owner editing, native
gameplay, hardware GPU/shader packs, context loss, multiplayer or performance.
The skipped exact-JAR/GLB/native/schema fixtures were not silently promoted
to passes. The complete lists and retained setup failures stay with the release
evidence; older results retain their tested versions.

The browser can read/use the server default for a detached creation draft.
Setting/clearing it, native placement and guided validation remain in-game.
Use the full template editor for phase/sequence structure. Ground preview uses
a flat floor; native destination-particle paths are approximate and JSON props
still require Minecraft rendering. Software previews do not erase those limits.

<details>
<summary>Published beta.13 build.23 reference and earlier history</summary>

## Current beta evidence

The current native test packet is **0.3.1-beta.13+build.23**. The documentation review
verified its source archive, all **832 source files**, both individual JARs
and the schema embedded in the full JAR. It did not build or launch Minecraft.

| Recorded check | Result and boundary |
| --- | --- |
| Native skin selection and parked-draft restoration | 42 headless assertions; the same work checked from the exact full and companion JARs with 45 assertions each. |
| Other focused native contracts | 25 sound-picker, 160 recovery/transport and 41 skin-document assertions. These are not rendered gameplay results. |
| Shared-library HTTP | 904 source and 907 exact-JAR assertions. The full server hosts the API; the companion does not. |
| Distribution and definitions | 646 matching full/companion shared classes; 799 server classes equal to build.22; parsed schema definitions equal to build.22 despite different raw JSON ordering. |
| Combined local website source review | 273 tests: 272 passed, zero failed and one historical optional case skipped. The separate appearance helper review passed 38 checks. |
| Web review inputs | The exact 57-path payload and 194 sealed inputs were verified. The checks used CPU, simulated DOM, actual Three objects, native build.21 fixtures and renderer spies. |

Those are recorded receipts, not tests rerun by this wiki pass. They are not
an actual browser Canvas2D/WebGL session, authenticated owner round trip, GPU
check or current Minecraft fight. Native build.21 fixture comparisons retain
their fixture version; running them in a newer web candidate doesn't turn
them into native build.23 gameplay acceptance.

## Verified final local site capture

Sam independently verified the frozen final editor/assets/relay/staging
capture. It contains **223 assets**, including **64 private inputs**. The
integrated source covers **58 unique reviewed paths**: the original 57 plus
two bounded test-harness fixes, one overlapping an existing path. Its **29
runtime files** remain byte-identical to the approved R3 source.

| Final recorded check | Result and boundary |
| --- | --- |
| Editor | 1,173 tests: 1,155 passed, zero failed and 18 historical optional native/probe cases skipped. |
| Exact-asset relay | 115 tests: 114 passed, zero failed and one optional case skipped. |
| Input stability | 403 source and 61 external inputs unchanged through editor/parser/preparation; the relay run records 285 external inputs unchanged. |
| Loopback asset serving | All 223 asset hashes served with HTTP 200; disabled API status, method refusal, traversal rejection and owned-child cleanup checked. |
| Native binding | Exact build.23 JARs, source archive, raw schema and authoring contract match the frozen packet. Parsed definitions remain equal to build.22. |

Initial setup failures and the bounded harness corrections are retained with
their records. No current feature case was silently skipped. These test and
loopback results are not authenticated editing, server-backed GLB access,
gameplay or GPU/performance acceptance. The subsequent hosted publication
is recorded separately below.

## Bounded local browser observation

Sam separately ran a hidden local-browser visual smoke on the standalone kit.
It showed the default Warden and shared emergence canvas, with the portal
transition sampled at **0, 30, 36 and 60 ticks**. Camera zoom/front-view
controls retained the current tick; Cancel left the parent JSON byte-for-byte
equal. The recorded console had zero warnings/errors.

That is one bounded local visual path. It did not test authenticated library,
GLB or owner workflows, Minecraft gameplay, shader packs, context loss,
multiplayer or performance. Keep broader browser Canvas2D/WebGL pixel and
context-recovery checks separate from that observed result.

An earlier review setup used the wrong project root; its preserved failure
was classified as test setup, followed by the corrected run above. Keep that
history with the evidence. A source-only observation that a connected parent
preview may continue behind a nested modal still needs runtime measurement;
it is not a measured GPU or performance result.

## Graphics and client choices

Photon remains **unsupported for this beta**. Earlier focused Wardigo checks
with shader mods absent, shaders off and Complementary retain their tested
build/model scope. They don't certify current build.23, every GLB material,
all shader packs or every driver.

Use matching full or companion clients for current tests. Controlled damaging
prop moves retain their presentation-readiness requirements. Imported GLBs
keep their own materials. Built-in Warden animation cues and imported rigs
are distinct; no automatic Warden-to-GLB retargeting is promised.

## Preview and gameplay

The published beta web scene combines the selected body, equipment, authored
attachments, detached throws and cosmetic effects. Camera changes and preview
controls remain private state. A preview doesn't run native AI, accepted
collision/damage, world lighting or Minecraft sound events.

Textured Minecraft JSON prop rendering is **in-game-required for this beta**.
Its metadata remains editable; a notice in the web preview is not a rendered
resource-pack result. Browser context loss/recovery, real media, owner-session
save/reopen and performance need their own results.

Earlier broad regression and native-batch records below keep their original
build scope, including combined-run failures and later isolated fixture
repairs. No new full build.23 regression is supplied by this handoff. Real
two-player multiplayer remains deferred by Tyson. Use
[the checklist](Playtest-Checklist), and record unrun checks as unrun.

## Published beta website

Workshop **0.3.1-rc.2** is deployed at [the beta host](https://beta.clockworkboss.com/)
and admits exact native **0.3.1-beta.13+build.23**. The release records all
**223 assets**, five Worker sources, 64 private preview inputs and zero wiki
assets in its builder capture. All 222 non-metadata assets equal the reviewed
local kit; all 163 public captured inputs match committed source.

The final release checks recorded **1,155 editor passes / 18 known skips**,
**117 relay passes / one optional skip**, and **14 focused release/wiki passes**,
with zero failures. Hosted anonymous checks covered 446 root/scoped asset
responses, metadata, server entry, disconnected errors, cross-origin login
rejection and unauthorized WebSocket proof rejection. Negotiated HTML adds a
known Cloudflare Insights module; raw asset hashes are checked separately.

Website source is committed in [clockwork-workshop](https://github.com/clockworktownsmp/clockwork-workshop/commit/bb83c2b4db7a93a1a27738c198c11f23192b4f6e).
The beta documentation has its own committed snapshot and static `/wiki`
capture; its [source record](https://beta.clockworkboss.com/wiki/source.json)
identifies those inputs. Stable wiki and builder remain separate.

Publication is authorized, but authenticated owner library/GLB/media,
Save/reopen/Publish, native gameplay, GPU/shaders, context loss, multiplayer
and measured performance still need their own acceptance results. No native
JAR install, server config or relay identity change follows from publishing
the website or wiki.

<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Current build.14 evidence and practical limits

The current test delivery is **0.3.1-beta.2+build.14**. Its full core, companion,
schemas and four optional addons were checked against the delivered source and
artifact records for this documentation update. No builds or gameplay tests were
rerun to write the wiki.

Recorded build/basic checks include mouth geometry/contact at scales **0.25×–4×**,
aim/tracking and wizard/preview contracts, full/companion distribution parity and
catalog startup. Exact-jar results include **271 scaled-mouth assertions**,
**12 headless client/preview assertions**, **35 four-addon startup/catalog
assertions** and **122 actual addon registration/settings/move
save/reopen/export/import assertions**. The four addons expose **54 current
scalar settings**. These are assertions and authoring checks, not 54 new actions.

The matching dev Workshop publisher records source/capture checks and
browser/native mouth-position parity, with exact builds 12/13/14 admitted.
That isn't a genuine hosted-owner login/Save session. Build.14's focused checks
are not fresh rendered gameplay, multiplayer or performance acceptance.
Successful hands-on development playtests do not certify every platform/pack.

Keep Windows/NVIDIA/Iris/shader rendering, audio listening, real-owner editing,
human combat/latency and performance results separate. The normal-size preview
actor cannot validate a scaled encounter's mouth placement. Do not transfer an
older checkpoint's complete suite to newer bytes without the corresponding
artifact evidence. Stable 0.2.2 and beta 0.3.0 retain separate evidence.

If you're testing in game, use [the playtest checklist](Playtest-Checklist). It has commands, steps you can repeat, and what should happen for core features, multiplayer, permissions, optional clients, the example addon, and cleanup. Mark each test Pass, Fail, or Not run. This page records tests that have already been done; the checklist tells you what to test.

## Read the evidence by version

Check which build a result belongs to. **Stable 0.2.2**, the earlier stable releases and **local beta.6/beta.9** each have their own artifacts. The beta.6 checkpoint below was packaged and automatically tested, but wasn't deployed or manually checked in real multiplayer. [Versions and release status](Versions-and-Release-Status) brings together the mod, Workshop and unfinished Observatory records.

The older development sections keep their original results and limits. When a dated record says “current beta,” it means the host at the time of that check. Use the current compatibility declaration for your setup. The old 0.1 release needed matching clients; stable 0.2.0 includes the optional-client fallback.

The migration preserved source and artifacts and passed compilation/UI checks; it did not repeat runtime tests. Do not count those checks as a new server, client or multiplayer playtest.

## Stable 0.2.2 music backport

The verified release is [commit `6dda8fb`](https://github.com/clockworktownsmp/clockwork-bosses/commit/6dda8fb2b353ed17d77f3396cd48a7ac8641280c) on `release/0.2.2`, based on 0.2.1. The 8,079,851-byte universal jar has its exact identity recorded in local release evidence. Its metadata is 0.2.2 and both bundled song hashes match the release implementation.

The saved backport test report records these results. They weren't rerun for this documentation update:

- Full build/regressions, **5,253 baseline audit assertions**, **35 common music assertions**, **70 Windows library assertions** and **71 Linux library checks** passed. One Windows symlink case remained explicitly not tested.
- **77 integrated native client assertions** and **2 server GameTests** passed, covering actual editor Save/selection, source identity, missing-file refusal, unknown values, negotiation, transfer/cancellation and native JOrbis/OpenAL streaming. Runtime classes/resources were bound to the exact jar.
- The packaged jar booted on dedicated servers with Minecraft **26.3**, Java **25**, Loader **0.19.5**, and Fabric API **0.161.0+26.3** and **0.163.0+26.3**. Bundled decoder loading, song seeding, commands and clean stop passed; these boots did not include a remote player login.
- Baseline comparison found **238 existing production classes byte-identical**, with all changed/new classes in music scope, unchanged non-music values in all eight defaults/presets, and four music-only schema differences.
- Matching local Workshop checks covered **18 exact-jar API cases**, owner revocation, DOM/resource/schema/audio lifecycle checks and a rendered **synthetic-owner** upload/import/Save/Publish/Download flow. That local flow is separate from hosted real-owner acceptance.

The source push is recorded independently from the candidate-era test report. Workshop 0.2.4's later publication receipt records production rendering and exact support for core 0.2.0/0.2.1/0.2.2; older “public Workshop unchanged” statements in candidate evidence describe that earlier test stage.

Native audio testing used software graphics and a null audio device. **Physical listening, full-song looping, Windows GPU presentation, real remote multiplayer, full-modpack behavior and a hosted real-owner Workshop flow remain unverified.** These results don't validate later development fixes.

Gameplay remains the 0.2.1 baseline, including pupils, burrow visibility cleanup/full native timing and saved-box arena behavior. Later beta target deadlines, expressions, PvP, potion placement and template-update commands are not imported. See [Sounds and music](Sounds-and-Music#shared-music-library-022) and [Versions and release status](Versions-and-Release-Status).

## Release 0.2.0 — 2026-10-12

- Full Java 25 offline build, 5,216 core audit assertions, file-worker checks and
  all thirteen workshop suites pass. Both JSON Schema exports validate, with
  14 accepted / 11 rejected fixtures and 642 portable-contract assertions.
- All 40 native Minecraft 26.3 GameTests pass without and with Lithium 0.26.2.
  New cases preserve melee wind-up during movement, hit once at its original
  deadline, reject escaped/obstructed impacts and cancel lost targets.
- The exact packaged jar passes disabled-workshop and unreachable-relay boots,
  native commands/fight lifecycle, byte-preserving migration and clean shutdown.
  Loader rejects an old companion before initialization.
- Native client checks pass 2,700 model comparisons and 65,536 emissive pixels
  with Sodium/Lithium, EMF 3.3.8 / ETF 7.2.4 and EMF 3.3.11 / ETF 7.2.5.
  Before correction, the tint-mask regression failed on an opaque body pixel;
  the tendril mask now covers only its native UV regions.

These are scripted native positions and loaded model/mask checks, not a rendered
multiplayer chase or screenshot. Confirm the reported whole-skin flash in the
actual encounter. Mixed-client latency, full live-pack fights, TPS and long-term
heap checks remain manual. Earlier beta relay/frontend tests remain separate.
No live server or installed client was modified or restarted for these checks.

## Development source: potion death and grave recovery

Recorded on 2026-10-11: the prior source reproduced the reported problem with
Universal Graves **3.13.0+26.3**, which captured a marked fight bottle before
Fabric's `AFTER_DEATH` callback. The new cleanup runs before native death loot.

Common/client compilation and **5,013 offline assertions** passed. All **33
native Minecraft GameTests** passed both without third-party mods and with the
isolated supplied server pack, followed by normal shutdown. A narrower run with
the exact supplied Graves, Lithium and Polymer jars also passed and shut down.
The grave contained the personal offhand and ordinary potion, and no fight
bottle. Native respawn and grave recovery restored those items exactly once
after `/boss remove`. Additional cases cover keepInventory, a Fabric death
veto, totem survival and an older saved copy being removed on attempted use.

Early runs stalled at shutdown after passing assertions because the test used
an occupied grave position as its respawn checkpoint and fell back to world
spawn. A separate, asserted checkpoint in the loaded test area fixed the fixture;
the gameplay cleanup code did not need a chunk-ticket workaround.
The test's embedded players acknowledge 26.3 world loading before fatal damage;
without that, the server rejects damage and would not verify death handling.

Existing service/Discord exclusions from the supplied-pack tests still apply.
This does not test every grave mod or real client latency/packet decoding.
No jar was packaged/deployed and no installed files or live worlds were edited.

## Development source: removal and schema review

Recorded on 2026-10-11 after the review fixes: common/client compilation,
**5,013 offline assertions** including **628 template-contract checks**, and
independent schema validation passed. Both schemas were valid; **14 valid**
fixtures were accepted and **11 invalid** fixtures rejected, including the
reported null/omission/roar filename cases. All **29 native Minecraft GameTests**
passed in an isolated development server. Potion tests cover the actual remove
command, offhand restoration, inventory/cursor copies, orphan cleanup, overlap,
and authoritative full inventory packet delivery.

Two older Sonic Boom tests were updated to check the API's already implemented
interruption contract: phase changes/reloads cancel pending action damage, and a
replacement charge gets its complete wind-up. No combat implementation changed
in this test correction. The ordinary offhand removal test passed before the
cleanup change; the reported real client's exact cause remains unconfirmed.
Retest that display after packaging. No jar was packaged/deployed, no live world
was edited, and these checks do not verify a real client, high-latency network,
the server modpack, browser forms or the live schema-export command.

## Development source: template schema foundation

Recorded on 2026-10-11: common/client compilation and **4,947 offline assertions**
passed, including **562 template-contract checks**. Tests exercise every bundled
preset, both production writers, version/duplicate rejection, UTF-8/nesting limits,
unknown addon data, large numeric tokens, explicit nulls, nested metadata-like keys
and encounter order. An isolated loader proved the portable codec runs with only
the JDK, Gson and its decimal helper, with Minecraft/Fabric absent.

An independent Draft 2020-12 validator accepted both exported schemas, all seven
presets, the default document and a sample addon; six invalid fixtures were rejected.
The standalone export launches no Minecraft process. These results do not verify
browser behavior, the live `/boss template schema` command or new GUI interactions.
No jar was packaged/deployed for this work; `0.1-client-optional.1` predates it.
The website was still future work during those checks; they are not browser test
evidence. A later first web editor is described in
[Templates and presets](Templates-and-Presets#experimental-browser-editor).

## Development source: optional client support

The latest server source adapts native Warden tracking for players without Clockwork Bosses. Install a newly built server jar to use it; previously released or installed 0.1 jars do not contain this change. Players who install the core client must still match the server build. The presence check reads Fabric's negotiated core editor channel; it grants no permissions and does not verify the jar version.

| Feature | Matching client mod | Without the client mod |
| --- | --- | --- |
| Server attacks, targeting, phases and subphases | Full behavior | Same server behavior |
| Native boss bar, particles, scale, rewards and player support | Available | Available |
| Player/custom skin, glow, eyes and phase flash | Available | Vanilla Warden appearance |
| Custom OGG events, voice lines and music | Available | No custom file audio |
| Editor and enhanced selector feedback | Available to operators | No editor; use commands/files |
| Custom melee/Sonic animation timing | Synchronized visuals | Native timing may differ from damage |

Server-played vanilla sounds keep their configured volume. Client-local heartbeat volume requires the mod. An unmodded client retains its native max-health limits for local entity display; server health and boss-bar percentage remain authoritative.

**How it works:** the first tracking snapshot and later dirty updates remove only Clockwork Bosses' twelve visual metadata fields for clients without it. Later Warden fields from other mods keep their serializers and values, with IDs adjusted for the removed slots. Matching modded clients receive the original data. Ordinary Wardens use the same adapter because other-mod field IDs can be shifted there too; unrelated entities and attribute/movement packets keep their native path. Other required mods must still have compatible client/server layouts. Custom skin/sound/music channels already check whether each recipient supports them.

There is no additional watcher, presence map or handshake timer. The adapter uses Minecraft 26.3's existing pairing and filtered tracking broadcasts. It covers this core's Warden fields, not an addon's custom registries or direct packet formats. Native-only addons such as the lightning example can operate without a client addon or core; addons with new entities, items, renderers or networking may need installation on clients.

**Status:** common/client compilation passed on 2026-10-11. The development test jar `clockwork_bosses-0.1-client-optional.1.jar` is now packaged, including experimental API revision 1 and its safety updates. No tests, game launch or deployment were performed for this change. The previous release artifact remains separate; the new test jar is not a published release. Before production use, check one matching client and one without Clockwork Bosses tracking the same ordinary Warden and boss; every phase; late join/tracking; reconnect/dimension changes; high boss HP; support/rewards; full media on the modded client; and other-mod Warden fields with the intended pack. The earlier release checks below do not verify this source change.

## What the release checked

The 0.1 release recorded:

- **4,384** config/media assertions
- **1,038** native GUI assertions
- **28/28** native server tests, both with and without the supplied server pack
- A production-jar startup and spawn/activate/save/remove check in a disposable local pack server, followed by normal shutdown

Native GUI assertions don't replace hands-on checks of every GUI scale and preview control. These results do not establish real multiplayer latency behavior, full-pack client play, or compatibility with every mod combination.

## Experimental API checks still pending

The later [API source](Addon-API) and lightning example have compiled, including core common/client code. Those checks do not establish in-game behavior or update the recorded 0.1 results above. The latest source must be packaged before installation; an older packaged development jar may lack subsequent changes.

Before a stable API release, check:

- Legacy combat/recovery and native roar timing, targeting and cooldowns.
- Server-only addon controls, type changes, invalid/stale saves and missing addons.
- Two bosses executing the same addon independently.
- Completion, phase change, reload, death, removal, unload and shutdown cleanup.
- Temporary entity persistence through chunk and passenger saves.
- Burrow terrain/scale safety, target movement/exit/death, surface restoration and restart recovery.
- Radius membership, support and music while buried and after emergence.
- Event order, final audiences, unload-versus-death reasons and failing listeners.
- Lithium, Sodium, ETF, EMF, the intended pack and real multiplayer connections.

Compiling the code and reviewing the docs don't tell us how it behaves in-game. Runtime testing and deployment are still separate steps; no new API gameplay result or deployment is claimed here.

## Targeted compatibility work

Earlier targeted checks in the same release line covered:

- Native server tests with and without **Lithium 0.26.2+mc26.3**
- **2,700 native model comparisons** in an isolated client with **Sodium 0.9.2+mc26.3**, **ETF 7.2.4**, **EMF 3.3.8**, and Lithium
- Offhand ownership and transfer cases, including copied stacks, changed counts/data, replacement offhand items, and ordinary-totem conversion in the supplied pack

Recovery guards native `Brain.tick` behavior calls while preserving Lithium's optimized implementations, memory expiry, and sensors. Only marked recovering bosses pause behavior execution.

Normal Wardens and foreign emissive textures keep their own rendering/AI paths. Custom file audio uses native channels without a resource-pack SoundInstance, so mods that process only `SoundEngine.play` may not apply their effects to these clips.

Better Combat, Combat Roll, visual encounters, real connection loss, and full multiplayer interactions still need hands-on checks in the intended pack. The supplied pack result covers that tested setup. It doesn't establish compatibility with every pack.

## Pre-launch checklist

Run these checks in a disposable world or a backed-up test copy of the setup you plan to use.

1. **Load and permissions:** join with matching jars; verify operator commands and that ordinary users cannot edit.
2. **Lifecycle:** create/copy a template, set spawn, select regions, spawn dormant, activate, save/reload, and remove.
3. **Activation:** test outside-to-inside entry, already-inside spawn, redstone edges, dimensions, and region height.
4. **Combat:** cross every health cutoff; check melee/beam timing, close-range priority, target rotation, blocked swings, and cancelled wind-ups.
5. **Sequences:** test ordered/random subphases, Recovery, roar interludes, and phase/reload interruption.
6. **Support:** test late entry, exit/re-entry, health-percentage restoration, overlapping arenas, full inventory, moved offhand items, potion cooldown, death, and reconnect.
7. **Media and UI:** test the skin/eye/brow preview at your GUI scale, first-use audio downloads, phase/death sounds, music exit/fade, resource reload, and live glow.
8. **Rewards:** verify enabled source, expected default items, quantity/chance settings, vanilla-drop policy, and a single reward execution on death.
9. **Multiple clients:** repeat important cases with actual players and the network conditions you expect.

Passing an isolated test is a good start. Testing with actual players also checks packet timing and what happens when their actions overlap.

## Compatibility capture

Capture is operator-only, bounded, and disabled by default:

```text
/boss debug on
/boss debug status
/boss debug dump
/boss debug off
/boss debug clear
```

Turn it on while you reproduce a specific attack/support problem. It does not add a periodic AI snapshot system or diagnostic packet stream. Configuration, skin, sound, and encounter errors still provide normal warnings.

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

GameTests create a disposable world under `build/combat-gametest`, so you don't need a production server to run them. The separate `runClientcheck` task loads native model assets, compares transformed poses, reports its result, and closes. Development test mods are excluded from the universal jar.

Keep source, bundled presets/assets, regression fixtures, and wrapper files in version control. Keep runtime worlds, private server configuration, credentials, logs, caches, and generated builds out.

## API safety source review — 2026-10-10

The experimental API gained thread checks, interruption/cleanup guards, temporary-entity portal and cross-dimension rejection, relocation ownership checks, and signed 32-bit integer schema bounds. Java 25 / Minecraft 26.3 common/client compilation succeeded. Native injection signatures were inspected in the configured Minecraft bytecode. No game launch, runtime injection check, heap/load measurement or deployment occurred in this review.

Before release, verify interruption during start/stop/damage/relocation, simultaneous bosses, temporary entity portal rejection and unload, saved burrow recovery, and the editor with a server-only addon. Exercise the actual Lithium/Sodium/ETF/EMF environment. Existing release results do not verify this later source. See [API safety and resource limits](Addon-API#safety-and-resource-limits).

## Merged workshop checks

0.2.0-beta.4 combines core and companion 0.3.7. Recorded checks: offline full build,
5,216 core assertions, all workshop/file-worker suites, 37 native GameTests,
14 valid/11 invalid schema fixtures, 33 Cloudflare tests and real merged Java/local
workerd upload/publish/reconnect/shutdown. Packaged disposable servers cover disabled
access, enabled/unreachable TLS relay, legacy settings preservation, native commands
and old-companion rejection before initialization. Windows junction escape and
native/web stale publication are also rejected in regression fixtures.

No workshop tick watcher exists. Core commands use bounded workers; native editor
and preset-copy jobs keep separate bounded I/O-pool ownership. Permission/entity
access remains on Minecraft's thread. Retry has one timer with capped exponential
backoff. Shutdown cancels streams/requests/tasks; reader Errors settle futures.
No TPS/heap improvement is claimed from these short tests. Registry capture's
2 ms budget is soft per batch, not a guaranteed per-tick cap.

Rendered real-client/no-mod login, poor connections, full live-modpack fights and
long-running TPS/heap checks remain manual. Native codec checks are not a rendered
client session. The hosted website was not republished by this merge. Follow
[Workshop](Workshop) and [Playtest checklist](Playtest-Checklist) before release.

## Development preview: encounter PvP protection (0.3.0-beta.1)

The isolated 26.3 suite now has **47 required GameTests**, all passing with and
without Lithium 0.26.2+mc26.3. The seven new PvP cases exercise direct native melee,
sweeps, flaming/tipped arrows, splash healing/poison/instant harm, lingering
clouds, sourced effects, operator commands, TNT damage/knockback, owner logout
and save/read/reassignment, immediate radius entry/exit/reload/removal, fixed
boxes, overlapping encounter end and nested effect-context exception cleanup, and player-caused versus natural lightning.
Existing combat, rewards, support and workshop native cases also pass.

Full offline build passes **5,257 core audit assertions**, bounded file-worker
checks and all thirteen workshop suites. Independent schema validation passes
16 accepted and 12 rejected fixtures; portable contract export has 644 assertions.
The browser's separate schema/default/null/legacy/preset/round-trip checks pass
31 assertions. Native client boot/mask/model checks pass with Sodium/Lithium,
EMF 3.3.11 and ETF 7.2.5. This verifies loaded code, not rendered multiplayer PvP.

Real clients without the mod, high latency/loss, your live pack and Better
Combat/Combat Roll still require multiplayer playtesting. No TPS benchmark or
long-running heap profile was performed. No live jars were replaced and no
server was restarted; the website candidate is not published.


## Development preview: basic Better Combat compatibility (0.3.0-beta.2)

Exact test environment: Minecraft 26.3, Java 25.0.4, Fabric Loader 0.19.5,
Fabric API 0.161.0+26.3, Gradle 9.7.0 and Loom 1.18.2. Optional mods: Better
Combat 3.2.2+26.3-fabric (metadata 3.2.2), Cloth Config 26.3.158 and Player
Animation Library 1.2.8+mc.26.3. The official artifact's checksum and actual
hand mask, weapon lookup, server handler and configuration handshake were inspected.

All **54 required dedicated-server GameTests** pass with Better Combat,
including the existing 47. Seven added cases cover hidden equipment and full
inventory safety, native main-hand drinking/interruption/reuse, shared cooldown,
weapon swaps, dual-wield attacks, death/exit cleanup, actual committed server
hits, tested speeds, crits, scaled reach, phase crossing and protected multi-target
melee/Fire Aspect/knockback. All **47 required native tests** also pass without
Better Combat. Full build passes **5,257** audit assertions, the file-worker
checks, all **13** workshop suites and **644** portable contract assertions.

All **54 required tests** also pass with Better Combat and Lithium 0.26.2
together. An initial intermittent fixed-box overlap failure passed on diagnostic
rerun without a gameplay change. That fixture now moves the boss vertically
within the same loaded chunk and asserts it stays loaded/alive; PvP production
code is unchanged. The exact packaged jar boots dedicated servers with/without
Better Combat, creates/activates/removes a fight and shuts down cleanly. Workshop
disabled/unreachable, fixture migration and old-companion rejection pass.
The separate native client recheck without Better Combat passes 2,700 model
comparisons and 65,536 emissive pixels with Sodium/Lithium/EMF/ETF.

An intermittent preexisting catalog-test timeout was reproduced: accelerated
native GameTests consumed 300 ticks in 34 ms. The test now briefly yields while
its real worker is pending; production batch/deadline logic is unchanged.
Test-only `doTick()` calls advance embedded players without actual client
connections. Those calls and all test classes stay outside the distributable.

These are embedded native fixtures, not actual multiplayer. Client input and
animations, latency/loss, mixed-client login, your full live pack and graves
with Better Combat remain untested. Combat Roll was not included. Clockwork
itself remains optional on clients; Better Combat's own exact configuration
task rejects clients lacking its channel. No TPS or heap benchmark was run.

The only new gameplay integration checks hand usability at potion grant/refresh.
It is optional and adds no combat callback or tick listener. Nothing is deployed
or published; the 0.2.0 release snapshot is preserved. Use [the focused checklist](Playtest-Checklist#development-preview-better-combat-030-beta2).


## Publish autocomplete — prepared 0.3.0-beta.5, 2026-10-13

Common/client compilation and jar/source packaging succeed. No regression
tests or native game tests were added/run for this change. Source review shows
the callback runs only after a successful publication, on the existing file
worker. It updates one validated template name under the shared file-writer
monitor and publishes a sorted immutable snapshot for autocomplete. Save draft
does not call it. Current encounters retain their config snapshots; future
spawns continue to read disk normally. Failed notification reports publication
success with `template_index_refreshed=false`, leaving manual reload available.

The website/documentation notice is: **Run `/boss reload` to apply these changes
to bosses that are already spawned.** Legacy `reload_required=true` remains
valid for that purpose. Mod/website installation and beta.5 compatibility
declaration have not been performed; published beta.4/0.2.0 remain unchanged.

## Beta website publication — 0.3.0-rc.1, 2026-10-13

Beta declares exact support for mod 0.3.0-beta.4 and legacy 0.2.0, independently
of its website version. All 29 public beta file hashes match the tested capture;
root/scoped metadata GET/HEAD succeed. Foreign origins, invalid relay proofs and
private assets remain denied. Production's version and all 27 pre/post file
hashes are unchanged. No dev deployment, mod jar, server setting or credential
change was made.

The exact beta.4 jar's normal Java HTTP client reads public beta metadata and
reports compatible/writable. Against that actual declaration, 23 loopback API
assertions pass for owner/CSRF/origin/session isolation, exact JSON edits,
validated OGG upload, publication, withdrawn compatibility and revoked owner
permissions. The unchanged released0.2.0 API and current browser SDK's legacy,
autosave, catalog and upload paths pass; the captured website has 27 SDK/relay
contract tests. Public browser rendering was checked by the website owner.
Real Minecraft-account/cloud relay editing and publishing remain playtest work;
the earlier workerd/SQLite restriction was not bypassed. The native Minecraft
results below are historical, not a new game run for this website release.

## Beta host selection — 0.3.0-beta.4 preview, 2026-10-13

The packaged channel is explicitly beta, selecting `https://beta.clockworkboss.com`
for new build-channel configurations. Existing explicit URLs remain pinned;
`testing_channel=beta` deliberately overrides them with a separate identity.
The build and all 14 Workshop suites pass, including 62 channel assertions and
5,257 core audit assertions. Jar metadata and shared browser/relay selection
were checked. Gameplay code is unchanged; the native results below are from
beta.3, not a new beta.4 Minecraft run. No deployment, hosted login, server
setting changes, credential migration or website compatibility declaration
was performed. Current beta supports only mod 0.2.0, so this preview remains
read-only there until tested support is explicitly declared.

## Workshop channels — 0.3.0-beta.3 preview, 2026-10-13

- Full common/client build, 5,257 audits, file-worker checks and all **14**
  workshop suites pass. The new channel suite has **59** assertions for explicit
  build selection, legacy/pinned/custom URLs, independent identities, origin
  binding, no version-suffix inference, metadata/size/redirect checks, exact
  supported versions/capabilities and authenticated read-only/mutation gates.
- All **47 required native server GameTests** pass; gameplay/PvP code is unchanged.
- The **actual unchanged released 0.2.0 jar** runs the owner/CSRF/draft/download/
  publish regression in a separate Java classpath without new metadata. This is
  released API code with disposable HTTP/storage fixtures, not Minecraft account
  login or a hosted-cloud end-to-end test.
- Canonical browser checks pass for web0.2.1/mod0.2.0, empty dev allowlists,
  wrong origins/channels, missing/invalid/oversized metadata, read-only recovery,
  logout, autosave and a compatibility change immediately before raw XHR upload.
  Existing actual SDK autosave, item-catalog and sound-upload regressions pass.

The current beta declaration includes only 0.2.0; dev declares none. A new 0.3.0-beta.3 connection
there is correctly read-only until explicit compatible site publication. Browser
source/dev assets are prepared only. Captured release manifests and 0.2.0/0.2.1
website bytes are unchanged. No live/test settings, keys, deployments, commits or
pushes are changed. Live cloud/real-account login, pixel GUI checks, latency and
TLS/cloud relay end-to-end were not performed; the documented Windows
workerd/SQLite restriction was not bypassed.

## Local tested checkpoint: 0.3.0-beta.6

Prepared October 13, 2026, for existing friendly-fire, Better Combat/potion and
face controls. No additional roadmap mechanic was added. One universal jar:
`clockwork_bosses-0.3.0-beta.6.jar`, explicit beta build channel, API revision 1.

Exact artifact identity is retained in local release evidence.

- Full offline build/check passed: **74,241** audit assertions plus registered
  Workshop/file-worker suites.
- Native servers passed **56** required GameTests without Better Combat, **63**
  with Better Combat, and **63** with Better Combat plus Lithium.
- Native client passed **2,700** model comparisons, **65,536** emissive pixels
  and **393,217** face-mask assertions; editor passed **1,104** loot-GUI and
  **130** face-GUI assertions at three representative sizes, with a rendered preview.
- Exact jar/API passed **23** isolated session/publishing/security assertions.
  Packaged dedicated servers booted with/without Better Combat, exercised
  commands, handled disabled/unreachable Workshop and shut down cleanly.
  Loader rejected the old companion before duplicate initialization.
- Local website passed **68** regression checks and actual standalone browser
  Import/Download/edit/reimport with precise unknown data retained.

Versions: Minecraft 26.3; Temurin Java 25.0.4; Loader 0.19.5; Fabric API
0.161.0+26.3; Better Combat 3.2.2+26.3-fabric; Cloth Config 26.3.158; Player
Animation Library 1.2.8+mc.26.3; Lithium 0.26.2+mc26.3; Sodium 0.9.2+mc26.3.
Final native client/GUI used EMF 3.3.11 and ETF 7.2.5.

**Hosted beta is not yet compatible.** Its public declaration remains website
0.3.0-rc.3/build c68627b1, supporting only mod beta.4, beta.3 and 0.2.0.
The actual jar's HTTPS client verified beta.6 is read-only for editing/publishing.
Published beta controls/schema lack the new face fields. Local beta.6 website
Save/Publish tests use a deliberately synthetic declaration/auth fixture; they
do not establish live support. A separately approved beta website update is
required. Stable/dev sites and live server settings were not changed.

These server tests use embedded players. No real multiplayer, high-latency/loss
run, complete live modpack, actual gravestone interaction or heap/TPS benchmark
was performed. Real optional-Clockwork login remains pending here; a server
with Better Combat still follows Better Combat's own client requirements.
No deployment, installation, commit or push occurred. Historical released
0.2.0 and its main/tag snapshot remain separate.

## Separate Observatory development evidence

Test Mod **0.4.0-dev** uses a fingerprinted beta.5 development core snapshot, not stable 0.2.0 or an automatically interchangeable beta.6 jar. Its historical six-cycle stability fixture passed native death, four phases and cleanup across empty offhand, occupied shield and full inventory cases. Each fight took 195 native ticks. This low-damage fixture is not balance validation, reward coverage or proof of a leak-free server.

The later native GUI/shared-service extension compiled, but the full profile-launch → GUI → saved-results flow and browser connection to that shared service remain unfinished/unverified. Migration checks did not rerun the stability suite. [Boss Observatory and Test Mod](Boss-Observatory-and-Test-Mod) lists supported workflows, evidence and remaining coverage.

## Local tested candidate: 0.3.0-beta.9

The October 16 candidate is a public-beta build, not a stable release or an installed live-server update. Its packaged channel is explicitly beta, and addon API revision 1 remains experimental. That candidate is separate from the later stable 0.2.2 music-only release.

Local `dev` commit `cdba80576826ab63331e6b90719f0508c3e3cd04` was rebuilt offline in a fresh output folder. The receipt verifies the jar, sources and schema are byte-identical to the accepted candidate: the locally recorded jar, source and schema identities. The fresh 46-second build/check passed 74,306 audit assertions across 31 tasks. Earlier native/render/API evidence binds to the identical payload; heavy runtime checks were not rerun. No core push, tag, installation or deployment occurred.

- Build/check passed, including **74,306** audit assertions and registered Workshop checks.
- **36 native server checks** passed on each of Fabric API **0.161.0+26.3** and **0.163.0+26.3**, with Minecraft 26.3, Loader 0.19.5 and Java 25. They include the 100-tick deadline, veto/redirect/error handling, template-update backups/commands and PvP cleanup.
- The final minimum-API GUI run passed **129 face-editor assertions**, **52 burrow-widget checks** and **6,588 model comparisons**. Four low/high Body/Head screenshots were reviewed; the upper-face crop found in the first candidate was corrected in a fresh candidate.
- The exact final candidate jar passed a dedicated loopback boot, native commands and graceful shutdown. **11 loopback app/API checks** passed with synthetic owner/permissions.
- Local Workshop browser checks covered event-following expressions, independent rotations, body animation, skin controls, low/high layouts and Import/Download preservation. API Save/Publish checks are separate from clicking those buttons in an authenticated browser.

Linux/software-rendered evidence does not establish Windows graphics, real player login, connected multiplayer, full modpacks, Better Combat combos, binary-addon compatibility, balance or performance. A website deployment does not install a Minecraft jar. Frozen rc.3/0.3.0 and Observatory batches against them remain separate evidence; they do not validate beta.9's new features.

The separate rc.7 website receipt records 78 editor tests, 45 relay tests, 11 actual beta.9 jar API/app checks, 10 legacy 0.2.0 SDK flow groups and a hosted public browser preview smoke without warnings/errors. Its sealed artifact identities are retained with local evidence. This does not establish real-owner authenticated browser Save/Publish, an authenticated Minecraft login or gameplay acceptance. See [the Workshop deployment record](Workshop#verified-beta-deployment-030-rc7).

The template-update guide now reflects the beta.9 build and recorded checks. Keep static review, isolated validation and human playtesting separate; older source-only notes do not describe this committed rebuild.


## Beta.12 client companion candidate

This uncommitted private candidate keeps **0.3.0-beta.12** and produces:


The guarded Linux build completed jar, clientJar, sourcesJar, clientSourcesJar
and schema export. The client/common sources compile without the main output on
their classpath. Package inspection found 106 client-distribution classes, with
all 104 shared/client classes present in both distributions byte-identical and
no missing internal Clockwork class dependencies. Server implementation,
factories, relay, presets and music seed entries are excluded from the companion.
Both metadata files retain beta.12 and reject co-installation in one client.

An additional offline schema export actually registered the four supplied
beta.12 addon jars through the addon API and produced ten action descriptors.
It verifies advertised target-count fields and removal of retarget/icon controls;
it does not execute addon actions or establish in-game acceptance.

No regression suite, Minecraft process, native editor Save, mixed-client
multiplayer, physical listening, Windows rendering or full-modpack acceptance
was run for this split. Check the paired companion/full server, skins/face and
charge/burrow animation, music/voice, editor Save/reload, selector clicks,
reconnect/resource reload, full-mod singleplayer, and unmodded-client fallback
before wider use. Historical beta.11/earlier addon results do not verify these
binaries. No installation, source commit, release publication or core deployment
is part of this candidate build.


## Beta.12 shared short-sound candidate

This replacement candidate keeps beta.12, with a distinct full/client pair and
shared-sound schema. Both jar/source distributions and schema exports compiled
under the existing bounded Linux build guard. Package inspection found 108
client classes, including 106 shared/full classes with identical bytes and no
missing internal companion dependencies. All nine moved bundled clips retain
their original hashes; the full jar contains no preset OGG copies, and the
companion contains no server library seeds. The actual four-addon API export
retains ten action definitions, with the common cue and Roar source fields.

No new automated regression suite, Minecraft process, native Save, actual
audio-device decoding/listening, multiplayer negotiation or transfer cleanup
acceptance was run for these new sound-library bytes. Browser work is reviewed
separately. Check missing-only seeding with an existing config, local-source
compatibility, per-boss random pools, event/action/Roar/phase playback, source
inheritance, Save/reload/import/export, owner upload/impact/backups/deletion and
disconnect/resource reload with the exact pair. Older results do not prove it.
No release, installation or production website/core deployment is part of this build.


### Subsequent shared-sound Workshop qualification

The paired full and companion artifacts remain the same compiled jars for
that checkpoint. The matching beta website is **0.3.0-rc.10**, the immutable capture recorded with its local publication evidence.
Its reviewed checks passed: 97 editor, 35 relay, 13 packaged Java API scopes,
7 filesystem/security scopes and 6 SDK workflows. They cover exact nine-clip
seeding/streams, revisions/impact/backups, invalid audio, upload destination,
permissions, quotas, deletion refusal and opaque config/media consistency.
Rendered Save/Publish/Download preserved identical document bytes. Earlier
beta.12 and released 0.2.0 API/SDK regressions passed in isolated fixtures.

These are not joined Minecraft tests. Audio graphs were silent deterministic
fixtures. Subsequent rendered file-chooser checks passed for shared-library
and template-draft uploads, including ordered voice selection, exact config
publication and byte-identical published voice media. File prompts were approved
for that follow-up. Real hosted-owner authentication, native editor/client
delivery, spatial audibility and human listening remain open. All reviewed fixtures report
clean teardown; hosted asset/metadata verification is separate from an owner test.

</details>

</details>
