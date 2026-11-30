# Saved models and animations

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current animation appearance

Want a part to appear later or fade away? Use its visible-window bar and
Opacity channel in the native workbench. [Animate visibility and opacity](Animation-Visibility-and-Opacity)
walks through trimming and moving bars, percentage keys, which imported mesh
owns a surface, and the unchanged key/byte budgets. Hiding the geometry won't
stop explicit move damage.

The high-world-age clock fix preserves fractional animation ticks for custom
clips, props and anchors. The optional EMF API 11 adapter keeps Clockwork rigs
under their own animation ownership; it does not import CEM animations into
the library. [Compatibility and testing](Compatibility-and-Testing) keeps the
focused results separate from current shader/modpack acceptance.

Let's give the boss something to do. We'll make an animation while looking
at the model and props it actually belongs to. If you're using the regular
Warden, start with a saved Warden setup. An imported GLB has its own rig,
so it follows a separate route.

## Pick the model first

In **Libraries → Boss models**, save the setup you want to work with. For a
regular Warden, **New → Start from regular Warden** opens its setup editor.
Return here after saving the model and its prop choices.

Open **Animations → New → Animation for saved model…**. Select the saved model,
wait for its preview assets to load, then choose **Animate model**.

| Saved model | What opens |
| --- | --- |
| Regular Warden setup | A new Warden animation, with a snapshot of the setup's props in the preview. |
| Imported GLB | A model-bound animation document using that GLB's rig. Open **Edit animation…** to edit its tracks. |

The Warden setup keeps the Warden's bones and links to its props. Choosing
it gives this preview a snapshot of those props; the model isn't converted
to GLB, its props aren't replaced and the saved setup stays as it was.
You'll still need to equip the boss with that model separately. Later in
the guide, we'll give a clip its own equipment list where needed.

## Make a small Warden animation

Start small: a short arm swing with a clear starting and ending pose is
enough to see how the controls work. We can make it more elaborate afterward.

1. Give the clip a name under **Clip options** and set **Ticks** to **40**.
   At normal game speed, that's two seconds. Leave **Loop off** for one swing.
2. Select **R. arm** under **Body parts**. Scrub to the beginning and use
   **Key pose** to record its starting pose.
3. Move the playhead forward. Adjust the arm's **Rot** values, or drag its axes
   in the preview while holding Shift to rotate. The **Pos**, **Rot** and **Size**
   rows expose X, Y and Z together. Hold Alt for finer adjustments.
4. Near the end, return the arm to its starting pose. Play the clip and check
   the whole swing with the props visible. Use **Undo** if a change isn't right.
5. Choose **Apply animation** to return the edited clip to its parent draft.
   Then choose **Save** in the parent shared asset editor.

There's one easy step to miss here: Apply updates the open draft, and Save
writes the shared animation. Do both when you want to keep it. An unfinished
edit may leave a local **Recovery drafts…** entry, but that still isn't a
server save.

## Reuse it in a move

Open the move's animation chooser, select the saved Warden animation and choose
**Use animation**. Apply the move's changes, save the move and save the boss
where needed. Reload the boss's saved settings when you want a loaded encounter
to use the new version.

Before editing a shared clip, think about what else uses it. Saving that
animation can update every linked move on reload. Use **Duplicate** if this
version should be independent. The model setup, animation, move and boss each
have their own save; saving one won't save all four. [Moves and sequences](Moves-and-Sequences)
explains where each move choice belongs.

Use the move builder when you want the boss to travel. Use the animation
builder for its pose and bones. The server's movement, targeting and damage
settings still decide what happens in the fight.

## Imported models and matching rigs

For an imported GLB, keep the source model reference, rig signature and any
selected base clip together. Your editable layers go on top of the imported
base keys. The staged runtime takes snapshots of the exact model, blob and
rig. Playback belongs to its owner and can be cleaned up when that owner is.

**Import…** offers **Animation tracks (.cwanim)** and **Matching rig (.cwrig)**.
The rig check compares joint IDs, hierarchy, rest pose and bind matrices.
Giving two files the same name won't make their rigs match. A clip tied to another GLB base animation must be opened
through its own library entry; it cannot silently replace an unrelated base.
A `.cwrig` file describes a rig and does not supply an animation by itself.

## Staged live GLB bodies and visual equipment

In the boss editor, choose **Choose boss model…** or **Change boss model…**,
select the saved GLB and click **Use boss model**. Save the boss, then reload
to apply the selection.

Use **Boss facing** on the imported model asset to correct its forward
direction. The model metadata field `facing_yaw` defaults to 0 and accepts
finite degrees from −180 to 180. Body rendering, sockets and controlled weapon
frames use the same rotation.

Open the GLB model asset and choose **Equip props…** to edit its equipment.
Imported models use explicit `joint:<stable ID>` or `anchor:<name>` sockets.
Ordinary props are visual equipment. The staged imported rig adapter supports
controlled prop collision and throws through explicit prop cues. It validates
the exact rig and asset revisions before the move runs.

Library previews, attached and thrown props, and live bodies use shared GLB
material and normal handling. The staged native path routes GLB bodies and
props through outline and order-independent transparency passes and respects
the viewer's visibility of friendly invisible entities. An earlier focused receipt compiled all 18 distinct shader
stages headlessly. That is not a fresh build.23 browser or GPU result;
native visual and GPU acceptance remain separate.

This beta scope includes authored imported clips, live model selection and
equipment, anchors, controlled contact and throws. The roadmap schedules
automatic model-specific animation bindings for 0.9. Use the selected model's compatible skin/material workflow and verify its UV layout in preview.

## Attack animation bindings

Use **Attack animations…** at the template, phase and individual
move levels. It is also available on active entries in a shared move sequence.

| Trigger | When the clip plays |
| --- | --- |
| **Move start** | When the active move starts. |
| **Melee swing** | When the boss starts a native melee swing. |
| **Sonic charge** | When the boss starts charging a native sonic attack. |

Start with the boss's choices. A phase can override each one, and the active
move or resolved sequence entry can override the phase. Choose **Inherit**
to use the parent choice for that trigger, or **None** to use native/default
presentation explicitly. A standalone shared sequence can choose a rig before
assignment. The boss-owned picker filters clips to the selected model; save
and runtime compilation check that they're compatible too.

Set **Duration ticks** to 0 to use the clip's length divided by playback speed,
rounded up. For an explicit duration, use 1–12,000 ticks. **Speed** accepts
0.05–8×. Automatic durations above 12,000 ticks are rejected during template
compilation.

Check the fight settings separately: these animation settings change how it
looks. Native charge timing, reach, damage and attack counts keep their existing
settings. Explicit damaging prop cues have their own collision, damage windows
and readiness rules.

**Apply** updates the parent draft. Save the boss or shared sequence to
persist the choices. The server resolves shared clips when loading the
template. Reload after editing a shared clip to use the new version.
See [the binding fields](Configuration-Reference#attack-animation-fields)
and [boss-specific sequence choices](Moves-and-Sequences#attack-animations-on-shared-sequence-entries).

## Things to check before release

- [ ] Reopen the saved Warden setup and confirm its props are unchanged.
- [ ] Create an animation from it, apply and save, close the editor, then reopen.
- [ ] Cancel an edit and check the saved clip and model remain unchanged.
- [ ] Exercise recovery and a stale shared-animation revision without overwriting
  another edit.
- [ ] Test missing props, a failed preview download and disconnect/reconnect.
- [ ] Check the resulting move in a rendered client with the exact final build.

The recorded isolated checks cover Warden/GLB routing, private preview state and
transfer handoff. Native client/GPU, shader, multiplayer and gameplay
acceptance remain pending. The staged cosmetic attachments and history-based
trails have their own focused evidence. See
[staged animated attachments and trails](Effects-API#staged-animated-attachments-and-trails).

For transferring a whole boss and its linked dependencies, use
[portable boss projects](Portable-Boss-Projects). Public
[0.2.2](Public-Release-0.2.2) retains its own release instructions.

## Staged weapon hits and visual props

Start with the ordinary weapon attachment as visual equipment; it keeps the
existing native melee reach and timing. For a primary Warden move, you can
explicitly enable server-owned capsule collision on a prop cue. Each enabled
cue gets its own damage window and repeat-hit tracking. During that damage
interval, the server suppresses native melee.

The controlled paths cover low sweeps intended to be jumpable and thrown props
that use a captured release frame. Controlled moves require a visible, upright
boss at fixed scale. For the native Warden rig, attached contact uses a
continuous authored custom clip throughout the window.

For an imported rig, rendering and collision sample the same pose, clock and
sockets. The scene controls the displayed pose during the attached controlled
window. Ordinary animation resumes when the scene stops. The active cue's
anchor metadata applies even when its fade weight is zero.

For controlled contact on an imported rig, the motion has to be provably
continuous. STEP jumps, open loops, near-zero cubic quaternions, half-turn
blends without proven bounds, and excessive motion or complexity can get the
move rejected. Jump clearance, release and preview seeking have focused fixture
coverage. Still test your authored move in the actual encounter.

Damaging moves require matching full or companion clients for all living
participants. The server pins exact model revisions and checks presentation
readiness before allowing damage. The readiness payload
`prop_prepare_v2` covers one boss body and up to eight weapons. The editor can
scrub the prop preview.
Geometry, pose, ownership and codec checks ran headlessly. For native gameplay,
broader networking, GPU and pack-specific acceptance, keep the limits in
[Testing](Compatibility-and-Testing) in mind. Cosmetic effect trails use sampled
anchor history; the explicit prop cue window owns the damage.

## Animate props in a clip

Your equipped props show in the model preview by default. If they're in the
way while you're posing the body, use the visibility toggle to hide them.

1. Open the animation workbench and choose **Props…**.
2. Select an equipped prop, or use **Add prop…** to choose one from the Props
   library. A clip can own its own equipment list.
3. Select a time and edit the prop's local position or rotation. Add later
   keys to move it independently from the body. Use the XYZ controls or axis
   gizmo and scrub between ticks to inspect the interpolation.
4. Keep the intended attachment frame. A saved hand socket, imported joint
   or model-root frame determines how the local keys are interpreted.
5. **Apply animation**, then save the clip. Close and reopen it to check the
   name, equipment and position/rotation keys before assigning it to a move.

Think about what the prop should move with. Use a model-root prop for
independent local motion, or a hand or joint when the motion should follow
that part. Keyed props keep their saved attachment frame when sampled.
To make a controlled prop deal damage, configure its explicit damaging cue
separately from the pose edit.

## Built-in Warden animations

Animations includes read-only **Warden Attack**, **Warden Roar** and
**Warden Sonic Boom** entries. Select one for a native preview and use the
supported animation cue chooser to put it on a move timeline. These entries
represent the exposed native cues, rather than a complete catalog of every
Warden animation. They cannot be edited as shared custom clips.

Attack animation bindings use compatible saved clips or their explicit
**None** native/default choice. Library preview entries and saved custom
clip IDs have different roles.

## Current native save route

If you're looking for the old move/animation browser pages, open the common
library instead. Choose the item, use **Edit animation…** to reach the workbench,
then **Apply animation** to return to its asset draft. Use the parent's **Save**
to write the shared item and refresh the catalog. Apply alone won't publish it.

## Local web metadata and combined preview

Choose the body you intend to use, then inspect it with its persistent props.
The reviewed Boss Sheet, setup/skin and saved-model previews use that selected
Warden setup or GLB. Equipment starts visible. Camera, embedded clip, playback
and visibility controls stay private to the preview.

For an independent GLB model/prop or JSON prop, open **Edit model metadata**.
Typed anchor/grip fields and the default anchor are private until Apply;
GLB body metadata also exposes facing and persistent props. A separate
confirmation and **Save shared asset** writes the shared change. Invalid typed
input blocks Apply instead of being silently clamped or discarded.

The combined effect/animation scene can show body, equipment, authored
attachments, detached throws and cosmetic effects together. Imported GLBs keep
their own materials. Native Warden cues remain distinct from imported rigs,
and JSON prop textures must be checked in Minecraft for this beta. Follow
[the preview walkthrough](Previewing-Models-and-Effects), then test the exact
encounter in game. Source/CPU fixtures do not establish browser/GPU or gameplay
acceptance.
