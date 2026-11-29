# Effects and typed action fields

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current particle and presentation contracts

Particle recipes add optional `motion.ground_collision` and
`motion.randomness`; the native move form exposes corresponding
`particle_motion` and emitter/explosion fields. The addon API remains
experimental revision 1. Existing constructors and recipes retain default
free flight and their existing variation behavior unless changed deliberately.

Ground stopping is shared by visual centers and server contacts, with owner-
bounded seeking. Open-path wraps/reversals split sweeps rather than creating
a hit across a teleport. The effects audit also bounded expanded geometry,
corrected inherited Java-model textures and moved GLB decoding/preparation
away from render submission. These are source changes, not a performance claim.

Use [the particle guide](Particle-Randomness-and-Ground-Collision) and
[animation appearance](Animation-Visibility-and-Opacity) for authoring and
peer-capability limits. Older beta/web evidence below remains versioned.

## Staged beta: animation authoring is separate from effect motion

The build.14 statement below that custom animations are future work describes
that older checkpoint. Staged source now has a Warden animation workbench,
shared clips and a saved-model route. Warden setup props are preview context;
imported GLBs use a matching rig and separate model-bound editor.
See [saved models and animations](Saved-Models-and-Animations).

## Staged animated attachments and trails

Animated attachments let cosmetic effects follow a sampled body frame or prop
socket. The attachment settings reject contact damage. A damaging weapon uses
the explicit damage window on its prop cue.

Trails draw from sampled anchor history. They start a new segment when the
prop, rig or anchor changes, when the anchor disappears or teleports, or
when a late-joining client lacks the earlier samples. Released particles keep
the frame captured at birth. The timeline preview supports scrubbing through
the sampled history.

Focused headless checks cover attachments, props and sockets, cylinders, and
the wider particle, movement, timeline and shape contracts. Native presentation,
multiplayer and GPU acceptance are pending. Live imported GLB bodies and
their adapter for controlled prop damage and throws are staged. Imported
contact requires exact rig and revision checks and bounded continuous motion.
See [staged weapon hits and visual props](Saved-Models-and-Animations#staged-weapon-hits-and-visual-props).

## Reviewed local combined preview

The beta web scene composes the selected body, persistent equipment,
authored attachments, detached throws and cosmetic effects in one retained
scene. Camera-only redraw does not advance time or resample the animation.
That preview doesn't run native AI, world lighting, collision, accepted
damage or Minecraft sound events. Read
[Previewing models and effects](Previewing-Models-and-Effects) before treating
the local source/fixture result as a game result.

<details>
<summary>Earlier version reference and checkpoint notes</summary>

For the **beta.10 build.1 development particle overhaul**, see
[the native particle source guide](In-Game-Editor#development-particle-sources-beta10-build1).
Sources compile once into ordinary particle nodes; the existing action scope
owns interruption cleanup. Sprite sheets reuse the client texture cache and
per-particle UVs. Sources create no server entities. The five-source-per-shape,
256-particle-per-source and 1024-live-damaging-particle whole-move bounds apply.
API/catalog readers need the matching beta.10 decoder for field-local references.
This is not a public 0.2.2 or hosted Workshop update.

For the newer native stage, see [Surface layers and easing (beta.4)](Surface-Layers-and-Easing). The build.14 reference below remains historical.

## Start with a reusable move

This page describes **0.3.1-beta.2+build.14 development**. The API remains
**experimental revision 1**. For the ordinary authoring flow, use [Moves and
sequences](Moves-and-Sequences); [Making a tracking fireball](Making-a-Tracking-Fireball)
is a complete wizard tutorial. Built-in Effect and Summon need no external addon.
The separate returnable-fireball addon is not a continuously homing Effect.

The latest particle/movement controls are in [the build.14 reference](#build14-particle-movement-and-editor-reference).
Older measured checkpoints on this page retain their original scope. They don't
make current Windows/shader, real-owner, multiplayer or performance guarantees.

This is an experimental extension to API revision 1. It is not a stable API
promise, a release announcement or evidence of hosted Workshop deployment.
The four existing gameplay addons remain separate from this API work. TNT,
shulker shots, firework circles, splash potions and Oozing zombie waves have not
been added here.

## Built-in Effect subphase

Choose a phase and subphase, set **Type** to **Effect** (`clockwork_bosses:effect`),
then choose **Effect editor** beside Close, or **Action settings → Edit Style**.
In the current alpha, both open one workspace: compact fields in scrollable,
collapsible sections on the left, and a fixed Warden/flat-ground preview on the
right. Shape/timing, texture mask, color, spatial/time gradients, animation and
position each have their own section. There are no Next/Prev pages for these
effect controls. Other custom addon lists retain their generic typed editor.

Mask cards show the registered PNG on a checkerboard. Loading a card queues
validated preview assets, never an attack. Colors have a swatch/color picker;
gradients have two to five inline stops with color and position controls.
The scene includes a time slider, Play/Pause, Restart, Orbit, Tilt and Zoom.
Valid edits update the scene; an invalid partial value keeps the last valid
preview and blocks Apply. Scroll with the wheel, scrollbar or Page Up/Down.
Use **Apply to template**, then **Save** in the parent editor to persist changes.
Cancel discards this workspace's edits. Unknown saved extension data is retained.
No example addon is required; both client distributions read the server's data.

The native scene has a fixed pixel/mesh budget and updates at most 20 times per
second while playing. It releases its render target and detached Warden when
closed or replaced; decoded assets use the bounded connection cache. Mask requests use the
existing server permission checks and request limiter: at most one per 800 ms,
and 32 distinct asset sets per workspace. The existing preview request API is
reused; the beta.2 particle capability is negotiated separately. These authoring
visuals do not establish terrain, audio or combat acceptance.

Release stages are explicit: public 0.2.2 uses `workshop.clockworkboss.com`,
the 0.3.0 beta build uses `beta.clockworkboss.com`, and current 0.3.1-beta.2
alpha work uses `dev.clockworkboss.com` (`workshop_build_channel=development`).
A version suffix alone does not choose a site. Existing explicit `relay_url`
or `testing_channel` choices remain overrides. To deliberately follow the build,
use `use_build_channel=true`, remove/comment `relay_url`, leave `testing_channel`
blank, and run `/boss workshop reload`. Do not silently replace an owner's pin.
The finished 0.3.0 core is the beta baseline. The current 0.3.1-beta.2
development build contains this experimental workspace. Native source changes
do not deploy the Workshop.

An Effect starts with **Damage per hit = 0**, so existing effects stay visual-only.
The default Hold policy pauses native attacks and movement; Normal AI and Boss
movement cues provide explicit alternatives. The sequence advances when the effect
finishes. Its position and horizontal facing are captured at the start. Flat
shapes use loaded terrain; beams follow that captured facing. Previewing never
executes an action, damage or block changes. Action cleanup stops presentation
and releases its hit history on completion, phase change, reload or teardown.

### Optional contact damage

Open the workspace's **Damage** section. Damage per hit is 0–1,000 health points
(2 points = one heart). Choose a native damage type and either **repeat** or
**once** per player per cast. Repeat is the default, with a **10-tick interval**
(twice per second at 20 TPS); it can be increased to 1,200 ticks. Once ignores
the interval. The first contact is eligible after the effect is ready and its
Damage delay expires (zero by default). Entering later starts that player's own
clock. Leaving and returning
does not reset a previous attempt.

These are damage attempts through Minecraft's native pipeline, attributed to
the boss. Armor, absorption, shields, resistance, difficulty, player damage
cooldown and mod vetoes follow the selected type's native rules. A rejected or
blocked hit still consumes its attempt. No cooldown is cleared and separate
casts do not bypass a player's native protection.

The dropdown supports `minecraft:mob_attack`, `magic`, `in_fire`, `freeze`,
`wither`, `lightning_bolt`, `explosion`, `sonic_boom`, `thorns` and `dragon_breath`
(all in the `minecraft` namespace). Selecting a type does not spawn lightning,
explode blocks, ignite the player or add potion effects. Native tags decide
which protections apply; a magic or sonic type may bypass protections that a
physical mob attack respects. Server validation rejects unsupported types.

Hits use the same shape, offset, terrain projection and Cast growth as the
visual. Rings hit their band and leave the central hole safe; discs cover their
surface, beams use their grown path, and solid sphere/dome/box/cone shapes
include their interior. A sprite hits its plane. Transparent mask pixels,
brightness pulses and color gradients remain cosmetic, not collision holes.
Only living eligible arena participants can be hit; spectators, creative or
invulnerable players still follow normal native eligibility and damage rules.

The existing action tick checks contact; the ten-tick manager watcher remains
for encounter management. Each player has independent bounded hit history
(at most 4,096 distinct IDs per cast). Cooling-down players skip collision work;
loaded-terrain samples are reused across targets in a tick. No separate timer,
background task, saved tracking map or chunk load is introduced. Asset warmup
uses the effect handle's readiness and age rather than the action start time.
The API's registered effect recipes remain presentation-only; addons opt into
combat explicitly through `BossCombat` and `BossActionContext.damage`.

Existing `clockwork_effects_example:warning` subphases remain unchanged and still
need their optional example addon. They are not silently rewritten. New effects
can use the core action. Matching Workshop controls read the same server catalog;
local implementation does not imply a hosted deployment.

## What an addon can declare

| Area | Available building blocks |
| --- | --- |
| Geometry | Beams, cubic curves, rings, discs, cones, fans, boxes, spheres, domes, convex planar polygons |
| Presentation | PNG sprites and frame strips, grouped data models, trails, deterministic particles, native item/block item models, labels/countdowns |
| Animation | Layer start/duration/repeat, fixed/line/orbit/helix/Bezier paths, position/rotation/uniform scale, numeric keyframes and easing, color transition, opacity, UV scrolling |
| Placement | Fixed positions or loaded entity feet/chest/eyes, local offsets, start/end anchors and aimed frames |
| Sound | Vanilla sound IDs or validated short OGG assets; position, loop, volume/pitch tracks and fade through volume |
| Local screen effects | Capped tint and optional camera shake; player preferences always apply |
| Combat helpers | Participant targeting, shared geometry queries and explicit hit ledgers through native damage |
| Ownership | Action and encounter resource scopes, releasable leases, temporary entities and native Oozing/slime descendant ownership |
| Editor fields | Scalars, choices, colors, resource IDs, durations, vectors, nested groups and bounded lists |

Register through `BossActionRegistry.Registrar`: `effect(EffectDefinition)`,
`asset(EffectAsset)`, and `fields(actionId, List<BossField>)`. Action, recipe and
asset IDs use the addon's namespace. Registration closes after initialization;
duplicates, unresolved assets, incompatible asset kinds and cyclic models fail
registration. Settings remain under that action's `action_settings` object.
This extension does not turn every addon into an action or add a universal
phase-level addon configuration registry.

## One server-owned execution

1. Register immutable definitions at startup. Decode/validate recipe data once.
2. In `BossAction.start`, call `context.effects().play(id, placement, parameters)`.
3. The server negotiates client features and sends bounded, hash-checked assets.
   `handle.ready()` stays false while required assets prepare. This can take up
   to 200 server ticks before a visible failure ends the effect.
4. Use `handle.ageTicks()` after readiness for telegraphs. Client interpolation
   and visual detail never schedule damage. `handle.move()` updates placement.
5. Complete the action or close its handle. The core also closes its scopes on
   phase/subphase changes, reload, death, removal, unload, shutdown and failure.

`actionScope()` ends with this action. `encounterScope()` deliberately survives
subphases and ends with encounter teardown/reload. `resources().own(alive, cleanup)`
returns an idempotent lease; release it to reuse an active slot. Cleanup runs in
reverse acquisition order and continues after cleanup errors. All calls belong
on the server thread. Scopes never hold chunk tickets.

`scope.ownEntity(newEntity, true)` must run **before** adding the entity to its
world. It rejects existing mobs, players, bosses and already-owned entities.
The `true` flag propagates ownership through native Oozing spawning and slime
splitting. Descendants share the same quotas and cleanup. It does not recognize
arbitrary third-party spawn callbacks; those entities must be explicitly owned.
An exhausted descendant budget stops and cleans up the owned scope rather than
publishing unowned offspring. The legacy `context.ownEntity` remains available
with its original 64-resource cleanup contract.

## Recipe format

```json
{
  "format": 1,
  "duration": 60,
  "fallback": "required_client",
  "nodes": [{
    "shape": "ring",
    "duration": 60,
    "radius": {"parameter": "radius", "default": 5},
    "width": 0.35,
    "ground": true,
    "color": "D89C1B",
    "end_color": "780015",
    "opacity": {"keys": [[0, 0.4], [40, 1], [60, 0]], "easing": "smooth"}
  }]
}
```

Times are server ticks. A node must fit within its enclosing duration. Scalar and bounded structured
parameter placeholders can occur in root or node fields; unknown parameters,
unknown recipe properties, invalid values and duplicate JSON keys are rejected.
Numeric tracks support `linear`, `smooth`, `in`, `out` and `step`. Models are
the same bounded recipe format, not executable Java, shader code or arbitrary
Minecraft model JSON. PNG files are at most 1024×1024; individual assets are
at most 768 KiB. Sounds use the existing short Vorbis validation limits.

Ground projection supports rings, discs, fans and polygons on loaded terrain.
It uses an entity-independent collision context and ignores fluids. Missing
chunks are never loaded; a missing surface leaves the supplied point unchanged.
Hit queries use the same transforms/projection, but mesh sampling and dome
bounds are conservative approximations, not a pixel-perfect collision promise.
Keep attack margins readable and playtest them. Particle style names are
`dust`, `spark`, `smoke`, `flame`, `soul` and `end_rod`; these are deterministic
recipe particles, not configurable server particle entities.

`fallback: particles` supplies a limited outline for unsupported clients.
It does not reproduce full geometry, textures, labels or audio. Choose
`required_client` when accurate presentation is necessary: an unsupported
nearby viewer prevents the effect, and a late unsupported viewer ends it.
Do not turn off the rich interpreter for everyone to accommodate that fallback.

## Damage remains on the server

Use `BossCombat.targets` for bounded participant selection and
`BossCombat.intersects` for a geometry query. Create a hit ledger for an explicit
attack/volley/detonation, choosing `ONCE`, `EVERY_CALL` or `INTERVAL` yourself.
Separate attacks need separate ledgers; same attacker/tick is not inferred to
be a duplicate. `ledger.damage` requires a ready effect and uses the existing
native damage pipeline, including armor, invulnerability and other mods' vetoes.
A veto consumes that ledger attempt. Choose `EVERY_CALL` for intentional retries.
No timer is cleared and no rejected damage is reapplied in a callback.

## Shared editor definitions

`BossSetting` and its existing scalar factories remain unchanged. `BossField`
adds typed controls. The in-game editor and matching Workshop read the server's
same descriptors. The server validates bounds and availability again at Save.
Missing/null values use declared defaults; existing values and unknown saved
members survive edits. Unknown members are not passed to executable settings.
Lists allow removal/reordering while preserving unknown members of surviving
entries. Arbitrary edits to unknown members remain rejected.

Native group/list/vector controls use Apply/Cancel/Default. Apply changes the
parent draft; Save persists it. Reload is not Save. Old clients cannot edit rich
fields: the server reports the missing capability. Missing-addon settings stay
in the file, but the unavailable action cannot execute. Resource fields accept
validated IDs; a universal asset browsing UI is not part of this extension.

The existing 24,000-byte native Save-patch limit still applies. Keep individual
groups and lists small enough to edit in that budget, and save large sets of
changes in batches. Full-document Workshop/import limits remain separate.

## Masks, gradients and casting previews

An addon can register `preview(actionId, new EffectPreview(effectId, bindings))`
after its effect and typed fields. Bindings map recipe parameter names to declared
settings paths, for example `palette` to `style.spatial_gradient`. Use the same
bindings when executing the action so the preview describes its actual recipe.
The exported schema includes `x-clockwork-effect-preview`; the native editor
uses the matching action descriptor. Neither editor executes the action factory.

Use `BossField.gradient` for an optional list of **two to five** color stops.
Each stop has a six-digit RGB `color` and a `position` from 0 to 1. Positions
must increase. Empty disables the gradient. The server validates these values
again; saved extension fields survive edits. Both editors provide a color picker
beside the hex input, a position slider for each stop and an Add color button.
In Minecraft, Apply the nested editor, then Save the containing template.

Recipe appearance fields are independent:

| Field | Meaning |
| --- | --- |
| `mask` | Registered alpha PNG ID, or `none` |
| `spatial_gradient` | Stops across the shape |
| `gradient_axis` | `radial`, `around`, `x`, `z`, `height` or `length` |
| `time_gradient` | Stops over the layer duration |
| `uv_scroll` | Mask cycles per second; positive flows along a beam from its origin |
| `cast_ticks` | Beam/curve growth time; zero appears at full length immediately |
| `pulse` | Brightness/opacity pulses per second; zero disables |
| `ground` | `true` projects flat shapes; `auto` projects only ring/disc/fan/polygon |

Spatial and time gradients can be combined: the two RGB colors multiply.
Masks change visible opacity, not hit detection. Growth changes the beam/curve
extent used by shared geometry queries. Damage still requires an explicit
server action and a ready handle. A visual example does not damage players.

Built-in neutral masks are `clockwork_bosses:mask/thorns` and
`clockwork_bosses:mask/runic_lightning`. Choose colors separately: the same mask
can be red, gold, blue or a gradient. Original generated artwork is normalized
once into bounded white-alpha PNGs of at most 512 pixels. Addons may register
their own validated PNGs through the existing asset API; no shader code or new
client classes are needed for each addon.

For a casting beam, start with `shape: beam`, `length: 8`, `width: 0.8`,
`cast_ticks: 20`, `uv_scroll: 0.5`, `pulse: 1` and the runic mask. Twenty ticks
is one second of normal game time. The effects example exposes these controls
under **Style**, with independent Shape, Mask and gradient choices.

The native **Effect editor** workspace (formerly **Effect preview**) and the matching Workshop preview show a
reference Warden on flat ground with orbit, tilt, zoom and playback controls.
Beams, curves, rings, discs, fans, cones, boxes, spheres, domes, polygons and
sprites share the mesh conventions. Beta.2 previews also sample particle layers.
Moving trails, native item/block, audio and screen effects still need an in-game check. The reference Warden is not a
promise to reproduce custom skins, terrain, shaders or lighting.

The beta.2 native preview is bounded to a one-megapixel target, 20 scene updates
per second, 2,048 effect quads and 16 effect textures. Spatial gradients subdivide
faces; that cost is charged to the existing render budgets. Closing the native
screen releases its render target and detached model. Browser page changes stop
animation, abort requests and discard local images. Verified game assets remain in the bounded connection cache until
disconnect. Authenticated Workshop GET/HEAD routes expose registered PNGs only.

Use the matching full client **or** companion, never both. These additions
negotiate `effect_appearance_v1` independently of the earlier feature mask.
Older clients receive the recipe's limited fallback or the required-client
rejection; the old protocol's feature range is unchanged. The shared
version label alone does not identify a matching build. Local Workshop
implementation and tests do not imply a hosted deployment.

## Defaults and server impact

`config/clockwork-bosses/effects.properties` is created if missing. Restart to
apply changes. Existing deliberate settings are not overwritten.

| Setting | Default | Allowed |
| --- | ---: | ---: |
| `temporary_entities_total` | **1024** | 1–8192 |
| `resources_per_scope` | **512** | 1–4096 |
| `resources_created_per_scope` | 8192 | 1–65536 |
| `effects_per_scope` | 64 | 1–1024 |
| `effects_total` | 512 | 1–4096 |
| `effects_created_per_scope` | 4096 | 1–65536 |
| `anchor_update_ticks` | 5 | 1–20 |
| `vanilla_points_per_effect` | 48 | 3–256 |
| `vanilla_update_ticks` | 4 | 1–20 |

These are ceilings, not spawn targets. The 1,024 temporary-entity quota is shared
across this API's scopes, including tracked offspring. It does not change the
vanilla world's entity limit. One scope also counts non-entity leases against its
512 active resources. Finishing/releasing resources frees active slots; lifetime
limits prevent an action from creating unlimited work by constantly recycling.

Additional fixed bounds: 256 layers per expanded recipe, four nested levels,
12,000 ticks, 512-block transform extent, 256 catalog definitions/4 MiB,
256 assets/64 MiB compressed and 64 live GPU textures/64 MiB decoded per viewer.
Admission reserves complete essential shapes at a minimum detail floor before
optional decoration. Higher local detail uses spare capacity. Local audio shares
the existing eight-channel custom-sound pool; player volume settings, a busy
audio pool or a resource reload can suppress/restart audio. Do not use a sound
as the only attack warning.

The server ticks active executions and sends bounded updates; it does not build
client render frames. Geometry queries and native mob AI still cost server time.
Real Oozing entities retain their native AI cost. These bounds are not a measured
players-per-server or FPS guarantee.

## Developer tools and current verification

`/boss effect list`, `/boss effect play <id>`, `/boss effect status` and
`/boss effect stop` are operator preview/debug tools. Previews do not execute
addon gameplay or damage. `/clockworkeffects` exposes local presentation settings
and status. Camera shake defaults off; screen tint is capped.

The development suite separates pure schema/geometry/resource checks, native
ownership tests, native editor/network/render tests and Workshop DOM fixtures.
Consult the accompanying private build receipt for the exact tested candidate.
Compile/package success alone is not gameplay, human listening, hosted owner
acceptance or performance profiling. The API remains experimental until its
playtest and compatibility review are complete.

### Arrow controls and Cast growth

The in-game and development Workshop editors provide arrow steps beside numeric
fields, including action settings, positions and animation values. Integers and
durations move by one; most decimal fields move by 0.1, and ranges no wider than
one move by 0.01. Existing face-scale steps remain 0.5. Angular controls move by
one degree. Arrows keep exact decimal values, clamp at the field limits and do
not round an imported value onto a new grid. Invalid text stays available to fix.
Stepping an inherited field creates an override only when its value changes.

Gradient positions move by one percentage point. Preview time moves by one server
tick; camera arrows change orbit/tilt by one degree and zoom by 0.05. Sliders and
typed inputs remain available. These preview controls never modify the template.
Apply changes the template draft; the parent Save still writes it to the server.

`cast_ticks` now works on every geometric shape. Rings, discs, fans, cones,
spheres, domes, boxes, polygons and sprites grow from their local origin before
placement, rotation and ground projection. Their entire mask and spatial
gradient grow with them. Beams and curves reveal their path; trails reveal the
travelled line. Model assets, rendered items/blocks and particle geometry also
grow. Sound, label, screen tint and camera shake keep their existing semantics.
Zero ticks means instant full size. Each repetition starts a new cast, and zero
progress produces no geometry or effect hit volume. The shared geometry query
uses the growing dimensions; visual effects still do not apply damage by themselves.
Ordinary child layers retain independent timelines and placement transforms.

These controls were introduced in **0.3.1-beta.1** and are retained in the matching
**0.3.1-beta.2** development build. They do not change the public 0.2.2 release or
the separately hosted 0.3.0 beta editor.


## 0.3.1-beta.2: delayed damage, particles and native preview

The description and recorded checks below belong to the earlier completed beta.2
delivery. [Surface-following and native-particle controls](#work-in-progress-surface-following-and-native-particles)
were later expanded in numbered development builds. Use the matching build.14
test pair and the current reference below; version spelling alone isn't enough.

The built-in Effect action now has **Damage delay** (`damage.delay_ticks`), in
server ticks, from **0–1,200**, default **0**. This is separate from the repeat
interval, which still defaults to **10 ticks**. Twenty ticks is one second at
20 TPS. The visual
starts when its required assets are ready, and that same playback age starts the
delay. No damage attempts happen before it expires. Each participant's repeat
interval begins at their first eligible contact after the delay. A delay at or
beyond Duration makes that cast harmless. Cast growth still determines the
actual contact shape. Particle decoration never extends the damage area.

The optional **Particles** overlay defaults to count **0** (disabled), with a
maximum of **256**. Its 15 fields cover count, style, lifetime, size, spread,
speed, gravity, opacity, base color, spatial direction, spatial/time gradients,
and three emitter-offset coordinates. The six tintable billboard styles are
dust, spark, smoke, flame, soul and end rod. They are
rendered geometry, not spawned mobs or native particle-engine instances. Each
particle renews after its lifetime, with staggered births. The emitter offset is
relative to the frozen cast origin, independent of the mesh's style offset.

Particles have their own base color, spatial direction and spatial/time gradients
with up to five ordered color stops. Both gradients together multiply their
colors. Time color follows the whole cast, not each particle's lifetime. Spatial
color is sampled at each particle center before billboarding, so orbiting the
camera does not change the color. Spread supplies the spatial normalization
extent, floored at 0.001 for zero spread. The shared Cast growth also grows the
particle overlay. Client presentation budgets can omit this optional decoration;
the essential attack shape and authoritative damage remain unchanged.

The in-game effect preview now uses Minecraft's picture-in-picture render path,
real Warden model, native texture cache, depth and alpha blending. It replaces the
small software rasterizer and duplicate PNG decoder. Drag the scene to orbit and
tilt; use the mouse wheel to zoom. Click the scene then use arrow keys, +/- and
Home, or use the existing sliders/arrows and Reset view. Camera input changes no
saved field. The timeline samples deterministic particle motion without spawning
entities, running an attack, playing audio or retaining particle history.

A visible preview builds geometry at most 20 times per second; paused frames reuse
the native render target until settings, camera or assets change. It limits the
effect scene to 2048 quads, 256 expanded nodes, 16 effect textures and a one-megapixel
offscreen target, plus a fixed floor and reference Warden. Low-detail shapes and
the configured particle overlay receive space before spare geometry is spent on
smoother curves. Closing the screen
releases its target and detached model. Registered effect assets continue to use
the existing bounded connection cache. World rendering and native preview share
one bounded layer traversal; settings recompile when edited and completed mask
requests reuse their validated data. A preview is not a real-terrain, shader,
lighting, combat or performance test.

Use matching beta.2 server and full OR client-companion jars. The optional
`effect_particles_v2` handshake guards zero-count and new gradient particle
recipes; older clients keep their previous protocol and receive the existing
fallback where allowed. The development Workshop reads the same action metadata
and portable particle formulas. The browser uses **WebGL2**, with a software
fallback; it does not run Minecraft's renderer. Camera and timeline controls
remain preview-only.

To edit the core action, use **Type → Effect → Effect editor → Damage/Particles →
Apply to template**, then **Save** in the parent editor. Apply changes only that
editor's draft. In Workshop, **Save draft** writes the draft, **Publish draft**
updates active files, and a fresh reopen reads those saved values. Previewing
never executes damage or spawns entities.

Five optional addon compatibility builds target the full **0.3.1-beta.2** core
exactly. Install these server addons with the full server core; do not load them
into a companion-only client. Their addon version labels are unchanged. A
compatibility rebuild is not a new addon release, and the built-in Effect action
still needs no addon.

### Recorded beta.2 development checkpoint

The final delivery passed Gradle checks and an actual companion-only native
launch. The recorded **24 native server cases**, **195 full native client
assertions** and **five addon builds** apply to byte-identical production classes
from the preceding candidate. The final companion separately passed **9 native
preview/lifecycle assertions** without the full core. **193 shared classes** are
identical across distributions and all **11 required client mixins** are
registered. Full-client checks include native Save/reopen; the companion-only
smoke does not repeat server-editor Save/reopen. These checks were not rerun for
this wiki review.

The matching Workshop reports **192 editor passes**, **one optional legacy-export
skip**, **65 relay passes**, **33 mesh** and **144 particle parity samples**, plus
**15 final-jar SDK scopes** and **10 invalid-input rejections** without saved
changes. The actual captured browser exercised Save/Publish/reopen and a narrow
mobile layout without overflow. Browser camera changes and Cancel left JSON
unchanged; Apply did not write server files, Save changed only the draft,
and Publish/reopen retained the reviewed values.

The later publication record confirms **dev-only Workshop deployment** with
support for **0.3.1-beta.2**. The publisher checked **96 served asset responses**
and **9 access-control/disconnected probes**. This supersedes the earlier local
publication-pending note for this development checkpoint. Stable 0.2.2 and beta
0.3.0 website providers and compatibility metadata were preserved. Core and wiki
changes remain uncommitted; deploying the website did not install Minecraft jars.

Native evidence used Linux software OpenGL and a null audio device. It does not
establish Windows/NVIDIA, Iris/shader or listening acceptance. Browser owner
identity was synthetic on loopback; hosted edits with the actual owner's session,
physical pointer feel, human fights and performance remain unverified. WebGL2
was used in the final browser capture; fallback/context recovery and synthetic
pointer probes came from earlier checks on identical renderer bytes. Optional
exact legacy binary/export baselines were unavailable. These scoped results do
not close unrelated older issues or establish full release acceptance.

<a id="work-in-progress-surface-following-and-native-particles"></a>

## Build.14 particle, movement and editor reference

The earlier source-only/awaiting-delivery notes are superseded by delivered
**0.3.1-beta.2+build.14** and its matched development Workshop. Use the exact
numbered build on server and modded clients. Source/build and authoring checks
don't establish every visual provider, pack, multiplayer or performance case.

### Wizard, timing and cues

For an Effect move choose **Build move with questions**. The wizard offers
Ground slam, Roaring breath, Double slam / aftershock, Expanding ring, Charged
beam, Pulsing hazard, Delayed particle spray, Travelling elemental sphere, Meteor
strike and Start from scratch. Guided slam/breath pages link useful timings;
**Show all settings…**, **Advanced** and **All effect settings** expose the rest.
Switching to manual timings doesn't automatically throw away a hand-edited cue
timeline. **Rebuild timing (replace cue edits)** explicitly replaces those cues.

Seconds and Ticks represent the same clock: 20 ticks/second and 0.05-second steps.
The timeline can select/scrub, drag and resize cues. Cues cover visual windows,
particle emission, damage impacts, sound, registered animation, Boss movement,
Refresh aim and Change target. There are at most **32 expanded cues**. Repeated
impact starts remain at least **10 ticks** apart; normal damage immunity still
applies. Fades fit inside their visual windows, and particles can outlive emission
without gaining a longer damage window. Separate size/opacity curves can change
shape radius/length/height and particles across cast, life or distance.

**Apply to move/template** changes the parent draft. Native **Save** writes the
selected move/template. Workshop **Save draft**, **Publish draft** and boss reload
are separate steps. Preview targets, camera movement, playback and scrubbing
don't run damage or collision. The optional preview Sound control rehearses cues;
it isn't a listening or live combat test.

### Targets and moving effects

| Control | Behavior |
| --- | --- |
| Aim / placement | Boss facing, Aim at player, Center on player or World axes. Aim at player keeps the source at the boss; Center on player places the area at the selected aim point. |
| Target | Current target, Nearest, Farthest or Random; one eligible encounter player is selected within 64 blocks. |
| Aim point | Auto, Feet, Body or Head. Auto uses Body for directed attacks and Feet for placed areas/drops; Body is current hitbox center, Head is eye position. |
| Target tracking | Locked, Continuous, or Until the Lock after time. It follows the selected player, not a new nearest/random player every tick. |
| Movement path | Stationary, Line, Arc, Curve, Orbit, Position keyframes or Drop above target, with launch/travel timing and easing where applicable. |

No eligible target at cast start skips a player-targeted cast. Continuous tracking
freezes the last valid aim on target loss or an out-of-bounds teleport; its clock
doesn't restart. Drop paths follow horizontal movement while retaining fall
timing. **Refresh aim** samples the same UUID; **Change target** reapplies the cue's
rule and may choose that same player again. These explicit cues can end a cast
when their requested target is invalid; they are not the continuous-loss policy.

**Detonation** has independent timer, player and wall triggers. The first enabled
trigger starts one separate Explosion stage. Launch/Arrival select the fuse
clock; collider radius is an independent **0.05–2 block** sphere. Contact uses
swept player boxes and solid block collision shapes; it doesn't destroy blocks.
An eligible intercepting player can trigger it. Unloaded terrain stops a
wall-checked cast without chunk loading. See [the timer and impact variations](Making-a-Tracking-Fireball#timer-only-and-impact-with-timeout-variations).

### Move the boss or attach the effect

**Default boss behavior** is Hold or Normal AI. Normal AI can permit native
melee/sonic separately; it isn't a recorded preview path. **Boss movement speed**
is a temporary **0.25–5×** multiplier, restored when the move ends. Boss movement
cues can override that multiplier during their AI window or prescribe a
collision-aware Line/Arc/Curve path. Their speed/duration controls stay linked.
Scripted steps are bounded to two blocks per tick and don't load chunks; blocked
terrain can prevent the pictured route. This is ordinary server movement, not
teleportation or a terrain-destroying attack.

**Effect follows** selects Cast, Position or Position + facing. Position can
follow the boss while aiming at a player; Position + facing uses Boss facing.
**Release emitted particles** lets already-born particles retain their own
trajectories instead of following the boss. Effect motion, boss navigation and
particle attachment are distinct settings.

Registered animation cues have independent duration and **Animation speed**
(0.05–8×). They don't make damage, movement or particle clocks run faster. Loading
arbitrary custom animations remains future work; choosing a pose isn't a new
animation asset pipeline.

### Shape, particle and explosion damage

Shape contact and deterministic particle contact are separate choices under
**Damage from**. **Damage delay** is 0–1,200 ticks; a delay at/beyond the action
duration is harmless. Repeat uses its own interval, default 10 ticks, or choose
once per player. The server owns eligibility, contact and normal damage rules.
Masks/materials/gradients don't carve collision holes, and decorative particles
don't enlarge a shape. Fully invisible contact isn't used to surprise a player.

Travel and explosion area damage are independent. Explosion damage is attempted
once per eligible touched player during its configured shape window. Explosion
particles and native Minecraft particle providers are **visual-only for damage**.
Selecting Fire appearance or a damage type doesn't place fire, spawn lightning
or destroy blocks. Travel damage can consume immunity before the blast; neither
stage clears native protection.

Shape/particle/explosion knockback has Default, Disabled or Custom policy.
Custom force can set direction, falloff and bounded resulting velocity. It follows
accepted damage unless **Push without accepted damage** is explicitly enabled.
Knockback resistance still matters. A visual-only particle layer can therefore
have an explicit push-only policy without becoming an extra damage source.

### Particles, masks and colors

Particle origins follow the animated surface, including a radius-30 ring growing
over 100 ticks. New omitted spread/speed/offset values keep that surface without
drift; explicit older values remain meaningful. Count 0 disables the overlay.
Six deterministic billboard styles remain, alongside the searchable Native world
particle catalog and its type-dependent options. Native providers use bounded
owned pools; these controls add no collision/bouncing.

Emission supports continuous, rate and burst with start/stop timing. Motion adds
drag, local acceleration, speed variation, rotation/spin and brightness. Lifetime
adds variation, end size and fades. Attachment can Follow or Release; **Lead / lag**
samples ahead/behind the shape animation, **Travel along shape** moves across its
surface/path, and path-end policy can loop, reverse or stop. These do not change
the server damage clock or make a native provider gameplay-authoritative.

Horizontal position/direction spread and vertical spread are independent.
**Match horizontal** (the negative sentinel) retains the original distribution;
zero vertical direction spread makes a flat fan. Explosion particles separately
choose Center, Surface or Inside births; Surface uses the animated explosion
size at emission time.

Shape, travel-particle and explosion colors are independent. Color presets can
be replaced by custom colors/gradients. A particle palette holds up to **10 colors**
with single/mixed/cycled/per-burst choices; gradients/fades still multiply it.
Native providers keep their supported color behavior. Materials change surface
appearance, not damage type. Fixed/mixed/per-burst masks use registered validated
textures; importing a move can include supported custom image dependencies.

### Scale-aware mouth emission in build.14

Mouth height and forward offset are authored for a normal-size boss. Build.14
captures native boss scale once per cast, scales **only those two offsets**, and
keeps height world-up even with pitched aim. Particle size/speed, reach and other
dimensions stay authored. Existing moves need no recreation. A scale change is
picked up by the next cast; this is not live animation-bone tracking. The preview
actor is still normal size, so use an actual scaled encounter to judge placement.

### Delivered checks and limits

Build.14's build/basic source and exact-jar checks passed, including scaled-mouth
geometry, client frame contracts, catalog startup and actual four-addon
registration/freeze plus move save/reopen/export/import. The four addons expose
**54 current scalar settings**. The publisher records development browser/native
position parity and hosted capture checks. Those aren't fresh rendered gameplay,
real-owner login, multiplayer or performance acceptance. Hands-on development
playtests don't certify every platform, pack or fight.

Keep the full/companion build and addon set matched. The dev site admits builds
12/13/14; a compatible website doesn't install jars. Existing stable 0.2.2 and
beta 0.3.0 guidance stays separate. Windows/NVIDIA/Iris/shader behavior, human
listening, hosted-owner edits and performance require their own results.

</details>
