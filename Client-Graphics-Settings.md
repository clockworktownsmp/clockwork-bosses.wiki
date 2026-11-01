# Client graphics settings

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
No extra configuration-screen library is needed. Shader-pack integration is a
future feature, not part of this graphics-settings release.

This checkpoint passed native settings checks in the packaged full and companion
clients, including Save/Cancel/reopen, mouse dragging, scrolling and Mod Menu.
The full client also passed the real `/boss config` command and preview-quality
checks. The packaged server passed 24 effect tests with the example addons and
without either client settings dependency. This is functional validation, not a
performance benchmark or shader-compatibility claim.

See [Installation and quick start](Installation-and-Quick-Start),
[the in-game editor](In-Game-Editor), and [effects](Effects-API).
