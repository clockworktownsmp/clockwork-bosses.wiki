# Previewing models and effects

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Choose the right preview for this development build

Use the matching native editors or the verified dev website for exact beta.17
build.5. Dev has the current schema, creation draft, visibility/opacity and
particle controls. You can start a web draft from the server default, but set
that default in-game. Placement and guided validation stay native too. The
earlier web walkthrough below keeps its beta.13 checkpoint label.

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

Now put the pieces together. The reviewed effect and standalone authored-animation
previews can show the selected body, persistent equipment, authored attachments,
detached throws and cosmetic effects in one scene. Play the move, then pause
and scrub to see how they line up. Standalone authored clips keep their native
**1–12,000 tick** range.

Use **Frame preview** to fit the normal full-size body, current equipment
and a bounded sample of cosmetic effects. Then orbit and zoom to check the
details. The helper floor doesn't set the fit, and extreme poses or particle
paths can still go outside the frame. Collapsed-arrival framing keeps the
normal body/attached-prop size; detached flights keep their sampled frame.

A camera-only redraw doesn't advance the move clock, fetch media or resample
the body/equipment. Prepared-media changes gate the complete scene before it
repaints. Failed refresh waits for a new source notification; successful repair
restores the retained tick and playback intent. Closing or changing the owner
cancels owned work and ignores late results.

## Apply metadata, then choose whether to save it

In the shared asset editor, **Edit model metadata** opens typed anchors/grips
and a default anchor for independent GLB models, GLB props and JSON props.
GLB bodies also expose facing and persistent equipment.

Apply when you're ready to put the metadata in the private parent asset
draft, or Cancel to leave it as it was. Confirm **Save shared asset** separately
to write the shared change. That keeps the model blob, header, rig identity,
unknown members and untouched number values intact. Fix invalid typed fields
before applying; the editor won't silently change them. If another editor has
changed the parent, check its identity/revision again.

## Finish the check in Minecraft

Native AI, world lighting, Minecraft sound events, collision and accepted
damage aren't run by this web scene. **Textured JSON prop preview requires
Minecraft for this beta**; its metadata can still be edited locally.

Take the model/materials and move into the exact game build. Test the equipment
and shader setup you plan to use. Actual browser Canvas2D/WebGL, context
loss/recovery, authenticated owner save/reopen, GPU, gameplay and performance
each need their own acceptance checks. The documented multiplayer pass is still deferred.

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

## Current dev preview evidence

The current frozen site was observed in isolated software Chromium: the
Default Warden rendered, eight creation pages opened, Cancel preserved the
downloaded parent JSON, Reset worked, and finish opened a named local draft.
A separate synthetic GLB shader probe sampled alpha 255 → 128 → 0 → 255
without WebGL errors. These are bounded software-render results, not a real
owner's imported GLB, native gameplay, hardware GPU/shader-pack or performance
acceptance. Ground preview is a flat floor; JSON props remain in-game-required.
See [Testing](Compatibility-and-Testing#verified-dev-website-evidence).

