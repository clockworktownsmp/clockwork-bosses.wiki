# In-game editor

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current native workflow

Making a new boss? Start in [the creation wizard](Creating-a-Boss). For an
existing boss, open the full template editor. In the wizard, use **Reset to default**
to start one settings page over, then **Open template editor** after Create
to keep editing. The attack-animation picker has moved out of the wizard;
use the full editor for that choice.

The common library now has [vertical navigation and revised toolbars](Libraries-and-Assets#current-native-library-layout).
Animation object bars can [hide/fade surfaces](Animation-Visibility-and-Opacity).
Particle fields offer [Ground collision and Randomness](Particle-Randomness-and-Ground-Collision).
Secondary shapes now validate only their declared shape settings, retaining
existing opaque data instead of injecting move-wide defaults. Move-wide sound,
animation, boss movement and target cues stay on the main timeline.

These are native beta.17 build.5 instructions. The verified dev website now
admits this exact core; beta/stable hosts keep their separate declarations.
See [Workshop](Workshop) for browser-draft scope and the exact development
connection steps. Older dated sections retain their useful versioned reference.

## Staged beta: saved-model animations and boss projects

Start in **Templates** or **Presets**. Both use the shared library browser
in this beta. **New** opens a detached draft so you can work on it before
creating the saved entry. Once the move catalog is ready, choose **Save**. See [templates and presets](Templates-and-Presets#templates-and-presets-library-in-build7).

Open **Attack animations…** to choose a saved clip for **Move start**, **Melee
swing** or **Sonic charge** at the boss, phase or move level. Use **Apply** to
return those choices to the parent draft, then save the boss to keep them.
See [attack animation bindings](Saved-Models-and-Animations#attack-animation-bindings).

In **Libraries → Animations**, choose **New → Animation for saved model…**,
select a saved Warden setup or imported GLB and choose **Animate model**.
Warden setups retain native bones and a private prop preview snapshot; imported
GLBs retain their model-bound rig. **Apply animation** and the later library
save are separate operations. Follow [the saved-model guide](Saved-Models-and-Animations).

For a saved boss, the left index's **Boss project** separates conversion,
portable export and import. Save pending edits first. The picker also has
**Import boss project…**, followed by inspection, a new boss name and
**Confirm import**. See [the project guide](Portable-Boss-Projects).
Use matching JARs and review the saved encounter before opening it to players.

## Visual emergence in build.7

Want the boss to rise out of the ground or step through a portal? Open its
**Emergence** editor and choose a preset as your starting point. Adjust
**Boss arrival**, shapes and particles, then **Apply** and **Save**. Reload
the saved settings if the boss is already loaded. Cancel leaves the parent
draft as it was.

| Preset | Starting effect |
| --- | --- |
| **Rise from ground** | Rise from below with a ground ring and dust. |
| **Sky drop** | Descend from 30 blocks above and grow to full size. |
| **Fade in** | Appear in place with a particle shimmer. |
| **Portal arrival** | Move through a vertical clipping plane, with a portal surface on its own shape track. |

**Boss arrival** controls the displayed root offset, scale, opacity, easing
and portal clipping. The offset uses boss-local X right, Y up and Z forward.
The animation finishes at the encounter position, at the boss's configured
size and full opacity. **Emergence duration** is 1–1,200 ticks and gates when
the encounter can attack. The shapes and particles are visual and the model's
arrival motion stays around the fixed encounter origin.

## Current controls and preview

Open sections as you need them; they start collapsed to keep the editor
manageable. To try a starting shape, look for **Start
from preset** under **Add shape**. The first opening at effective GUI scale
3× or above suggests 2× or lower. Resize or scroll the dock to reach controls
that do not fit at the current scale.

Short option lists cycle forward on left-click and backward on right-click.
Five or more options open an anchored dropdown. Fields and axis controls use
the displayed units. At normal tick speed, 20 ticks are one second.

Attack scrubbing samples fractional times between ticks, making prop and
shape motion easier to inspect. The **Path** heading remains available after
movement finishes. Scrubbing, camera changes and preview speed are authoring
tools; use the actual encounter to verify accepted damage and timing.

Use **Apply** to return an edit to its parent draft, **Save** to write the
selected boss or library item, and **Reload saved** to apply saved settings
to loaded bosses. Check what else uses a shared move or animation before
saving a change that several templates will pick up.

## Shapes, particles and emitters

Create a scripted move, then add a shape or choose a shape preset. Each shape
has its own size, motion, appearance, layers and particle sources. Main-shape
controls also own the shared move cues. Secondary shape editors offer a
**Move controls & shared cues…** shortcut back to that shared context.

New custom moves, blank shapes and added emitters start with **Native
Minecraft dust**. Native particle providers are visual-only. Explicitly select
a supported deterministic particle style if your design uses particle contact
damage, and keep the shape's damage policy separate.

Want sparks following the shape and another burst ahead of it? A shape has
a main emitter and up to four additional sources. Use **Add
source**, **Duplicate** or **Remove**, and check which source you've selected
before editing. Each source can inherit the shape, follow it, or use its own
point/shape and path. Emission windows, lifetime, speed, gravity, color and
texture each control a different part of the effect.

If it's hard to tell what a particle setting changed, use **Preview this source alone**.
That holds the source still while you adjust its appearance and emission.
Go back to the full preview afterward to check motion and timing together. Native types use their own supported provider options. Custom
sprite sheets and deterministic textures have their own validation.

Keep the limits in mind as you add sources: 256 particles per source and
1,024 live damaging particles across the whole move's overlapping shapes/sources.
Measure your encounter too; staying within those counts doesn't tell you its performance.

## Build.23 library selection and navigation

For a custom Warden texture using Library storage, **Library…** beside the
skin filename opens the named Skins browser. Choose a compatible independent
skin and **Use skin**, then save the boss. A resumed draft gets fresh library
catalogs while retaining unsaved fields and its conflict revision. Follow
[the skin walkthrough](Skins-and-Face-Controls#choose-a-library-skin-in-native-build23).

Moves and Warden animations use the common asset editor. A nested animation
Apply returns to that asset draft; the parent **Save** persists the item and
refreshes the catalog. The obsolete intermediary browsers were removed.
Check Escape, Cancel and save/reopen on your exact client build.

The [beta web preview](Previewing-Models-and-Effects) and its shared-library
Save confirmations are a separate surface; don't infer its final button
layout or acceptance from these native controls.

<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Development particle sources: beta.10 build.1

In a Scripted Attack, open **Particles** and select an emission source. Each
shape has a main source plus up to four more. **Add source**, **Duplicate** and
**Remove** manage them; the main source can be disabled instead of removed.
The controls below the selector edit only that source.

- **Emit from**: inherit the move's source, follow its shape, use an independent
  point, or emit from an independent invisible shape. Independent sources can
  have their own local movement paths.
- **Emission timing**: use shared particle cues or an independent window. Window
  bars appear on the timeline; drag the bar to move it or its end to resize it.
  Existing particles finish their lifetime after emission ends.
- **Particle texture**: use a static mask, one of the animated Swirl/Flame/Smoke/
  Spark choices, or an imported PNG sprite sheet. Sprite animation supports loop,
  once, ping-pong and lifetime playback with frame-rate/random-start controls.
- **Preview this source alone**: hold the source still and hide the boss and
  attack shape. Particle speed, gravity, appearance and animation remain active.
  Return to the full preview to check the complete attack and source path.
- **Preview speed**: 0.25×–4×, with pause and scrubbing. This changes playback
  only; it never changes the attack's saved timing.

The Crescent cleave preset emits sparks throughout its moving swing. Saved
moves retain their existing settings until edited. Each source is limited to
256 particles; the whole move remains limited to 1,024 live damaging particles
across all overlapping shapes/sources. Decorative and native sources use
**Use particle contact damage: False**. Native particles remain visual-only.

Use matching beta.10 full/companion jars. This development stage has basic
headless checks, including source edits, save/reopen, Cancel isolation and
timeline input. Those checks do not establish graphical or performance
acceptance. The separate Workshop frontend is not updated by these jars.

## Development preset polish: beta.8 build.5

Scripted Moves now includes **Scatter Shot** (formerly Delayed particle spray),
a growing cone breath, a sweeping Crescent cleave, a layered ice wall and a
layered chest beam. Directed presets aim at a player by default; the arcane aura
remains centered on the boss and maps its seal over the dome's crown.

Use **Shape & placement → Swing across sweep** for a fan/ring strike's angle,
timing, direction and acceleration. The full warning remains still until the
swing starts. **Emission origin** offers Surface, Mouth and Chest; attached
heights scale with the boss. Layer controls remain editable, including the ice
wall's dark cracks and the beam's independently flowing patterns.

New defaults apply when creating or replacing a preset. Saved moves stay as
authored. These changes have basic automated geometry, trajectory, saved-data,
editor-controller and packaging checks; graphical playtesting is separate.
No performance claim or Workshop deployment is implied. See
[Moves and sequences](Moves-and-Sequences#start-from-a-shape-preset).

## Development move browser: beta.8 build.4

**Moves → New move → Scripted Moves** contains the attack presets formerly
found only on the Scripted Attack wizard's first page. Select one to preview it,
then **Create selected move** opens its customization steps. Built-in and Addons
remain separate; phase move selection also offers Saved moves.

The chooser and saved Moves page have a compact animated 3D preview. Drag to
rotate and scroll to zoom; Pause, Restart and Reset view are available without
the full timeline. These previews are silent. Opening the move editor restores
its timeline, sound and complete editing controls. Browsing never starts an
attack or saves a document. See [Moves and sequences](Moves-and-Sequences).

This change is checked with basic headless controller, preset and packaging
tests. Visual playtesting and broader testing are separate; the Workshop site
is not changed by installing these jars.

## Earlier development editor: build.14

For **0.3.1-beta.2+build.14**, open an active template with
`/boss template edit <template>`. The left index's **Moves** page creates and edits
the shared library. A phase's **Move sequence → + Add move** uses one searchable
chooser for Saved, Built-in and Addons actions. Pick a row, then **Use selected
move**; browsing doesn't change the boss draft.

For an Effect move, **Build move with questions** starts the wizard;
**Edit / preview shared move** exposes full controls. Apply edits the parent
draft, **Save shared move** writes the library, and the boss's **Save** writes
the template and boss-specific patches. **Reload saved** applies saved settings
to loaded encounters. See [shared versus boss versus per-use changes](Moves-and-Sequences#shared-boss-specific-and-this-use-settings).

The wizard's basic questions and expandable Advanced groups, seconds/ticks,
timeline scrub/drag/resize, independent cues and target rehearsal all describe
the same server settings. Preview targets are local examples; collision, damage,
native AI and actual scaled-mouth placement require a real encounter. Start with
[the fireball walkthrough](Making-a-Tracking-Fireball) or [the advanced Effect reference](Effects-API#build14-particle-movement-and-editor-reference).
Earlier version-specific editor sections below retain their historical scope.

## Unreleased beta.12: large encounters

Use the matching current beta.12 server and either the full or companion client.
Template files now allow 4 MiB UTF-8, including generated comments. Expanded
native forms allow 896 KiB and the validator allows 65,536 nodes, raised from
4,096. Nesting, phase-count and scalar Save guards remain in place. One Save
patch is at most 24,000 UTF-8 bytes/512 fields; save edits in batches if requested.

A native Linux integrated Minecraft test opened a preset and active template
with 16 phases and 16 subphases each, edited all 256 subphases, saved in two
batches, closed and reopened from disk. Windows, remote multiplayer, combat,
audio and hosted Workshop owner acceptance were not covered by that check.
The jars are private test builds; released 0.2.2 and installed files retain their
existing behavior. These changes do not deploy the separate Workshop website.

You can edit your fight settings right in Minecraft. Open the server's templates or presets in the editor and adjust them there, without opening a JSON file.

```text
/boss template edit
/boss template edit my_boss
/boss template edit preset 2_players
```

The first command opens a picker with **Templates** and **Presets** tabs. The other commands open a specific file directly.

Stable 0.2.0 and beta.6 support [delegated editing permissions](Permissions-and-LuckPerms).
`clockwork_bosses.command.template.edit` allows active templates;
`clockwork_bosses.command.preset.edit` allows reusable presets. Either opens the
picker, which lists only the kinds you can edit. **Reload saved** separately needs
`clockwork_bosses.command.reload`. Released 0.1 retains its operator-only checks.

## Development source: compact workshop layout

The editor uses the workshop's brown panels, copper accents, brass headings and cream text, with Minecraft's normal text size. Compact headers, controls and list rows leave more room for your settings. Wider forms put compatible number/option fields side by side, while filenames and structured values keep the full width. Narrow layouts stack labels and the model to leave room for skin/face controls. Coordinate fields sit together when there's enough space.

Save, Reload and Cancel stay at the bottom. Click **?** to expand the field/page help. With help collapsed, you still have the short footer, tooltips and Darkness explanations beside their fields. Phase/reward dragging and scrolling use the same compact row sizes.

The compact layout is included in stable 0.2.0. The later beta.6 checkpoint passed automated loot and face-editor checks at three representative sizes, including a rendered detached Warden preview. These checks do not replace a real multiplayer editor session or your own GUI-scale check.

## Save and reload

| Button | Result |
| --- | --- |
| **Save** | Validates and writes the selected server-owned file. Running encounters do not change yet. |
| **Reload saved** | Runs the saved-template reload and applies it to all loaded bosses. Unsaved draft edits are not included. |
| **Cancel / Close** | Warns before discarding unsaved changes. |

The usual loop is **edit → Save → Reload saved → test**. If you're editing a preset, those changes only apply to templates you copy from it later. Reloading won't copy the preset's new settings into templates you've already made.

## Find the setting

The left index groups:

- Base settings, including Attacks, Targeting, and Warden effects
- Skin preview / eyes
- Spawn
- Sounds, including music, voice lines, and phase sound overrides
- Dormant darkness
- Activation
- Arena / boss bar
- Arena effects, including buffs, fight health, and the reusable potion
- Loot
- Manage phases and the configured phase pages

Scroll the left index to find more sections, and scroll the form to find more fields. Manage phases starts collapsed; expand it to show its child phase pages. Entering a page folds its nested sections. Narrow GUI layouts stack labels above inputs.

Numeric fields show inclusive limits. Hover over a field or focus it to read the same explanation used in generated comments. The GUI displays target switch chance as **0–100%**; the file stores **0–1**.

## Choose shared music in 0.2.2

Use matching 0.2.2 client/server jars. Open **Sounds → Music**, choose **Source: Library**, and select `boss1.ogg`, `boss2.ogg` or another available shared filename. Enable music, **Save**, then **Reload saved** for loaded bosses. Choose **Template** to keep using the selected template's own `sounds/` folder.

If your selected file goes missing, the dropdown keeps its name so you can see what needs fixing. It won't pick a replacement song for you. The file help shows the shared folder even if the general section footer still mentions template sounds. You can select existing library files here; use the owner-only [Workshop Music Library](Sounds-and-Music#shared-music-library-022) to upload, replace or delete them.

The matching 0.2.2 editor keeps `_documentation` out of editable settings; it's information passed to the editor. If you see a raw Documentation section on an older client, check its installed jar and restart after replacing it. Reloading a template can't update the client code.

## Overrides and mode switches

Choose **Base / inherit** to store `null` for an override and use the inherited setting. An empty event sound filename turns that event sound off. Unknown structured settings stay in the file.

Mode-specific controls appear only when relevant:

- Box arenas show min/max coordinates; radius arenas show radius.
- Activation shows area corners, a radius, or redstone block coordinates.
- Recovery subphases hide combat controls but retain their values if you switch back to Attack.
- Optional coordinates do not become active just because you open the page or save something else.

## Reorder phases and subphases

Use the drag handle, or the Up/Down buttons for a keyboard-friendly route. While dragging, use the wheel or move near the list edge to reach other rows. Escape or dropping outside the list cancels the move.

You can try a new order in your local draft before you Save. After reordering health phases, check their descending cutoffs. See [Phases and subphases](Phases-and-Subphases).

## Safe saves

- Operational requests require authorization and a server-issued session token. Stable 0.2.0 and beta.6 check the relevant edit/reload node, with game-master fallback. Closing your own session remains possible after revocation.
- Sessions expire after 30 minutes and clear on disconnect.
- Revision checks reject stale edits if another admin or a hosting panel changed the file.
- One rolling `template.json.gui-backup` retains the previous file.
- The server acknowledges a save only after writing and rereading its file.
- Invalid edits aren't saved. Version 0.1 checks numeric size, precision, and exponents before arithmetic, and uses exact decimal comparisons for editor limits.

If the editor says your save is stale, somebody or something changed the file after you opened it. Reopen it and compare the newer settings before trying again. If a preview fails, check the client log for the warning from that refresh.

Use [Skins and face controls](Skins-and-Face-Controls) for the model preview and [Loot](Loot) for the item picker.

## Development source: shared definitions

The later schema foundation uses the same core field labels, help, types and
validation limits as this editor. Addon declarations also feed the schema export.
The automatically managed `format_version` is hidden from editable fields.
For a registered action, **Action default** writes null and uses that setting's
declared default. It does not copy a parent's `action_settings`. Base/parent
inheritance for ordinary phase/combat overrides retains its existing meaning.

Shared definitions are included in stable 0.2.0 and beta.6. The old optional-client test jar is historical and must not be used to infer current support. See
[Templates and presets](Templates-and-Presets#development-source-format-and-schema).

## Development source: shared control visibility

Action and geometry controls now use one shared visibility rule with the
exported schema. Legacy attack children expose their attack budget; recovery
children expose duration. Registered actions use their own Action settings.
Melee-only actions hide Sonic overrides, and Sonic-only actions hide melee.
Recovery/roar/burrow hide unused combat overrides. Hidden values remain stored
so switching back does not lose them. The core roar's filename control and saves
apply the same lowercase OGG rules as other sounds. These definitions are included in stable 0.2.0 and beta.6; real addon-specific editor interactions still need their own playtest.

## Experimental addon controls

With stable 0.2.0 or a matching beta core, installed action addons appear in the subphase Type dropdown alongside core actions. Their declared fields appear under **Action settings**. The server supplies labels, help, defaults, choices and ranges; clients generate ordinary number fields, boolean choices and text/dropdown controls from those descriptions.

The server sends descriptions of the settings, not Java code for the client to run. That means an addon using native visuals can provide these controls from the server without players installing the addon. New assets, renderers, entities, or custom networking may still need a client installation.

Changing Type resets `action_settings` to the selected action's defaults. Other stored native combat overrides remain preserved; controls irrelevant to the action are hidden. Missing/null declared scalar settings use their registered defaults. Unknown settings remain preserved without becoming arbitrary editable/executable fields.

The server checks saves against its own action catalog, so missing action IDs and invalid settings fail validation. Installing an addon needs a restart; Reload saved can't load new Java classes. [The lightning walkthrough](Lightning-Addon-Walkthrough) shows the process with an example. Server-only editor interaction and runtime behavior still need in-game verification.

**Build.14 development:** particle surface/native controls are now in the
delivered test pair and matching dev Workshop. The previous source-only note is
superseded within the recorded checks' scope. Use the current guide above and
[Effect field reference](Effects-API#build14-particle-movement-and-editor-reference),
with matching server/client builds. The API remains experimental revision 1;
authoring checks aren't fresh rendered gameplay or hosted-owner acceptance.

## Development source: pupil controls

**Skin preview / eyes → Pupils** now has visibility, independent X/Y size,
left/right offsets and a Both/Left/Right positioning cross pad. Reset restores
automatic placement; -1 follows the inner/bottom edge of the owning eye. Scale
1 gives a one-pixel pupil. Pupils move with their eyes and clip to fit them.
The website exposes the same settings and previews; imported omissions remain
unchanged. See [Skins and face controls](Skins-and-Face-Controls#development-source-pupil-controls).

Pupil controls are included in stable 0.2.0 and beta.6. The separate Workshop uses the connected server schema to expose supported fields. The beta.6 checkpoint includes native face/editor checks; real multiplayer visual checks remain pending.

## Local beta.6: eyebrow expressions

Under **Glowing eyebrows**, choose Angry, Neutral, Curious or Sad and adjust each rotation from −45° to 45°. Enable **Encounter expressions** to assign poses for melee, sonic boom, roar, getting hit and changing target.

Use **Preview expression/pose** to see what a pose looks like. It's a still preview, so it won't trigger encounter events, and the pose/sample selectors aren't saved to your template. Save the actual rules, use Reload saved, then test them on the boss.

A hurt pose takes priority over an attack and restores it only while that attack is still active. [Skins and face controls](Skins-and-Face-Controls#development-source-eyebrow-expressions-and-combat-events) explains inheritance, priority, random pools and expiry. That paragraph describes the original beta.6 checkpoint. See the beta.9 preview section below for newer behavior; hosted support depends on the separate website release.

## Beta.9: preview the expression you're editing

Open an encounter-expression rule such as **Melee**, then change its shape or either brow rotation. The model follows that edited rule instead of showing an unrelated pose. Inherited rotations use the saved base angles; the still random sample lets you inspect a random rule without waiting for a fight. You can preview a rule while event playback stays disabled.

The Load/Refresh Skin controls now sit below the 3D model in both editors. Low/high Body and Head framing was checked, including a small native GUI where the first candidate cropped the upper face. Previewing still doesn't run encounter timers or save the local pose selector.

Native/editor and local Workshop browser checks passed within [their recorded limits](Compatibility-and-Testing#local-tested-candidate-030-beta9). They don't establish Windows graphics, actual connected multiplayer or browser-button Save/Publish acceptance. Hosted beta publication is separate.

## Development source: Save validation work

Native Save builds its validation tree once, checks the current file revision directly from bounded raw bytes before writing, and builds the fresh library catalog only for the returned editor document. Conflict detection, unknown addon values, backup handling, and shared-music dependency checks are retained. This local source optimization is not published.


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


## Beta.12 candidate: shared sound selection

In **Sounds**, event/phase-change and random voice controls can select Template
or Library. Common subphase **Voice line** and explicit Roar **Action settings**
also expose a source selector. Library filenames come from the server catalog;
unavailable current filenames remain visible so they can be corrected. Phase
source and filename inherit independently through Base/Parent controls.

Random hit voices use a per-boss list: **Add** picks clips; the comma-separated
input also supports removing/reordering filenames. Library empty is silent;
Template empty retains the old voice-folder scan. An upload does not enroll a
clip automatically. Save/reload uses the selected source without fallback.
See [sound sources and voice pools](Sounds-and-Music#beta12-candidate-shared-event-and-voice-clips).
This replacement full/client pair compiled; native Save/audio acceptance is pending.


## Beta.9 candidate: recovering unfinished moves

The client keeps a local recovery draft every ten seconds while creating or editing
a scripted move, and captures the current draft when a disconnect removes the
editor. It keeps wizard answers, partial number/text input, selected shapes and
staged PNGs. After reconnecting, open **Moves → Recovery drafts**, choose a draft,
review it, then Apply and Save. Restoration does not automatically write to the server.
A newer server revision still causes a normal save conflict instead of being overwritten.

The instance's `clockwork-recovery/` folder is isolated by account and server/world.
It holds at most ten drafts and 64 MiB total, with atomic replacement so a failed
write retains the previous complete snapshot. The editor reports recovery-write
errors. A successful shared-move Save removes that recovery entry; unwanted entries
can be explicitly discarded in the recovery list. Drafts from a boss-only editor
restore as a new shared move rather than silently changing an existing shared move.
A sudden process/power failure can lose changes since the last completed snapshot.

This candidate has a native recovery path; it does not add browser autosave or claim
hosted Workshop deployment. Headless recovery checks do not establish graphical
or unreliable-network gameplay acceptance.


## Cylinders and tapered columns (0.3.1-beta.9+build.2 candidate)

**Moves → Scripted Moves** includes **Searing Light** and **Whirlwind**. Searing
Light warns, then sends white/gold light down onto the selected player. Whirlwind
uses two translucent gray layers and dust circling its tapered outer wall. Both
are editable starting points, target the current eligible player, and use a
three-second warning before repeating damage. Normal damage immunity applies.

Choose **Cylinder** on the Shapes page. **Start radius** and **Length** define
the body; **Cylinder taper → Use separate end radius** exposes **End radius**.
Equal radii make a cylinder; a zero end radius makes a point. **Radius over cast**
scales both ends together. Pitch/yaw/roll rotate the geometry and its surface
emitter, without rotating the movement path. Local +Z is the cylinder's axis;
pitch +90 points it upward. Up to four independently animated surface layers
use the same tapered body, including its flat end caps.

**Movement → Above player (downward)** places a stationary column above the
selected aim point and points it straight down. Drop height and Length are
independently editable. Continuous tracking can follow the player at a bounded
**Follow speed** in blocks/second; zero retains instant tracking. It retains the
same player until an explicit target cue changes selection. Invalid or teleported
targets retain the last valid position. **Rotate around boss** remains available
for an orbiting column instead. Above-player placement ignores local offsets and
uses the surface emitter so a hidden mouth offset cannot displace it.

Particles can use **Emission surface → Sides** for cylinder walls without caps.
**Attachment → Follow**, zero Speed/Gravity, and **Travel along shape** make them
circle the column. Outward emission follows each sloping wall's normal. Changing
the shape retains saved cylinder choices but uses the other shape's surface.



## Editor recovery and preview controls (0.3.1-beta.9+build.3 candidate)

Local move recovery now takes a final snapshot when the editor connection closes,
in addition to the ten-second autosave. It retains incomplete text and wizard
answers even when preview validation fails. Cancelling a child editor keeps its
recovery draft; an unchanged parent form cannot immediately replace it with an
older copy. Reconnect with the same account, server address and game instance,
then open **Moves → Recovery drafts**. Recovery is local and still needs Apply
and Save to publish a move. A client crash can lose changes after the last
completed snapshot. Unreadable draft files remain on disk and produce an explicit
error instead of an empty-list message.

Preview requests omit declared defaults on the wire; the server restores those
defaults through its normal settings parser. This reduces large layered preset
requests without raising the existing packet limit or stripping the saved move.
Local recovery does not depend on a successful server preview request.

**Visible effect** shows the available appearance choices and explains disabled
ones. **Outlined** applies to discs and fans. **Particles only** is unavailable
while the hidden shape would deal damage: select particle damage or no damage
first. It hides the shape and its surface layers while retaining particles.
Whirlwind now honors the selected **Emission origin** instead of resetting it
to Surface. Above-player placement hides the origin and offset controls it does
not use; its column remains anchored above the target.

Opening **Texture placement & distortion** displays flat **Original / Edited**
texture tiles beside the 3D preview (under it in a narrow window). The panel stays
visible while scrolling the controls, uses the selected surface/layer or explosion
texture, and follows preview play/pause/scrubbing. It shares the native texture
cache and UV transforms for zoom, rotation, offsets, waviness, twist, slant,
fish-eye and repeat/clamp. The flat tile isolates texture editing; the 3D preview
shows geometric mapping, lighting, layer feathering and cast visibility.

The inspector uses a bounded native Minecraft GUI mesh and existing textures.
Its state belongs to the editor; it adds no server tick work, entities, uploads
or background timers. Recovery remains local; only Apply/Save publish changes.
This candidate is covered by basic headless checks; graphical and unreliable-
network playtesting remain separate acceptance steps.


### Elemental style gallery (0.3.1-beta.9+build.4 candidate)

**Elemental style** is a collapsible gallery of labeled texture tiles. Click the
image or its name to choose it directly; the selected tile has a copper border
and rail. **None** keeps flat colors and masks. This picker is shared by the full
settings editor and wizard, including each surface layer and explosion appearance.
Changing the style preserves masks, colors, gradients and distortion. An imported
PNG remains selected until the image controls switch back to the elemental image.

The editor owns the native button widgets. Thumbnails load only when their tiles
are visible and reuse the existing bounded texture cache and disconnect cleanup.
Style selection uses the existing preview update; no server code or tick work is added. Basic headless interaction and
save/reopen checks cover the picker; in-game visual acceptance remains separate.

</details>
