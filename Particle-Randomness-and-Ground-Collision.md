# Particle randomness and ground collision

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Let's make the particles vary without losing control of the move. Choose
one emitter, change one property, then scrub and test it before adding more.
The main emitter, additional emitters and explosion particles keep separate
settings. Visual emergence shapes expose the applicable controls too.

## Give a property a range

Open the native move editor's particle settings. Beside a supported property,
enable **Randomness**, then set **Min** and **Max**. Each particle chooses one
value when it spawns; it does not pick a new value every frame. The identity
and property keep the result deterministic through seeking and replay.

| Property | Admitted range / unit |
| --- | --- |
| Speed | −160 to 160 blocks/s |
| Drag | 0–20 per second |
| Lifetime | 1–200 whole ticks |
| Size | 0–200% of authored size |
| Start rotation | −180 to 180 degrees |
| Spin | −720 to 720 degrees/s |
| Gravity | −4 to 4 in the existing gravity control's units |
| Acceleration X/Y/Z | −64 to 64 blocks/s² per axis |
| Opacity | 0–100% of authored opacity, where the selected particle/damage mode exposes it |

Min must not exceed Max. Lifetime uses whole ticks; equal bounds give a fixed
choice. Size/opacity ranges multiply their authored values rather than
replacing the underlying size or opacity curve. Other randomized properties
use their chosen range instead of the fixed value while enabled.

Turning Randomness off returns to the fixed setting and retains the saved
range for re-enabling. Old speed/lifetime/size variation settings and their
original draw sequence remain supported. Merely opening an older move does
not require rewriting its variation data. A new range changes only the
property you edit. Additional emitters and explosion settings are independent.

For data authors, native move settings expose `particle_motion.randomness`
and the matching emitter/explosion fields; compiled effect recipes use
`motion.randomness`. Entries name a property, enabled flag, min and max.
Do not paste a compiled node's path into an unrelated move document.

## Stop particles on solid terrain

In **Particles → Motion**, enable **Ground collision**. It is off by default,
so existing moves keep free flight until you choose it. The matching option
is available for additional emitters, explosion particles and emergence shapes.

A particle stops at its first solid block contact, including wall sides and
slabs' partial shapes. Its normal lifetime, opacity, size and spin continue.
It does not bounce, slide or start falling again if the block is removed.
Fluids and entities are not solid ground. Age-based fading continues;
distance-based fading stops accumulating travel at contact.

The preview uses its flat display floor. The encounter uses loaded block
collision shapes and never loads chunks for this feature. Unknown chunks
or a segment longer than 128 blocks stop at the last known point. A small
surface offset helps the center stay clear; a wide billboard can still overlap
the visible terrain.

## Scrub, save and test

1. Pause and seek through the emission, contact and expiry. Cold seeks can
   take multiple preview frames; unfinished particles stay hidden while the
   bounded preparation catches up.
2. Apply back to the move draft, then use the parent **Save**. Reopen it and
   check that the checkbox, fixed values and ranges survived.
3. Test actual stone, slabs, walls and the intended movement path in your
   disposable encounter. A flat preview is not terrain acceptance.

Ground collision uses the same sampled center for visual particles and harmful
contacts. Native-provider child visuals do not create extra damage volumes.
Open-path loop/reversal boundaries are split for contact sweeps rather than
treated as a straight hit across the wrap. Normal damage, defenses and contact
rules remain server-owned; changing a preview is not a combat test.

Each owner pass allows 4,096 trajectory steps and at most 1,024 retained
particle entries. These are work bounds, not an FPS or multiplayer result.
Matching clients negotiate `particle_ground_collision_v1` and
`particle_randomness_v1`; required features are not silently equivalent on an
older client. Update the full server and its full/companion clients together.

See [effects](Effects-API), [the editor](In-Game-Editor) and
[the playtest checklist](Playtest-Checklist).
