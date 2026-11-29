# Animate visibility and opacity

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Want a prop to appear halfway through a move, or a body part to fade away?
Use the native animation workbench's object bars and Opacity channel. These
are presentation controls: hiding a surface does not stop its transforms,
attachments, trails or explicitly authored move damage.

## Set an object's visible window

1. Open the saved animation through **Animations**, then open its workbench.
2. Click an object's row label or bar to select it and expand its channels.
3. Drag the bar's ends to trim when it is visible. The transform keys stay put.
4. Drag the middle to move the visible window and that object's keys together,
   across animation layers. Movement stops at the clip boundary.
5. Use **Start**, **End** and **Length** for exact whole ticks. Length 0 hides
   the object for the clip. **Show hidden** is an editor-only recovery aid;
   it is not saved as a playback choice.

Trimming a bar and moving a bar are different operations. Scrub before and
after the edges, then check the result again with Show hidden turned off.

## Fade with Opacity

Expand the object row and choose **Opacity**. Place the playhead, then set
**Opacity %**: 0 is invisible, 50 is half opacity and 100 is fully visible.
The field creates or edits a key there. Wheel/arrows step one percentage point;
Alt uses a tenth. Add another key and use the existing Curves editor for easing,
including Bezier. Select, group, move, delete and undo these keys as you would
transform keys. Moving the object bar moves its opacity keys too.

An opacity curve cannot reveal an object outside its visible window. Curves
may overshoot, but sampled opacity is clamped to 0–1. Replace layers blend
with their weight; Additive layers multiply an opacity factor whose neutral
value is 1. Later active cues affect only the targets they explicitly control.

## Know which geometry the row owns

| Object | Appearance scope |
| --- | --- |
| Native Warden body part | Its own cubes; child transforms still run. |
| Native Root | The whole native body. Props remain independent. |
| Prop slot | That prop's surfaces, with its existing attachment and animation. |
| Imported mesh/group | Its mesh surfaces and descendant meshes. |
| Joint inside one continuous skinned mesh | No separate surface ownership. Visibility is disabled unless it also owns a mesh group. |

For independent hide/fade controls on imported surfaces, export separate mesh
parts. The editor does not cut skin weights or retarget Warden bones to a GLB.
Root, emergence, material/texture alpha and authored opacity multiply their
presentation; a face's original mask test remains in place.

## Save the animation, then use it

**Apply animation** returns to the private parent asset draft. The parent
**Save** writes the shared animation. Cancel leaves that parent unchanged;
local recovery remains separate from a completed library save. Reopen and
scrub the saved clip, then test it in the actual move and encounter.

Existing clips remain format 1. Visibility windows use format 2; opacity
tracks use format 3 and the saved channel name `opacity`, with values 0–1
rather than percentages. The existing 512-key budget is shared: each visibility
window costs two keys, and opacity keys count too. Native clips remain bounded
to 48 KiB, library documents to 96 KiB, with at most eight prop slots.

Use matching server and full/companion clients. Visibility and opacity have
separate negotiated capabilities. Visibility-only peers lose opacity; older
peers receive transform/prop playback without either new appearance feature.
That fallback is not the same visual result.

## Check it in your client setup

The optional EMF API 11 adapter keeps Clockwork-owned Warden rigs and previews
under Clockwork's animation ownership while ordinary entities retain their CEM
rules. Native body-part opacity also covers the wrapper/original parts used
by EMF. It is coexistence, not an EMF animation backend or blanket modpack
support. Painted/native emissive passes use the same appearance frame.

The high-world-age timing fix preserves fractional ticks for custom clips,
props and anchors. It doesn't require a new animation setting. Partial
transparency can increase overdraw; these controls do not promise a performance
gain or universal shader compatibility. See [graphics and testing](Compatibility-and-Testing).
