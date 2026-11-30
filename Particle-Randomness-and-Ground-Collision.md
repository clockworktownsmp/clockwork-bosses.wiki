# Particle randomness and ground collision

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Let's give the particles some variation. Start with one emitter and one
property, then scrub and test it before adding more. Check which source you're
editing: the main emitter, additional emitters and explosion particles each
keep their own settings. Visual emergence shapes have the applicable controls too.

## Give a property a range

Open the particle settings in the native move editor. Beside the property
you want to vary, enable **Randomness**, then set **Min** and **Max**. Each
particle picks its value when it spawns and keeps it. Its identity and the
property make that choice repeatable when you seek or replay.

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

Keep Min at or below Max. Lifetime takes whole ticks. Set both bounds to the
same value if you want a fixed choice. Size/opacity ranges multiply the values
you authored, so the underlying size or opacity curve still matters. The
other randomized properties use the chosen range in place of their fixed
value while Randomness is on.

Turn Randomness off to go back to the fixed setting. Your range stays saved
for when you turn it on again. Older speed/lifetime/size variation settings
and their original draw sequence still work; you don't have to rewrite them
just because you opened an older move. Adding a range changes only that
property. Additional emitters and explosion settings keep their own choices.

For data authors, native move settings expose `particle_motion.randomness`
and the matching emitter/explosion fields; compiled effect recipes use
`motion.randomness`. Entries name a property, enabled flag, min and max.
Do not paste a compiled node's path into an unrelated move document.

## Stop particles on solid terrain

In **Particles → Motion**, enable **Ground collision**. It is off by default,
so existing moves keep free flight until you choose it. The matching option
is available for additional emitters, explosion particles and emergence shapes.

The particle stops when it first touches a solid block, including the side
of a wall or the partial shape of a slab. Its lifetime, opacity, size and spin
keep running. It won't bounce, slide or fall again if you remove the block.
Fluids and entities don't count as solid ground. Age-based fading keeps going;
distance-based fading stops adding travel once the particle makes contact.

Try it on the preview's flat floor first, then check the actual terrain in
your encounter. The encounter uses loaded block collision shapes; this
feature won't load chunks. An unknown chunk or a segment longer than 128
blocks stops the particle at the last known point. A small surface offset
keeps the center clear, but a wide billboard can still overlap the terrain.

## Scrub, save and test

1. Pause and seek through the emission, contact and expiry. Cold seeks can
   take multiple preview frames; unfinished particles stay hidden while the
   bounded preparation catches up.
2. Apply back to the move draft, then use the parent **Save**. Reopen it and
   check that the checkbox, fixed values and ranges survived.
3. Test actual stone, slabs, walls and the intended movement path in your
   disposable encounter. The flat preview can't tell you how those blocks behave.

Ground collision samples the same center for the visible particle and harmful
contacts. Native-provider child visuals don't add damage volumes. At open-path
loop/reversal boundaries, contact sweeps split instead of drawing a straight
hit across the wrap. The server still handles damage, defenses and contact
rules, so test the fight as well as the preview.

Each owner pass allows 4,096 trajectory steps and at most 1,024 retained
particle entries. Those limits bound the work; you'll still need to measure
FPS and test multiplayer separately.
Matching clients negotiate `particle_ground_collision_v1` and
`particle_randomness_v1`; required features are not silently equivalent on an
older client. Update the full server and its full/companion clients together.

See [effects](Effects-API), [the editor](In-Game-Editor) and
[the playtest checklist](Playtest-Checklist).
