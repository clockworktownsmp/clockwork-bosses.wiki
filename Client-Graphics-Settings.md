# Client graphics settings

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current development rendering changes

The optional EMF adapter is limited to the tested **API 11** generation.
Clockwork owns its boss rigs and preview poses; ordinary entities keep their
EMF/resource-pack behavior. Native per-part opacity covers EMF wrapper and
original model parts, with state restored for the next ordinary actor.

Painted-glow face overlays and high-world-age custom-animation timing have
also been corrected. Imported GLB CPU preparation and native JSON texture
inheritance received bounded fixes. These changes do not claim an FPS gain,
all-modpack compatibility, or a new shader/GPU acceptance pass. Photon remains
outside the accepted setup. Earlier Wardigo/Complementary results below keep
their exact tested scope; they are not blanket beta.17 results.

Start with your installed client's graphics settings and preview controls
when adjusting how the effects look. Photon is unsupported for this beta.
Focused Wardigo checks passed with shader mods absent, shaders off and
Complementary. Those results apply to the tested build and model. [Compatibility and testing](Compatibility-and-Testing)
records the supported evidence.


<details>
<summary>Earlier version reference and checkpoint notes</summary>

This development feature starts in **0.3.1-beta.3+build.1**. It does not apply
to public 0.2.2. The hosted development wiki remains pinned to its separately
published snapshot until the next website update.

Open **Mods → Clockwork Bosses → Configure**, or run **`/boss config`** in game.
The command opens your client settings; it does not require operator permissions
and does not change the server or anyone else's view.

Choose **Performance**, **Balanced**, **Beautiful**, or **Custom**. Balanced is
the default for a new installation. Older settings files keep their existing
graphics and comfort choices as Custom.

| Control | What it changes |
| --- | --- |
| Shape smoothness | Detail of circles, surfaces and curved paths |
| Decorative particles | Density of particles that are only visual |
| Decoration detail | Smoothness of optional surfaces, capped by shape smoothness |
| Decoration detail distance | Distance where optional surfaces become simpler |
| Advanced → Rendering budget | Bounded amount of effect geometry drawn per frame |
| Comfort & audio → Camera shake | Strength of effect camera movement; off by default |
| Comfort & audio → Screen tint | Strength of full-screen effect overlays |
| Comfort & audio → Effect volume | Volume of effect cues and their preview audio |

Warnings and particles that cause damage or contact knockback are protected
from decorative-density reduction. Lower quality does not change attack timing,
damage, AI, movement or saved moves. Retained particles keep their original
trajectories. Essential geometry is reserved before optional decoration.

**Save** applies locally without restarting. **Cancel** or Escape discards the
draft. **Reset defaults** is also a draft change until saved. The file is
`config/clockwork-bosses/effects-client.properties`. If a save fails, the previous
running settings remain in place and the screen shows an error.

The effect preview has its own **Quality** selector. Cycle through Client,
Performance, Balanced and Beautiful to compare appearances. It never edits the
move or saves a different preference for normal play.

On Minecraft 26.3, use Fabric API **0.161.0+26.3**, Mod Menu **21.0.0**, and Text
Placeholder API **3.2.0+26.3**. The official Mod Menu jar includes Text Placeholder
API. The companion declares these client dependencies. The full mod supports the
same screen but keeps the client libraries optional for dedicated-server loading.
No extra configuration-screen library is needed.

Development **0.3.1-beta.4+build.8** adds an optional **Shader packs (Iris)** button
and status row on the Graphics tab. It opens Iris's own settings when Iris is
installed. Returning keeps your unsaved Clockwork settings draft. Without Iris,
normal effect rendering still works and the button is disabled. Iris is not
bundled or a required dependency. A disabled or failed shader pack falls back
through Iris's normal rendering path.

This is an integration foundation, not a set of per-move shader effects. Glow,
refraction and other shader enhancements depend on separate implementations and
the selected pack. The addon client API can map addon-owned pipelines to public
Iris passes; it creates no server work or downloaded shader code. The API shape
was checked against Iris 1.11.7 for Minecraft 26.3. Headless adapter checks do not
establish actual shader-pack rendering compatibility.

This checkpoint passed native settings checks in the packaged full and companion
clients, including Save/Cancel/reopen, mouse dragging, scrolling and Mod Menu.
The full client also passed the real `/boss config` command and preview-quality
checks. The packaged server passed 24 effect tests with the example addons and
without either client settings dependency. This is functional validation, not a
performance benchmark or shader-compatibility claim.

See [Installation and quick start](Installation-and-Quick-Start),
[the in-game editor](In-Game-Editor), and [effects](Effects-API).

Development **0.3.1-beta.8+build.3** reduces repeated calculations and temporary
objects when preparing layered effects for the world and native preview. It keeps
the same shapes, particles, layer count and quality limits. Each frame owns its
finished mesh; sampling the next frame cannot overwrite it. No new graphics
setting or server work is required. Correctness checks and mesh comparisons do
not by themselves establish an FPS gain; native client profiling is separate.

The build.3 full and companion jars passed focused native rendering checks for
world effects, preview camera/scrubbing, terrain projection, ordinary and masked
particles, and cleanup. A full-client check also passed with Iris 1.11.7, Sodium
0.9.2 and Complementary Reimagined r5.9.3 active.

In two fresh old/new client run pairs on an RTX 2070 SUPER, the same five spheres
and 25 layers rendered 12,800 quads with zero drops. At Balanced quality without
Iris, average frame times fell from 13.8 to 5.4 ms with Clockwork shader effects
disabled, and from 17.1 to 8.3 ms with them enabled. Render-thread allocations per
frame fell 18–24% on average; the 50% allocation target was not reached. Individual
runs varied, and uncapped rendering produced more frames per second, so these
numbers do not promise lower allocation per second or the same gain in every
scene. They measure client frames, not GPU time or server tick performance.

</details>
