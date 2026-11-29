# Darkness and visual effects

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current particle controls

Native particle Motion offers **Ground collision**, off by default. Supported
properties offer **Randomness** with Min/Max, including independent emitter
and explosion settings. [The walkthrough](Particle-Randomness-and-Ground-Collision)
explains deterministic per-particle choices, units, terrain limits and saving.
Opacity/visibility for animated bodies and props is a separate
[animation feature](Animation-Visibility-and-Opacity), not a particle damage switch.

The reference below retains earlier version-specific details. For this beta's
current editor and transferable assets, start with [Libraries](Libraries-and-Assets),
[the editor](In-Game-Editor) and [portable boss projects](Portable-Boss-Projects).
Use the installed build's schema, action catalog and permission checks when
authoring or integrating an addon. The action API remains experimental and
requires exact-core compatibility. [Testing](Compatibility-and-Testing)
records the current beta evidence and its limits.


<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Beta.12 candidate: default color progression

New base effects begin at **#D89C1B**. Four-phase creation defaults and the sounds
example progress through **#DB6516**, **#BD291B**, then deep red **#780015**.
The four new eight-phase Clockwork Warden presets spread the progression across
all phases in order:

```text
#D89C1B → #D98419 → #DB6D17 → #D25417 → #C63A1A → #B3231A → #961218 → #780015
```

Saved explicit colors remain unchanged. This is the current candidate's default
and bundled appearance, not a new automatic color-changing mechanic. These
values are checked against the packaged candidate; no new native Minecraft
render/fight acceptance was run. Validate the final look in Minecraft with your
resource packs and lighting. See
[Skins and face controls](Skins-and-Face-Controls) for the shared atlas and face.


You can set Darkness separately for the boss waiting underground and for the fight itself. Use `dormant_darkness` while it's hidden and `phases.<phase>.darkness` after it emerges. These settings replace vanilla Darkness for your Clockwork Bosses. Normal Wardens keep their usual Darkness.

## Darkness fields

| Field | What it controls |
| --- | --- |
| `enabled` | Whether new applications/refreshes happen. Disabling lets existing effects expire naturally. |
| `max_radius` | Spherical distance in blocks, including height. Zero disables the aura. |
| `edge_interval_ticks` / `center_interval_ticks` | Refresh eligibility at the edge/center, blended by distance. |
| `edge_duration_ticks` / `center_duration_ticks` | Duration of each application. A duration shorter than the interval creates gaps. |
| `edge_amplifier` / `center_amplifier` | Effect priority. Keep both at 0, which is level I. Higher values do not make Darkness visually darker or establish priority over Night Vision. |

At normal server speed, **20 ticks = 1 second**. If the server runs at a lower tick rate, these intervals take longer in real time.

## Default pacing

| State | Refresh eligibility | Application duration, edge to center |
| --- | --- | --- |
| Dormant | Every 10 seconds | 1–2 seconds |
| Annoyed | Every 10 seconds | 1–2 seconds |
| Agitated | Every 8 seconds | 2–3 seconds |
| Enraged | Every 5 seconds | 4–6 seconds |
| Fury | Every 1 second | 6 seconds, refreshed for continuous coverage |

An existing effect refreshes when half its configured duration is left. For continuous Darkness, make the duration at least twice the interval and leave a little extra time for the scan. A stronger existing Darkness effect keeps priority.

## Position and lifecycle

The aura follows where the boss actually is, including while it's hidden underground. At scale 2, it's 10 blocks down. If you set a small radius, the Darkness might not even reach the floor above it.

There is **no aura during emergence**. Activation clears dormant refresh deadlines so they do not delay the active aura. Changing phases or disabling the aura changes future refreshes. Darkness that's already been applied still expires normally.

Dormant checks run every **10 ticks**. Active scans are rate-limited to 10 ticks or the shorter configured refresh interval.

## Older templates

- A missing/null `dormant_darkness` section uses the current phase while hidden.
- Missing/null fields inside a present dormant section inherit phase 1.
- An older top-level `darkness` object remains supported when a phase has no Darkness settings.

Save changes and run `/boss reload` to apply them.

In the Workshop, wait for both **Save draft** and **Publish draft** to succeed first. If you get **Active template changed**, review the latest active template and reapply your edits. Reloading can't apply a save or publication that was rejected. See [Workshop recovery](Workshop#drafts-and-media).

## Glow and phase transitions

`warden_effects.color` is a **six-digit hex color** that tints emissive glow masks. A phase can override it. It won't recolor the whole skin.

A real health-phase transition can show a short white flash and a one-time dust burst matching the phase being entered. The burst is enabled by default, uses **128 particles** at size **0.65**, and stays capped at **128**. It is sent on phase changes, not every tick. Phases can override flash and particle settings.

Use [Skins and face controls](Skins-and-Face-Controls) to align the eyes and eyebrows. The alignment preview uses stronger steady glow; the live boss keeps its configured color and pulse.

## Development source: eyebrow expressions and combat events

Later source supports named eyebrow shapes, independent rotations and optional
event rules for attacks, player hits and target changes. A hit briefly overrides
the attack expression, then returns to the still-active attack/recovery. Random
resting expressions update after completed swings/beams, without a new random
timer. These rules alter the glow face only; phase colors, darkness, skin pixels
and native combat remain separate. See [Skins and face controls](Skins-and-Face-Controls)
for fields, priority, cooldowns and examples. These controls are packaged in
local checkpoint **0.3.0-beta.6**, with native fixture/editor/atlas checks passed.
They are not deployed, and real multiplayer/rendering under load remain pending.
Hosted beta blocked this undeclared version at the recorded checkpoint; a later website release must be checked separately. See [Compatibility and testing](Compatibility-and-Testing).

</details>
