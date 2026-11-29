# Previewing models and effects

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Choose the right preview for this development build

Use the matching native creation wizard, animation workbench and move editor
for current beta.17 features. The hosted builders do not yet admit that core.
This page's earlier web walkthrough describes the separately published beta.13
release, not browser support for the new wizard, object opacity or particle ranges.

Native object visibility/opacity is [documented here](Animation-Visibility-and-Opacity).
Native ground collision uses the display floor; actual loaded terrain and
damage still need an encounter test. [Particle controls](Particle-Randomness-and-Ground-Collision)
explains that boundary. Earlier bounded browser smoke remains evidence for its
actual older kit, not a current GPU, owner-session or performance result.

The web walkthrough below was recorded for **Workshop 0.3.1-rc.2** and
native beta.13 build.23. The published rc.3 retains those features and admits
builds 23/24; it does not admit beta.17. That earlier builder capture contains
223 assets.
Automated source/CPU/fixture checks, hosted anonymous checks and the separate
bounded browser observation below have different scopes.

## Start with the model and its equipment

Let's look at the boss you actually intend to use, with its props in place.

1. Select the Warden setup or imported GLB for the boss. Open Boss Sheet,
   Boss setup, the Skin page's saved-model preview, or its library model preview.
2. Let its model and equipment load. Equipped props start visible. Use
   **Show equipment** if you want to inspect the body by itself.
3. For a GLB, choose an admitted embedded clip or inspect the rest pose.
   Play/Pause, scrub and adjust the camera to look at the motion.
4. Return to the boss fields when you want to change the saved model. Preview
   clip, equipment visibility, playback and camera choices are private state;
   they don't save those choices into the boss.

The Warden face editor remains a separate specialized editor. Imported GLBs
keep their own embedded materials. Selecting a Warden native cue doesn't
retarget it to another rig. Use compatible authored clips for that model.

## Put the move together in one scene

The reviewed effect and standalone authored-animation previews share a scene
for the selected body, persistent equipment, authored attachments, detached
throws and cosmetic effects. Play the whole move, then pause and scrub to
inspect how its pieces line up. Standalone authored clips retain their
native **1–12,000 tick** range.

Use **Frame preview** to fit the normal full-size body, current equipment and
a bounded sample of cosmetic effects. The helper floor doesn't set the fit.
Orbit and zoom remain yours to adjust. This is an estimate, not proof that
every extreme pose or particle path fits the frame. Collapsed-arrival framing
keeps normal body/attached-prop size, while detached flights keep their sampled
frame.

A camera-only redraw doesn't advance the move clock, fetch media or resample
the body/equipment. Prepared-media changes gate the complete scene before it
repaints. Failed refresh waits for a new source notification; successful repair
restores the retained tick and playback intent. Closing or changing the owner
cancels owned work and ignores late results.

## Apply metadata, then choose whether to save it

In the shared asset editor, **Edit model metadata** opens typed anchors/grips
and a default anchor for independent GLB models, GLB props and JSON props.
GLB bodies also expose facing and persistent equipment.

Apply changes the private parent asset draft; Cancel leaves it alone. The
separately confirmed **Save shared asset** writes the shared change. It keeps
the model blob, header, rig identity, unknown members and untouched number
values intact. Invalid typed fields block Apply instead of being silently
changed. Recheck the parent identity/revision after another editor changes it.

## Finish the check in Minecraft

Native AI, world lighting, Minecraft sound events, collision and accepted
damage aren't run by this web scene. **Textured JSON prop preview requires
Minecraft for this beta**; its metadata can still be edited locally.

Check the model/materials and move in the exact game build, then test the
intended shader setup and equipment. Actual browser Canvas2D/WebGL, context
loss/recovery, authenticated owner save/reopen, GPU, gameplay and performance
acceptance remain separate. The documented multiplayer pass is still deferred.

See [models and animation](Saved-Models-and-Animations),
[sequence customization](Moves-and-Sequences#customize-a-linked-sequence-in-the-local-web-candidate)
and [the playtest checklist](Playtest-Checklist).

## What the local browser smoke observed

Sam's separate hidden-browser smoke showed the default Warden and shared
emergence canvas, with portal samples at **0, 30, 36 and 60 ticks**. Camera
zoom/front-view controls kept the current tick. Cancel left the parent JSON
byte-for-byte unchanged, and the recorded console had zero warnings/errors.

That observation used the standalone local kit. It did not exercise
authenticated libraries, server-backed GLB resources or an owner save/reopen
workflow. Minecraft gameplay, shader packs, context loss, multiplayer and
performance remain separate. Don't extend one observed visual path to those
unrun paths.
