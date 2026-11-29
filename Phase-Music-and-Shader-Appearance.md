# Phase music and shader appearance

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Preview the playlist or sound in its library first, then select its reference
on the boss. Phase music and visual appearance each have their own saved
inheritance scope. When checking the material and fade, use the model's
supported shader setup so you're judging the setup you intend to run. See [Sounds](Sounds-and-Music), [Libraries](Libraries-and-Assets)
and [Compatibility](Compatibility-and-Testing).


<details>
<summary>Earlier version reference and checkpoint notes</summary>

Development 0.3.1-beta.8+build.2 only. Public 0.2.2 remains separate.

## Make later phases more intense

1. Select the phase in **Manage phases** and expand its **Music** settings.
2. Keep **Source** inherited to use the boss's normal source, or choose the
   shared library. Select another track in the filename dropdown.
3. Leave volume, looping, channel and fade inherited unless this phase needs
   something different. Save the template and reload the running boss when ready.

Each field inherits the boss's root music settings, not the preceding phase.
An unchanged resolved track/settings combination continues playing without
restarting. A change fades out the old track using its old fade-out value, then
starts the new one. This is a fade-out transition, not overlapping crossfade.
Setting **Enabled** false or choosing a blank track makes that phase silent.
Returning to a phase chooses its settings again. The arena scan applies changes
within ten server ticks. Players need a matching full or companion client for
custom music; the server continues normal gameplay for other players.

Missing selected files remain visible in the editor so they can be repaired.
The shared library protects references from every phase, even inactive ones.

## Style an attack surface

Expand **Appearance → Shader effects**, or select a surface layer and expand
its own shader section. Enable the section, choose a highlight color, then
adjust glow, rim highlights or animated shimmer. UV distortion moves the
texture over the same shape. Lighting and blend overrides can produce a bright
additive look or retain ordinary world lighting. The strength curve supports
up to five stops and the existing easing presets; layers use their own timing.

These are appearance settings, separate from the selected mask and elemental
style. They work with a plain colored shape too. Use `/boss config` to reduce
shader-effect strength locally. Setting it to zero restores base appearance
while retaining the visible attack geometry and all gameplay rules.

Iris is optional. Shader packs may add bloom to emissive surfaces; their results
vary. These controls do not emit dynamic lights, refract the background, or run
user-written shaders. Preview lighting is fixed, so check world lighting in a
fight too. Existing shape/layer budgets still apply. No additional server
entities or collision checks are created by shader appearance.

## Particle contact allocation

Build.2 reduces temporary server allocations while checking damaging particles
against players. Each running contact evaluator reuses bounded sampling and
movement buffers, then releases them when the action ends. Particle counts,
paths, curved-path precision, damage and transparency rules are unchanged.
Existing moves need no settings changes. Exact sample/contact comparisons and
native combat tests passed. In a matched native benchmark with 256 particles
and 16 server-side test players, curved-path action allocation dropped about
41%, from 816,280 to 479,785 bytes per action tick. The spray added about 0.52 ms
of mean action time, meeting its below-1-ms target. These figures are specific
to that workload and hardware; they are not total server tick time or client
frame-rate measurements. Native health totals varied between runs, including
unchanged builds, so that performance run does not establish exact damage
equivalence. The deterministic sample/contact comparison is separate evidence.

</details>
