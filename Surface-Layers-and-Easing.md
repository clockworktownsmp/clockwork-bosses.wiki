# Surface layers and easing — beta.6

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Think about the effect you want first: a bright core with a moving pattern
around it, or a ring that leaves sparks behind. A scripted move can have
independently timed shapes, each with its own layers and emitters. Shape
transforms, layer mapping, texture/mask choices and particle motion each have
their own controls. Expand the section you need, or use **Start from preset**
under **Add shape** to try a visual pattern. Scrub fractional times on the
timeline to inspect the motion. Path stays available after movement ends. See [the editor](In-Game-Editor) and [Moves](Moves-and-Sequences).


<details>
<summary>Earlier version reference and checkpoint notes</summary>

This page describes the **0.3.1-beta.6+build.1** native editor stage. The API is
still experimental revision 1. The hosted Workshop has not been updated for
this stage; the public **0.2.2** wiki remains separate.

## Choose a look without rebuilding the layer

Open **Appearance → Layers**, select a layer, then open **Layer look & motion
presets**. These give you a travelling helix, braided conduit, energy packets,
glyph stream, outward shockwave, turning seal, clockwork seal, vortex, breathing
shield, orbiting bands, fractured shell, travelling runes, counter-travelling
runes or linked chain, depending on the shape. A preset changes that layer's
mask and motion while keeping its colors, gradients, style, offset and starting
size. The separate **Animation presets** section changes motion alone.

**Texture mask** has four groups: **For shape**, **Arcane**, **Geometry**, and
**All masks**. Arcane includes full magic-circle seals, connected sigils, star
geometry and glyph chains. Geometry includes flower of life, connected circles,
a sacred spiral and a triangle fractal. These are neutral masks, so your colors
and gradients always tint them. Style and mask remain independent choices.

Sphere gears and Dome gears put individual cogwheels across the surface. They
use separate full-sphere and hemisphere artwork so the cogs do not turn the
whole shape into one gear. Rings keep their continuous **Gear band**.
**Cracked ice** has thin angular fractures; **Cracked earth** has broader,
broken-plate boundaries. Other additions include chevrons, braided cables,
energy packets, impact fractures, a clock face, vortex, hexagonal shield,
fractured glass, orbiting bands and linked chains.

The stack displays mask thumbnails. Saved attacks retain their old masks until
you choose a replacement: the old patterns are named **Legacy lattice**,
**Legacy ice curves**, and **Legacy earth curves** under All masks. This also
keeps old asset IDs compatible. New shell layers and fresh ice/rock overlays
choose the new artwork. When connected to an older server, the editor offers
only that server's masks and uses its legacy defaults where necessary.

Under **Advanced · timing, mapping & keyframes**, choose a property such as
Around ring, Along beam, Visual scale or Opacity. Its graph shows the saved
values and easing across one cycle. Edit values beneath the graph and add or
remove keyframes as needed. Positions are shared between properties; changing
one property's value leaves the others intact. Scrubbing samples the same
deterministic layer clock used in the fight.

These masks are generated once, cached as PNGs and drawn by the existing
renderer. Fractals do not run recursive calculations during fights. Layer,
keyframe, texture and mesh budgets remain in effect. Automated artwork,
controller and file/package checks do not substitute for graphical playtesting.

## Start with a layered shape

Build.8 adds **Mask scale**: use **Appearance → Mask scale** on an ordinary
shape, or the selected layer's **Texture mask → Mask scale**. Larger numbers
make the pattern larger; 2× doubles its size and 0.5× makes it denser. The slider
and numeric field cover 0.125–16×. Shape dimensions, particles and damage do not
change. Plain sphere/dome masks now wrap across the whole surface instead of
repeating the full image on every face. Changing texture scale can reveal a
wrapped texture's seam; it is not a graphics sharpness/anisotropic-filter control.

For a moving sparking sphere, choose **Particles → Placement & path → Attachment
→ Follow**, then **Particles → Motion → Direction → Outward**. The particles keep
their own velocity while following the sphere. **Release** instead leaves sparks
travelling from their birth positions, which makes a trail. The old boss-wide
**Release emitted particles** switch is no longer a second competing control.
Old moves open with their effective behavior preserved; edit Attachment once,
then Apply and Save. Cancelling never changes the shared move or saved template.

Create a move in **Moves**, choose a starting attack, then open **Appearance →
Layers**. Beams, rings, discs, fans, spheres and domes support layers. New wizard
attacks on these shapes start with a base and a pattern. Existing moves keep
their original surface until you choose **Enable layers**. An empty stack
preserves the old appearance. On the new shapes, enabling layers carries your
current color, gradients, mask and elemental style into the base layer.

The simple Ground slam wizard now edits the base layer's visible color and
offers a collapsible **Surface layers** section for the rest of the stack.

Select a layer in the stack. Change its color, opacity, feather profile or mask.
Open **Spatial colors** for up to five gradient stops. Each layer has its own
gradient. Masks are neutral alpha patterns, so they keep the selected colors.
The original single-surface appearance controls are hidden while layers are
enabled, since the layers replace that appearance.

Beams support four layers; rings, discs, fans, spheres and domes support five. Add, duplicate, remove or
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

Pattern travel runs along a beam or around a wrapped ring/shell. Cross-flow
runs around the beam circumference, across a ring band, or along shell latitude.
Planar floor textures instead slide along their two texture axes. Pattern flow changes the texture,
not the shape's position. Rotation and offsets move the visual layer relative
to the attack. Ring masks wrap as a continuous band; curved beam mapping follows
the beam path. Spheres wrap from pole to pole; domes wrap from pole to rim.

On discs/fans, open **Texture mask → Texture layout**. **Auto** makes shockwaves
and band masks circular while projecting crack/noise masks flat. Choose
**Planar** or **Polar** to override it. Each layer chooses independently.
**Layer offset** lifts floor layers or expands shell layers along their surface
normal. Automatic spacing remains 0.03 blocks per layer; the field adds to it.
Shell rotation is around the vertical axis, and visual scale affects all three
shell dimensions. These cosmetic changes do not move the attack hitbox.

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

Beta.5 adds the disc/fan/sphere/dome mappings. A travelling projectile's layers
belong to its travel shape; the separate explosion subpanel retains its existing
surface controls. Iris foundation hooks are available, while per-move shader
effects and Workshop parity remain separate work. Performance profiling follows visual acceptance;
functional and native-render checks are not a performance claim.


## Beta.9 candidate: imported images and editable styles

Each base surface, layer and explosion appearance has **Texture & editable palette**.
Use **Import PNG** to select its destination, then drop one PNG or paste its path.
Full-color images preserve transparency. Alpha masks use the image's silhouette;
brightness masks multiply its alpha by brightness. Use Original, Tint, or Gradient
color mode; Gradient offers two to five dark-to-light colors independent of the
surface's spatial/time color controls.

Texture scale, rotation, offsets, waviness, twist, slant and fish-eye change the
image mapping. The four distortion strengths can follow bounded easing curves.
Each layer uses its own clock. These do not move the hitbox or particle source.
Images are limited to 1024 pixels per side and 768 KiB; a move's imported images
have a combined 32 MiB decoded limit. Apply installs reusable images on the server;
Save keeps move settings. Cancel before Apply changes neither the parent move nor
the server image store. Exports include images in disabled settings too.

Use matching beta.9 jars. These are native-editor/core candidate controls; hosted
Workshop parity, graphical acceptance and performance profiling are separate work.


## Beta.9 build.2 candidate: cylinders and taper

Cylinders support four surface layers using the existing layer animation,
gradient, mask and imported-texture controls. Start and end radii define a closed
column or truncated cone; Radius over cast scales both. Layer offsets follow the
sloping sides. The end caps remain flat and included in the visual/contact body.

Searing Light uses a white/gold core with flowing light shafts. Whirlwind uses
two translucent dusty gray layers and particles circling only its walls. In
Particles → Placement & path choose Sides, Follow, and Travel along shape; keep
particle Speed and Gravity at zero for dust that stays wrapped around the wall.

Use matching full/server and companion jars. These are native-editor candidate
features; visual playtesting and performance profiling remain separate from
headless compiler, geometry and save/reopen checks. Workshop deployment is separate.

</details>
