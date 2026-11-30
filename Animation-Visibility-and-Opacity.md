# Animate visibility and opacity

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Let's make a prop appear halfway through a move, or fade a body part away.
We'll use the native animation workbench's object bars and Opacity channel.
These change what you see. A hidden surface still runs its transforms,
attachments, trails and any explicitly authored move damage.

## Set an object's visible window

1. Open the saved animation through **Animations**, then open its workbench.
2. Click an object's row label or bar to select it and expand its channels.
3. Drag the bar's ends to trim when it is visible. The transform keys stay put.
4. Drag the middle to move the visible window and that object's keys together,
   across animation layers. Movement stops at the clip boundary.
5. Use **Start**, **End** and **Length** for exact whole ticks. Length 0 hides
   the object for the clip. **Show hidden** is an editor-only recovery aid;
   it is not saved as a playback choice.

Watch what happens to the keys when you trim a bar, then when you move it.
Scrub on both sides of the edges to check the timing. Turn Show hidden off
before checking the finished result.

## Fade with Opacity

Expand the object row and choose **Opacity**. Put the playhead where you want
the key, then set **Opacity %**: 0 is invisible, 50 is half opacity and 100 is
fully visible. That field creates a key there or changes the existing one.
Use the wheel/arrows for one percentage point at a time, or Alt for a tenth.

Add another key, then use the Curves editor to choose the easing, including
Bezier. You can select, group, move, delete and undo opacity keys just like
transform keys. Moving the object bar takes its opacity keys with it too.

Keep the visible window in mind while you fade. Opacity can't show an object
outside that window. Curves can overshoot, but the sampled result stays within
0–1. Replace layers blend using their weight. Additive layers multiply an
opacity factor, with 1 as the neutral value. Later active cues only change
the targets they explicitly control.

## Know which geometry the row owns

| Object | Appearance scope |
| --- | --- |
| Native Warden body part | Its own cubes; child transforms still run. |
| Native Root | The whole native body. Props remain independent. |
| Prop slot | That prop's surfaces, with its existing attachment and animation. |
| Imported mesh/group | Its mesh surfaces and descendant meshes. |
| Joint inside one continuous skinned mesh | No separate surface ownership. Visibility is disabled unless it also owns a mesh group. |

If you want to hide or fade imported parts independently, export them as
separate mesh parts. The editor won't cut skin weights or retarget Warden
bones to a GLB for you. Root, emergence, material/texture alpha and authored
opacity multiply together; the face's original mask test still applies.

## Save the animation, then use it

When you're happy with it, use **Apply animation** to return to the private
parent asset draft. Then use the parent's **Save** to write the shared animation.
Cancel leaves that parent unchanged. Local recovery still isn't a completed
library save. Reopen and
scrub the saved clip, then test it in the actual move and encounter.

Existing clips remain format 1. Visibility windows use format 2; opacity
tracks use format 3 and the saved channel name `opacity`, with values 0–1
rather than percentages. The existing 512-key budget is shared: each visibility
window costs two keys, and opacity keys count too. Native clips remain bounded
to 48 KiB, library documents to 96 KiB, with at most eight prop slots.

Keep the server and full/companion clients matched. Visibility and opacity
negotiate separate capabilities. A visibility-only peer loses opacity; an
older peer gets transform/prop playback with neither appearance feature.
Check that fallback before relying on the fade to communicate a move.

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
