# Surface layers and easing — beta.4

This page describes the **0.3.1-beta.4+build.3** native editor stage. The API is
still experimental revision 1. The hosted Workshop has not been updated for
this stage; the public **0.2.2** wiki remains separate.

## Start with a beam or ring

Create a move in **Moves**, choose **Build an attack**, then a charged beam or
expanding ring. New beam/ring wizard attacks start with two layers. For an
existing beam or ring, open **Appearance → Layers → Enable layers**. An empty
stack preserves the old appearance exactly. Other shape mappings are planned
for the following stage.

Select a layer in the stack. Change its color, opacity, feather profile or mask.
Open **Spatial colors** for up to five gradient stops. Each layer has its own
gradient. Masks are neutral alpha patterns, so they keep the selected colors.
The original single-surface appearance controls are hidden while layers are
enabled, since the layers replace that appearance.

Beams support four layers and rings support five. Add, duplicate, remove or
reorder them. **Solo** previews only the selected layer; it is not saved into
the move. The On/Off button is a saved visibility setting.

The default beam uses a bright core that fades toward its edges, with a separate
double-helix sleeve. **Bright rim** reverses the feathering and exposes a center
opacity control. The default ring uses a base band with circulating runes.
The first mask set also includes helix, travelling rings, longitudinal lines,
arcane geometry, magma, light shafts, Celtic knotting, gears, comets and chaos.
The earlier thorns and runic-lightning masks remain available.

Each layer also has an independent **Elemental style**. Ice adds icy surface
detail; **Cracked ice** is a separate neutral mask. Combine that mask with Ice,
Fire or any other style. The mask cuts out the style's surface, then the layer's
color and gradients tint the result. Disable **Use preset colors** to remove the
style's own hue and use only your selected colors. **Style detail & motion**
contains speed, opacity, full brightness and surface turbulence. Style motion
and the layer's pattern flow combine; set style speed to zero for keyframe-only flow.

Additional masks include Cracked earth, Bubbly poison, Void, Shockwave,
Fire ring, Ice ring, Light ring and Transparency gradient. The original ring
patterns and two-layer defaults are preserved.

The built-in move is now called **Scripted Attack**. Arrange visuals, particles,
damage, movement, animation and sound on the timeline—**no coding required**.
Existing saved moves still use the same internal action ID.

Build.3 also fixes missing inherited opacity/size curve controls and the live
attack dropping the preview's layers. Open a curve, choose **Enable curve**, then
adjust its stops. Disabling one curve leaves the other sections unchanged.

For repeated knockback, choose **Push frequency → Repeat** in the shape or
particle knockback section and set its interval. This is separate from damage
hit mode. **Once** intentionally permits only the first push per impact or burst;
repeating damage alone does not change it. Normal Minecraft damage immunity remains.

## Animate a layer

Start with an **Animation preset**: Still, Flow, Rotate, Pulse or Ping-pong.
Then open **Advanced → timing, mapping & keyframes** when needed.

- **Layer delay** hides that layer until its own start time.
- **Layer cycle** sets the duration of one cycle; zero uses the cast duration.
- **Cycles** repeats it a bounded number of times. **Ping-pong** alternates its
  direction. After the last cycle, the final pose holds until the visual cue ends.
- **Acceleration** controls interpolation between keyframes.
- Up to five keyframes control offset X/Y/Z, rotation, pattern travel,
  cross-flow, visual scale and opacity at increasing positions from 0 to 1.
- **Colors over time** is a separate five-color gradient using the layer clock.

Pattern travel runs along a beam or around a ring. Cross-flow runs around the
beam circumference or across the ring band. Pattern flow changes the texture,
not the shape's position. Rotation and offsets move the visual layer relative
to the attack. Ring masks wrap as a continuous band; curved beam mapping follows
the beam path.

Expand **Layers** on the preview timeline to see each layer's first cycle. Drag
the bar to change its delay or drag its right edge to change cycle duration.
Repetition and ping-pong remain in the selected layer's controls. Scrubbing,
restarting and reopening sample the same saved clock; there are no independent
wall-clock timers.

## Easing on movement and animations

Effect movement, scripted boss movement, Warden animation clips, layer keyframes,
and size/opacity curves share these presets: Linear, Smooth, Ease in, Ease out,
Ease in-out, Ease out-in, and Exponential in/out/in-out/out-in. Step remains
available for visual keyframes and size/opacity curves, but not physical movement
or animation clips.

An animation cue's easing changes how quickly it moves through its clip while
keeping the same duration and final clip time. Sound and damage cues retain
their absolute timestamps. The animation request still uses a namespaced clip
ID, duration, speed and server-owned markers, with the easing preset added for
future animation adapters.

A **Boss movement** cue with **Normal AI** can enable **Animate AI speed** and
choose an End speed and easing preset. It changes only the speed multiplier
during that cue; Minecraft still owns navigation and collision. The move's
default multiplier resumes outside the cue, and ordinary speed is restored
when the action ends or is interrupted.

## Ownership, limits and compatibility

Surface layers are cosmetic surfaces on **one gameplay shape**. They create no
additional damage checks, mobs, display entities or particle emitters. Moving
or scaling a layer does not move the hitbox. Use the effect's movement and size
controls when the gameplay shape should change too.

The server validates and compiles the stack at admission. Clients sample the
immutable stack during existing effect rendering. World and preview share the
native Minecraft mesh path, cached PNGs and the client graphics quad budget.
Layer count, keyframes, cycles and duration are bounded. Lower graphics presets
reduce mesh detail while reserving complete essential attack surfaces.

Use matching full/server and client companion builds. New grammar and eased
animation payloads are negotiated explicitly; older clients retain the existing
fallback/update-required behavior. No layer timer survives effect cleanup, and
texture disposal remains owned by the existing connection resource cache.

Layer materials have their own negotiated capability. Clients combine the style
and mask textures once in the existing bounded cache; there are no new server
entities, generated server texture variants, or extra render passes per layer.

This stage does not add the remaining disc/fan/sphere/dome layer mappings, shader
integration or Workshop parity. Performance profiling follows visual acceptance;
functional and native-render checks are not a performance claim.
