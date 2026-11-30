# Skins and face controls

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current painted glow and optional model mods

Painted-glow skins keep your configured eye, eyebrow and pupil overlays.
The face-only path won't put unrelated native body emissive pixels back over
your painted skin. Keep the regular/glow planes and authored `cwGl` data when
you save, then check the face and body with your actual resource-pack setup.

The optional EMF API 11 coexistence adapter keeps Clockwork bosses and their
previews on Clockwork's rig/pose while ordinary entities retain EMF/CEM rules.
That is not a general CEM animation backend or a new shader support promise.
The named native Library skin picker below remains available in this build.

Open Skins or Textures in the common library browser to find the image you
want. For a Warden, use a 128 × 128 PNG atlas. Imported models need an image
with the matching UV layout. If the model faces the wrong way, its facing
adjustment applies to the body, sockets and weapon frames together. Check
model and prop materials with the supported shader setup you intend to use.
See [Libraries](Libraries-and-Assets) and [models and animation](Saved-Models-and-Animations).

## Choose a library skin in native build.23

Let's put a saved Warden skin on a boss without hunting through filenames.

1. Open the boss's **Skin preview / eyes** page and choose the custom texture
   type. Set **PNG storage** to **Library**.
2. Beside the **Library skin** filename dropdown, choose **Library…**. This
   opens the named Skins library with previews.
3. Select an active, independent skin for the Warden layout, then choose
   **Use skin**. The picker refuses another model's layout, an owned model
   part, a deleted/unavailable entry or an unsafe filename.
4. Back on the boss, check the selected skin and save the boss. Selection
   changes its draft reference; it does not publish the boss by itself.
5. Use **Reload saved** when an already loaded encounter should use it.

The boss stores a safe PNG reference. A managed skin's generated filename is
an alias for its saved library asset, not a file to overwrite or rename by
hand. Use the asset's Save and Trash/Restore workflow to manage it. The old
filename-based PNG controls refuse generated-name overwrites/deletions.

## Resume a draft after editing a library item

When you return to a parked draft, your unsaved fields and original conflict
revision are still there. The latest server library catalog makes a newly
saved skin available without erasing that boss edit. If someone else changed
the saved boss, you'll still need to reopen and reconcile it. A fresh catalog
doesn't clear the stale-boss revision conflict.

## Imported models and the local web preview

The published beta Skin-page saved-model preview uses the selected Warden
setup or imported GLB, with equipment visible by default. A Warden skin alias
doesn't make an image compatible with an imported rig or UV layout. Imported
GLBs retain their embedded materials. The specialized Warden face editor is
separate from the saved-model preview.

The new native route has focused headless/exact-JAR checks. Actual rendering,
owner save/reopen, GPU and gameplay still need their own results; see
[Testing](Compatibility-and-Testing).

<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Current development skin handling

Build.14 retains the shared skin source, missing-only original artist atlas and
explicit saved face settings described below. Shared PNGs stay server-owned;
template JSON references don't embed them. Build.13's archive-aware listing
ignores non-PNG notes/archives while keeping actual PNG validation, quotas and
owner/revision/backups unchanged. See [shared-library listing](Sounds-and-Music#build13-and-later-archive-aware-shared-libraries).

The scale-aware mouth fix changes Effect mouth placement, not this atlas or
the face editor. It captures scale at cast start; the preview actor remains
normal-size. Use [the Effect guide](Effects-API#scale-aware-mouth-emission-in-build14)
for placement and keep older face-check evidence tied to its original build.

## Beta.12 candidate: shared skins and new face defaults

The current beta.12 bundle uses the revised artist atlas under the unchanged
`clockworkwarden.png` filename. Updating the jar does not overwrite an existing
shared-library image; replace that PNG explicitly on an existing server. This
atlas replacement was built without new rendering or gameplay tests.

The current development candidate adds `skin.source`: `template` selects the
template's own `skins/` folder; `library` selects
`config/clockwork-bosses/skins/`. Missing/null retains template-local behavior.
Use `skin.type: "custom"` with either PNG source. The original artist-supplied
`clockworkwarden.png` is bundled once and seeded only when missing, even when
the config folder already exists. Existing files and explicit saved selections
are preserved. All five newly included presets select that shared skin.
Player and vanilla skin types keep their existing meanings. An unavailable
library file never falls back to a same-named template PNG; vanilla rendering
remains until the requested image is available and reloaded.

```json
{"skin":{"type":"custom","source":"library","file":"clockworkwarden.png"}}
```

PNGs must fully decode as a 128×128 Warden atlas and be at most 512 KiB.
Use lowercase, path-free PNG filenames without reserved device names.
Exported JSON keeps the reference; supply the server's shared image separately
when moving the template. The library allows **64 images / 64 MiB** and shares
the **256 MiB** managed media/backup quota with audio. Original PNG bytes are
kept without resizing or re-encoding.

Native source/filename selectors and the matching local Workshop use the shared
definitions. In the skin editor, choose **Template** or **Library**, then the
filename. In the local Workshop, **Skin Library** manages shared files; choose
the upload destination explicitly for a library upload or a template draft.
Uploading does not select a filename or publish a template. Save your selected
source/file, then reload saved settings for loaded bosses; in Workshop, use
**Save draft → Publish draft → /boss reload**.

Global library writes happen separately from template publishing. They require
owner authentication, current library/file revisions, complete reference impact
and backups in `config/clockwork-bosses/skins-backups/`; in-use deletion is refused.
Template PNG uploads stay isolated in draft bundles until Publish. Previewing an
atlas or model, changing the camera, or choosing an animation leaves JSON
unchanged. Authenticated previews are scoped to their editor/session and release
their image resources when that context changes.

New creation and included-template face defaults are eyes **(1,3)/(13,3)**,
scale **1×1**; **Angry** eyebrows **(2,0)/(10,0)**, rotations **0**; pupils
**enabled**, all positions **-1 (Auto)**, scale **1×1**. Missing face fields use
these updated positions; explicit saved values still win. Earlier defaults in
the sections below describe older builds.

Use the matching **full server jar**, and either the matching full jar or small
companion on the client, **never both client variants**. Shared skin delivery
requires `boss_library_skin_v1`; the independent `shared_skin_library` capability
and relay gate protect the new Workshop routes. The beta.12 label alone is
insufficient to identify this candidate. Older supported sessions retain their
template-local media; clients without the new library channel use vanilla
rendering for that image. `/boss reload` refreshes changed shared image bytes.
Closing an editor preview releases only that preview's texture; disconnect and
shutdown release the bounded client caches.

### Local checks and remaining acceptance

The full core, companion and source jars and exact schemas compiled, with **107 shared
classes identical** and companion dependencies complete. No new core gameplay
regression suite, native Minecraft rendering/fight checks or listening checks
were run for this candidate. Earlier beta.12 results do not validate these new
bytes.

The matching local Workshop reports **136 editor checks**, **61 relay checks**,
**11 packaged API scopes**, **9 filesystem/security scopes**, **9 actual captured
SDK scopes** and **5 fresh draft-safety scopes** passed. Actual 0.2.0 and prior
rc.10 beta.12 API/SDK regressions passed without enabling unsupported new skin
routes. Rendered browser checks showed the artist atlas/model and a 4.2-second
Roar, kept preview choices out of JSON, and preserved exact config through visible
Save/Publish with no duplicated shared PNGs. The initial API capture had identical
final Worker sources; later SDK/rendered checks used the exact final capture.

These are private loopback and packaged-class fixtures with synthetic owners,
DOM/bitmap and silent-audio qualifications. They do not establish genuine
Minecraft-owner authentication, native client delivery/rendering, dedicated
gameplay, physical listening or hosted website acceptance. The rendered PNG
file-chooser upload itself was not exercised; real API/SDK PNG uploads were.

One Windows check's first draft PNG upload returned **400** while `Files.move`
tried to rename a staging bundle into an immutable generation. No subtype or cause
was established. Previous draft/active bytes remained intact and cleanup
completed; a fresh rerun passed all five draft-safety scopes. No core fix or
automatic mutation retry was added. Keep the failure and passing rerun separate,
and resolve/retest this observation before calling the candidate fully accepted.

The local Workshop capture is **0.3.0-dev.shared-skins**, not a declared or
deployed beta release. Stable 0.2.2, rc.10 and the existing stable/dev sites retain
their separate status. See [the exact candidate identity](Configuration-Reference#beta12-candidate-skin-references-and-included-appearance),
[Templates and presets](Templates-and-Presets), and
[Darkness and visual effects](Darkness-and-Visual-Effects).


Open **Skin preview / eyes** to change how your boss looks. The in-game model preview lets you line up its face before you test it in the world.

## Skin types

| `skin.type` | Result |
| --- | --- |
| `default` | Minecraft's normal Warden texture. |
| `player` | Maps the named account's 64×64 Minecraft skin onto the Warden. |
| `custom` | Uses a server-supplied 128×128 PNG in the vanilla Warden atlas layout. |

Each client looks up player skins through Minecraft/Mojang services. The skin uses nearest-neighbor scaling without a vanilla base-texture overlay. The moving chest rib plates keep their original Warden pixels, so the torso and opening ribs stay distinct.

Normal Wardens keep their original textures and emissive rendering.

## Custom PNG setup

Place the file here:

```text
config/clockwork-bosses/boss-templates/my_boss/skins/clockwork_warden.png
```

Use these settings in the template:

```json
{
  "skin": {
    "type": "custom",
    "name": "",
    "file": "clockwork_warden.png"
  }
}
```

Custom files must be:

- PNG, exactly **128×128 pixels**
- In the vanilla Warden texture-atlas layout
- **512 KiB or smaller**
- A lowercase `.png` basename without spaces, capitals, or a directory path

Custom PNGs load exactly as supplied, with no scaling or remapping. A player-skin PNG won't turn into a Warden texture just because you put it in this folder.

The server sends a custom skin to clients tracking a boss that uses it. Players don't need to copy the file onto their clients. After replacing a PNG, run `/boss reload` to refresh the server cache and tracking clients.

## Preview controls

Enter your player/default/custom settings, then press **Load / refresh skin preview**.

- Drag the model to rotate it.
- Switch between the full-body view and head zoom.
- Reset it to face forward.
- Choose a preview phase to check its glow tint.

For presets, custom preview files come from that preset's own `skins/` folder. The preview only renders the model. It doesn't enter the world or run AI.

## Eyes and eyebrows

The page has separate Skin and Glowing eyes sections, plus face controls:

- Choose **Both / Left / Right** eyes.
- Move selected eyes by one atlas pixel with the direction pad, or edit coordinates.
- Use **Narrower / Wider** to adjust spacing.
- Adjust eye and eyebrow positions separately.
- Use independent eye **Scale X / Y** controls from **0.5–4**, rounded to **1–8 atlas pixels**. Scale 1 gives a 2×2 eye. The static eyebrow source mask is 4×4; beta.6 rotation can extend pixels beyond it before clipping to the face.

Coordinates are atlas pixels measured from the 16×16 front face's top-left.

- `skin.glowing_eyes` stores integer `left_x`, `left_y`, `right_x`, and `right_y`. The editor accepts **0–15**. Rendering clamps X to **0 through 16 minus eye width**, and Y to **0 through 16 minus eye height**, so scaled eyes stay inside the face.
- Eye `scale_x` and `scale_y` accept **0.5–4**, default **1**. Default eye positions are **(3,7)** and **(11,7)**. A default 2×2 eye therefore renders at coordinates no greater than 14, even though the editor accepts 15.
- `skin.glowing_eyebrows` stores integer `left_x`, `left_y`, `right_x`, and `right_y` from **0–12** for the 4×4 source masks. Beta.6 rotates around each mask's center and clips resulting pixels to the face. Default positions are **(2,2)** and **(10,2)**.

This partial template uses the default face positions and eye scale:

```json
{
  "skin": {
    "glowing_eyes": {
      "left_x": 3,
      "left_y": 7,
      "right_x": 11,
      "right_y": 7,
      "scale_x": 1,
      "scale_y": 1
    },
    "glowing_eyebrows": {
      "left_x": 2,
      "left_y": 2,
      "right_x": 10,
      "right_y": 2
    }
  }
}
```

The eyes include darker pupil pixels. To move the eyebrows, use the separate brow controls; moving the eyes won't move them.

The alignment preview uses strong, steady face glow and the selected phase hue at full saturation and brightness so you can see what you're lining up. In the world, the boss uses your configured RGB color and Minecraft's pulse, so it will look different in brightness.

If the preview fails, refresh once and check the warning in the client log. See [Troubleshooting](Troubleshooting) for file and version checks.

## Development source: pupil controls

The later source adds `skin.glowing_pupils` to both editors and their model
previews. These are darker rectangles inside each glowing eye. They keep the
phase hue; the pupil pixels are 40% as bright as the surrounding eye.

| Field | Meaning |
| --- | --- |
| `enabled` | Show pupils; false leaves the eye bright. Default true. |
| `scale_x`, `scale_y` | Independent size, 0.5–8. Scale 1 = one atlas pixel; sizes round to 1–8 pixels. |
| `left_x`, `left_y`, `right_x`, `right_y` | Whole offsets inside that eye, -1–7. Zero is its top-left. -1 follows the inner X or bottom Y edge automatically. |

Moving an eye moves its pupil too. Size and offset clip to the eye; the saved
value stays intact if the eye becomes smaller. Defaults retain the original
one-pixel inner/bottom pupil. Automatic one-pixel pupils remain hidden on
one-pixel-wide/high eyes; explicitly positioning/sizing them can fill those eyes.

In **Skin preview / eyes → Pupils**, the native cross pad selects Both, Left or
Right. Reset restores automatic positions without changing size/visibility.
The website's **Skin & glowing face → Pupils** exposes the same fields and
preview rules. An older connected server schema hides unsupported controls
without dropping imported pupil data. New/default presets include the section;
existing templates can omit it and keep their appearance.

Pupil controls are included in stable 0.2.0 and beta.6. The connected Workshop needs a server schema that exposes them. Beta.6 includes native face/atlas/editor checks; real multiplayer visual checks remain pending. Earlier `0.2.beta.1` jars lack these controls. Normal Wardens retain
their original rendering; clients without the core retain the native fallback.

## Development source: eyebrow expressions and combat events

The current development source adds **Angry**, **Neutral**, **Curious** and
**Sad** eyebrow shapes, with independent left/right rotation in whole degrees
from **-45 to 45**. Positive rotates clockwise around each brow's center. The
source mask is still 4×4, but rotated pixels can extend one pixel beyond it;
everything clips to the 16×16 face. Shape selection preserves saved positions.
Reset restores selected positions and zero rotation while keeping the expression.
Small angle changes can look identical on the pixel grid.

Under **Glowing eyebrows → Encounter expressions**, enable event rules to choose
a shape and angle overrides for melee, sonic boom, roar, getting hit and a new
target. Rules affect only the glow face. Native attacks, damage, movement and
animations continue to run through their existing paths.

| Setting | Meaning |
| --- | --- |
| Base `expression` | angry, neutral, curious or sad; default angry. |
| Base `left_rotation`, `right_rotation` | Independent integer angles -45–45; default 0. |
| `events.enabled` | Enables the event rules; default false. Missing/disabled keeps the static face. |
| Rule `expression` | inherit = base shape; angry/neutral/curious/sad = fixed shape; random = one draw from random_pool. |
| Rule rotations | Null/missing keeps the corresponding base rotation; an integer -45–45 overrides it. |
| `hit_duration_ticks`, `target_duration_ticks` | Temporary reaction length, whole ticks 1–12000; default 20. |
| `hit_cooldown_ticks`, `target_cooldown_ticks` | Minimum time between reactions, 0–12000; default 20. Extra events during cooldown do not extend a reaction. |
| `random_between_attacks` | Choose a new resting shape after each completed melee swing/sonic beam; default false. Cancelled attempts do not roll. |
| `random_pool` | Four booleans: angry, neutral, curious, sad. Default all true. An empty pool uses the base shape; explicit rule angles still apply. |

**Priority:** getting hit → attack/roar → new target → resting face. A hit briefly
overrides the current attack expression, then returns to it if the attack/recovery
is still running. The hit rule observes accepted nonfatal player-owned damage,
including player-owned projectiles. It does not react to vetoed attempts,
environmental damage or fatal hits.

Twenty game ticks equal one second at normal tick speed. Reactions and recovery
expiry share the existing ten-tick boss watcher, so a pose can last up to nine
extra ticks. There is no independent random timer. Reload, health-phase changes
and encounter end discard transient poses. Attack interruption clears that attack
pose; an old stop callback cannot clear a newer attack's face.

For example, this partial section keeps angry attacks and briefly shows sad
eyebrows when a player hits the boss:

```json
{
  "skin": {
    "glowing_eyebrows": {
      "expression": "angry",
      "left_rotation": 0,
      "right_rotation": 0,
      "events": {
        "enabled": true,
        "hit_duration_ticks": 20,
        "hit_cooldown_ticks": 20,
        "melee": { "expression": "angry" },
        "sonic_boom": { "expression": "curious" },
        "hurt": { "expression": "sad" }
      }
    }
  }
}
```

Both editors offer a local **Preview expression/pose** selector and a still random
sample; these selectors are not template settings and are never saved. The preview
does not simulate event timing. Older connected schemas hide unsupported controls
while preserving imported data. Normal Wardens and unmodded clients keep vanilla
rendering; older Clockwork clients retain their old eyebrow shape.

**Status, October 13, 2026:** packaged in the local **0.3.0-beta.6** checkpoint.
Native server hooks/priority/cleanup, client atlases and editor controls at three
sizes passed automated checks; the detached Warden preview rendered. Real
multiplayer, latency and rendering under load remain unverified. No deployment
occurred. At that checkpoint, hosted beta declared only beta.4, beta.3 and 0.2.0 and did not
contain these face controls; beta.6 edits/publishing were correctly blocked. Recheck the hosted declaration before using it as a current support claim.
The standalone website source passed regression and browser roundtrip checks.
See [Compatibility and testing](Compatibility-and-Testing) for checkpoint limits.

## Beta.9: event-following preview

When you edit Melee, Sonic Boom, Roar, Hurt or Target change, the 3D preview follows that rule's expression and separate left/right angles. Inherit uses the corresponding base value. Random uses a still sample. The edited rule can be previewed with events disabled; enabling playback is a separate encounter choice.

Load/Refresh Skin sits below the model in both editors. Body/Head framing and expression/rotation changes have isolated native/local-browser evidence, not Windows or multiplayer acceptance. The preview doesn't run event timing, and local pose/sample selectors never become saved template fields. See [In-game editor](In-Game-Editor#beta9-preview-the-expression-youre-editing) and [the beta.9 validation limits](Compatibility-and-Testing#local-tested-candidate-030-beta9).

</details>
