# Moves and move sequences

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current native authoring

Choose Moves from the library's left rail, then use the action rows above
the browser. In the move workbench, **Apply** puts your changes in the parent
asset draft. The parent's **Save** writes the shared move. Before saving,
decide whether you want a shared change or just this boss's customization.

Additional shapes now validate only their declared local settings, preserving
opaque existing shape data. Animation/sound/boss-motion/target cues remain
move-wide. Use [object appearance](Animation-Visibility-and-Opacity) and
[particle controls](Particle-Randomness-and-Ground-Collision) for the newer
native settings. The older web customization section keeps its checkpoint
scope; current dev admission and browser limits are recorded in [Workshop](Workshop).

## Staged beta: shared animations and portable dependencies

To animate a Warden, open **Animations → New → Animation for saved model…**.
You'll see the saved setup's props while you work. Apply the animation draft,
save the shared clip, then pick it in the move's animation chooser with
**Use animation**. Duplicate it first if you need an independent copy; changing
a shared clip affects linked moves on reload. Save the model, clip, move and
boss separately as needed.

Use [saved models and animations](Saved-Models-and-Animations) for rig boundaries.
A [portable boss project](Portable-Boss-Projects) snapshots the saved boss's
linked dependencies and imports copies; ordinary Save and a JSON-only template
copy do not. Live model/trail/anchor acceptance remains unfinished.

In build.2, a sparse sequence sound override with only a replacement filename
inherits the original sequence entry's library source. Set `source: null`
to reset the source to its default. Portable project export includes the
selected media, and independent import remaps it to the new copy.

## Attack animations on shared sequence entries

Select an active shared-sequence entry and open **Attack animations…** to
choose its Move start, Melee swing and Sonic charge clips. Save the shared
sequence to update those shared choices after reload. Want the change only
on this boss? Use **Customize for this boss** to keep a sparse override there.
It follows the entry's stable ID even if you reorder the sequence.

The runtime applies that patch to the shared entry before resolving its
bindings against the boss and phase. A standalone shared sequence can choose
a rig before assignment. Save and runtime compilation check the assigned
boss model and animation compatibility. Portable boss copies include
independent animation dependencies. See [attack animation bindings](Saved-Models-and-Animations#attack-animation-bindings).

## Create and assign a move in this beta

Let's make the move once, then reuse it. Open **Moves → New** and choose
**Scripted Moves** for a scripted attack, or Built-in/Addons for an installed
action. Pick a shape preset to start, edit it, apply the draft and save the
reusable move. To build onto an existing move, use **Start from preset**
under **Add shape**.

In the boss's **Phase moves** page, add a saved move or sequence and save the
boss. Sequential actions run in order. Passive actions have their own phase
scope and supported controls. Boss movement, shared sound/animation cues and
target cues belong to the primary move context.

Decide how far the change should reach before you save. A shared edit can
affect every linked boss on reload. **Customize for this
boss** stores a sparse patch on this template, while a supported per-use
option affects the selected entry. Duplicate the move or sequence when you
want a new independent shared asset.

For a travelling fireball, use [the worked tutorial](Making-a-Tracking-Fireball).
For an equipped weapon or thrown prop, use
[models, animation and controlled props](Saved-Models-and-Animations).

## Customize a linked sequence in the local web candidate

Let's change this boss's version of a saved sequence while leaving the shared
one alone.

1. Select the linked sequence entry. **Link saved sequence** or **Replace with
   another sequence…** chooses the shared sequence reference.
2. Choose **Customize for this boss**. Edit an entry's effective settings in
   the private customization draft.
3. Choose Inherit wherever you want to keep following the shared/base choice.
   Apply each child settings edit back to the sequence draft when you're ready.
4. Choose **Apply to boss draft**. This writes sparse settings patches under
   the sequence and entry's stable IDs, without flattening the sequence or
   saving a shared file. **Cancel** writes nothing.
5. Save the boss draft through its normal workflow, then publish/reload only
   when that test workflow calls for it.

This customization follows the sequence on **every use of that sequence in
this boss**. It isn't a change to just one list position. Reordering shared
entries keeps their stable identity. A changed shared revision, link, owner
or parent draft rejects a stale Apply; a transient revision lookup can be
retried without re-editing everything.

**Reset boss customization** removes only this sequence's private patch from
the boss draft. Changing sequence structure belongs in an independent copy
or the shared editor. **Edit shared sequence (all bosses)** opens the latter:
its separately confirmed **Save shared asset** can affect all linked bosses
on reload. Make that scope choice before saving.

These controls are in the published beta builder, with source/CPU,
simulated-DOM, native-fixture and relay evidence. They have not had an
authenticated browser owner save/reopen round trip. [Testing](Compatibility-and-Testing)
keeps that boundary separate from the bounded default-Warden browser smoke.

<details>
<summary>Earlier version reference and checkpoint notes</summary>

This guide is for **development 0.3.1-beta.8+build.5**. Use the matching full
server jar and one matching full or companion jar on each modded client. These
controls are separate from released 0.2.2 and the 0.3.0 beta baseline.

A move is an attack or action you can reuse. A phase's **Phase moves** page says
which moves this boss runs in sequence or passively. Make a fireball once, then use it
in several encounters without rebuilding it each time.

## Start from a shape preset

Open **Moves → New move → Scripted Moves** to browse the attack presets.
Built-in actions and Addons have their own tabs; Saved moves remain available
when choosing a move for a phase. Search filters the selected category.

Click a preset to watch its animated 3D preview, then **Create selected move**
to open its Shapes/customization step. **Start from scratch** is in the same tab.
The Moves library also previews the actual settings of the saved move you select.
Drag to rotate, use the mouse wheel to zoom, or Pause, Restart and Reset view.
These small previews are silent and omit the editing timeline. Actions without
a declared visual preview show an explanation instead of a fabricated attack.

Browsing does not run attacks or save changes. Apply updates a draft; **Save
shared move** writes the library. Leaving a phase's preset editor with Cancel
keeps the previous phase entry. Preview resources close when you leave the screen.

Inside an existing Scripted Attack, **Start from preset** still changes the
selected shape. Its Pattern page previews choices before **Next** opens the
controls. The preset library covers all nine shapes:

| Preset | Shape and behavior |
| --- | --- |
| Ground slam / ground burst | Disc warning; ground burst erupts into a dome after three seconds |
| Arcane dome aura | Blue-purple dome follows the boss; damage repeats every 10 ticks inside |
| Cone breath | Roar, then a player-aimed flame cone grows outward from the scaled mouth; particles deal damage |
| Rising geyser | Locks to a player's feet, warns for three seconds, then a narrow damaging cone rises upward |
| Crescent cleave | A stationary fan warning centered on the target; a narrow strike swings across it |
| Advancing ice wall | Solid pale ice with dark crack layers advances after its warning |
| Arcane sigil spray | Flat sprite seal releases damaging sparks |
| Expanding ring | Moving ring edge and attached particles |
| Charged beam | Player-aimed chest beam with a bright core, turbulence and two flowing outer layers |
| Scatter Shot | Coal-red cone warns the range, then fast, straight particles deal the damage |
| Travelling elemental sphere / Meteor | Sphere travels toward a player, or falls straight down from above them, then detonates |

Ground burst and geyser use the selected player's feet **at cast start** by
default, leaving time to escape. Target and tracking remain editable. Aura uses
a 10-second cycle; set its phase entry to **Passive (whole phase)** to keep it
running alongside the boss's other moves. Damage preserves Minecraft's normal
immunity. The ground-burst explosion hits once per player and does not break
terrain; its surface particles are decorative. Presets create ordinary editable
settings, and selecting one never rewrites previously saved moves.

The directed presets select the boss's **Current target** by default. Their
direction or impact location locks when the cast starts; select another targeting
rule or continuous tracking in Movement when wanted. Cone breath, Charged beam,
Scatter Shot, Travelling elemental sphere, Meteor, Crescent cleave, Advancing ice
wall and Arcane sigil spray have this default. Boss-centered area presets stay
centered on the boss.

**Swing across sweep**, under Shape & placement, controls a fan or ring's moving
strike angle, start, duration, direction and acceleration. Match its timing to
the damage cues. The warning shows the full area; the strike's visible geometry
and hit area then sweep together. Crescent cleave starts with this enabled and
static masks. Disable it to keep the full shape throughout the hit.

Mouth and Chest emission origins scale with the boss. Breath grows in height
and radius after its roar, reaching full size as the first fire travels outward.
Scatter Shot uses a single burst, zero gravity and drag, and a warning cone sized
from shot speed and lifetime. Its warning disappears when the shot fires; only
particles damage players. Its stable preset ID remains `spray`.

Boxes now support up to five cosmetic layers on one unchanged hitbox. The ice
wall uses a fully opaque ice core plus a dark crack mask. Dome layers offer
**Cap** texture layout: a complete circular seal centered on the crown instead
of stretching that image across a longitude/latitude wrap. The aura uses this
layout with slow rotation. These visual layers add no server entities or timers;
the existing effect scope owns their lifetime. Matching clients advertise support
for the new geometry; older clients use the existing fallback instead of being
sent definitions they cannot interpret.

These are native editor defaults. Basic automated geometry, timing, saved-data
and editor-controller checks are separate from in-game visual acceptance.

## Passive moves for a whole phase

Open **Manage phases → Phase moves**, choose a move, and set **Run mode** to
**Passive (whole phase)**. It starts with the phase, repeats its own timeline,
and runs alongside the normal attacks until that phase ends. This setting is
only for this use; it does not change the shared move or its other uses.

For an electric hazard in phase 3, add a Scripted Attack containing a sphere,
choose **Rotate around boss** for its movement, give it an electric appearance,
and mark that phase entry Passive. Travel time controls the orbit speed. Its
move duration controls when the full timeline repeats; use matching travel and
move durations for one complete orbit per cycle.

Up to four passive moves fit within each phase's sixteen entries. Passives are
excluded from sequence ordering and random shuffle. If there are no sequence
moves, the boss uses the phase's normal native combat alongside the passives.
Scripted Attacks, Summon and independent addons support passive use. Native
Combat, Recovery, Roar and Burrow need the normal sequence.

Passive effects keep their own shape movement, targeting, sounds, particles,
damage and knockback. Boss movement and animation cues belong to the normal
attack and are ignored in passive effects. Passive hits do not switch the
normal attack target. Phase changes, reloads and the end of a fight stop all
passives and clean up their resources. A failed passive stays stopped until
the next phase or reload. No performance acceptance is claimed for this build.

## Overlapping shapes in one attack

In a **Scripted Attack**, open **Shapes** to add up to five shapes total. Select
a shape's name or its timeline bar to edit its geometry, position, movement,
easing, colors, particles, damage and knockback. The preview shows every active
shape together. Duplicate copies the selected shape; Remove keeps the others.

The wizard's **Pattern** page chooses the basic move to start from. Its **Shapes**
page contains shape selection and adding, duplicating or removing shapes.
**Start from preset**, inside the selected shape's controls, replaces that shape's
setup while preserving the others. Switching shapes keeps their current settings.

Choose **Rotate around boss** under Movement to orbit the moving Warden. Set
Orbit radius, signed turns (negative reverses direction), Travel time and easing.
Offset Y controls height; End Y adds vertical travel. This mode owns its
boss-centered placement, so player aim, horizontal offsets and mouth emission
are hidden until you choose another path. The older **Orbit** keeps its behavior.

Curve controls include a live graph of the actual values and transition. The
selected movement path appears in the 3D view and can be hidden with **Movement
path**. This guide is a preview; live collisions can stop movement sooner.

Beam and ring layers use small ordered spacing: the first is on the base effect,
and later layers are 0.03 blocks farther out/up per layer. **Layer offset** adjusts
each layer independently. Electric and other elemental beam surfaces respond to
Surface turbulence. These cosmetic changes do not enlarge the damage area.

Drag a shape bar to change its start, or drag its right edge to change its
active window. In a small window, choose **Timeline** and scroll over the track
names (or use its up/down arrows) to reach more tracks. The plot's mouse wheel
still zooms time; **3D view** restores the scene and camera controls.
The shape's cues use local time starting at its launch. A zero
**Shape window** includes its full cues and particle tails. A positive window
stops it at that point; use the existing movement/animation duration controls
to change animation speed. Surface layers are still cosmetic layers on one
shape, whereas an added shape has its own hit area and particles.

Boss movement, sound, animation and target-change cues belong on **Main shape**
and use the shared move clock. Added shapes share the chosen player by default;
disable **Use move target** to give one its own selection rule. Already launched
projectiles keep their target, while shared target cues update stationary aimed
shapes and future launches. Ordinary Minecraft damage immunity remains intact.

Apply, save, export and boss-specific customization preserve all shapes. Stopping
the move stops every shape and prevents pending launches. Overlapping shapes
share a 1,024 damaging-particle limit and the client graphics budget. This is
development functionality; it is separate from the public 0.2.2 wiki and has
not received performance acceptance.

## Create and save a move

1. Open `/boss template edit <template>` and choose **Moves** in the left index.
2. Choose **New move**. The chooser filters **Built-in** and **Addons** actions;
   search by name or addon. Pick **Scripted Attack** and **Create selected move** for a
   custom visual/damaging attack. Installed addons and ordinary Combat, Recovery,
   Roar, Burrow or Summon actions use the same flow.
3. Give it a **Name**. **Advanced: move ID** exposes its stable link ID before
   the first save. IDs use 1–48 lowercase letters/numbers/underscores/hyphens and
   start with a letter or number. Renaming the display name doesn't break links.
4. **Build move with questions** opens the attack wizard for a Scripted Attack.
   **Edit / preview shared move** opens its full controls. Other actions use
   **Edit shared move settings** and their own declared fields.
5. Use **Apply to move**, then **Save shared move**. Apply changes the open draft;
   it doesn't save the shared library. A new move can't be used until saved.

Start with [a tracking fireball](Making-a-Tracking-Fireball) if you want a complete
worked example. The built-in Effect needs no external addon.

## Add it to a phase

Open **Phase moves**, choose **+ Add move**, then select from
**Saved**, **Built-in** or **Addons** in **Choose a move**. Click **Use selected
move**. Merely browsing or cancelling doesn't change the boss draft.

Saved entries link to the library. Built-in/addon entries keep settings directly
on that sequence entry. You can use **Save as reusable move** to explicitly turn
a direct entry into a library move. Use **Duplicate as a new move** for an
independent shared copy. A move cannot contain another move link.

Order the sequence, save the boss template and use **Reload saved** for loaded
encounters. Saving the shared move and saving the boss are separate operations.
Preset edits affect future copies; they don't update existing boss templates.

## Shared, boss-specific and this-use settings

| Where you edit | What changes |
| --- | --- |
| **Edit shared move (all bosses)** / **Save shared move** | The library move. Linked bosses inherit the changes when their saved settings reload. |
| **Customize for this boss** | A sparse override on this template, applied to every use of that move on this boss. Save the boss afterward. Other templates and the shared move are untouched. |
| This sequence entry's move options | Just this use: the supported target override and, for Effect moves, damage multiplier. |

Boss settings you haven't overridden keep inheriting later shared edits. **Inherit**
restores a field; **Reset this boss to shared defaults** clears that boss's move
patch. Objects merge, while an overridden array is one whole replacement. The
sequence entry is applied after the shared move and boss-specific patch.

An Effect's per-use damage multiplier is **0–10**, default **1**, and scales both
travel/shape damage and explosion area damage. Zero removes those damage amounts;
an explicitly enabled push-without-damage policy can still move players. Summon
supports its target override. Other actions use their own damage/target fields;
leave unsupported per-use choices at Move default / multiplier 1.

## Import, export and backups

Use **Export move** or **Export all** to save a `.cwmove` ZIP package. **Copy folder**
copies the export directory. Drag a package onto Moves, or enter its path and
choose **Import file**. Review conflicts before choosing:

- **Import as new copies** creates independent IDs.
- **Update matching IDs** replaces the matching shared moves; every linked boss
  can receive those changes after reload. It is not a boss-only customization.

Packages contain move documents and their supported custom effect-image/sound-cue
dependencies. They contain settings, not Java code. Required addon actions must
still be installed. The importer validates assets, revisions and references;
stale changes are refused and replaced documents are backed up. An in-use move
cannot be deleted. Don't bypass a conflict to overwrite someone else's edit.

The server library is `config/clockwork-bosses/custom-moves/`. Its limit is **128
moves**, **512 KiB per move**, and **8 MiB per imported/exported package**. A boss's
plain template JSON contains move links, not a replacement for a `.cwmove`
package. Keep the library and required media with your server backups.

## Built-in Summon and external addons

**Summon mobs** is built into this development core. It offers allowed regular
hostile mobs and hostile chickens, count **1–64**, spawn radius, warning, lifetime,
health and speed controls. Native AI/gamerules still apply. The boss can fight
during the wave; action-owned summons/offspring are temporary and cleaned up when
the action ends. Wither and Ender Dragon summoning remain future work; Giant is
excluded because it has no functional native attack.

The four external actions are **Example lightning**, **Returnable fireball**,
**Wither skull shot** and **Summon baby zombies**. Install their exact build.14
compatibility set on the full-core server and restart. Their existing IDs and
behavior are retained; there are **54 declared scalar settings** across them.
Baby Zombies allows **1–64 per wave**, default 4, not 64 per player.

The returnable Fireball addon fires native projectiles that do not home after
launch. Use the built-in travelling Effect for the tutorial's continuously
tracking fire sphere. See [the addon guide](Attack-Addons) and
[all addon settings](Attack-Addon-Settings).

</details>
