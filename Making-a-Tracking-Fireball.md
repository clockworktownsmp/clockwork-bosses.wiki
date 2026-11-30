# Make a tracking fireball

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Use the current native editor

Start with the supplied matching full/server and full-or-companion client.
Find Moves in the left library rail, then open **Moves → New → Scripted Moves**
to build the effect. Apply the child move settings back to its asset draft,
then use the parent's Save. Reopen it and test the saved encounter.

The recipe and JSON below keep their original build labels and exact bytes.
If you want the new particle Randomness or Ground collision controls, turn
them on yourself; they haven't been added to this recipe. Keep the old hosted
matching-version sentence with its historical build. For exact beta.17 build.5,
use the verified dev builder and [the development connection steps](Workshop#connect-build5-to-development).
Beta and stable still have their own older version declarations.

Use **Moves → New → Scripted Moves** and the travelling elemental sphere
pattern to build a reusable tracking effect. Saved moves can be customized per
boss and assigned to a phase sequence. New blank shapes and emitters start with
Native Minecraft dust; explicitly select the particle style used in an example.
The built-in Effect supplies moving collision and detonation. The Returnable
Fireball addon has its own native-projectile behavior. The worked settings below
are an earlier build.14 recipe and remain a useful starting point; verify the
saved result in build.23 with [the current editor guide](In-Game-Editor).

## Build.23 check of the saved example

The unchanged move JSON below also passes bounded structural checks against
the schema embedded in the build.23 full JAR. That checks the settings
structure, not current wizard click paths or in-game collision and damage.
The recipe's original UI instructions keep their earlier version label.

For the current native route, open the move through the common library,
apply its child settings back to the asset draft, then use the parent **Save**.
[The current editor guide](In-Game-Editor#build23-library-selection-and-navigation)
explains the navigation cleanup. Test the saved move in the actual encounter.

<details>
<summary>Earlier version reference and checkpoint notes</summary>

Let's make a fireball that actually follows the player. It'll explode when
it hits a player or wall, with a three-second fuse if neither happens first.
We'll save it as a reusable move, then put it in a boss's phase.

This uses the **built-in Effect** in **0.3.1-beta.4+build.2**, not the external
Returnable fireball addon. It creates a travelling effect and server-tested
contact shape, not a ghast projectile. No extra addon is needed. Use the matching
full server jar and matching full **or** companion client, never both client variants.
The matching Workshop is on the development channel; this isn't stable 0.2.2.

## 1. Prepare a small test encounter

Give yourself an open, loaded arena in a disposable world for this first
try. Leave space around the sphere's starting point; otherwise it can hit a
wall or ceiling before you get to see it travel.

```text
/boss create new fireball_boss
/boss setspawn fireball_boss
/boss activation fireball_boss
/boss arena fireball_boss
/boss template edit fireball_boss
```

Click two corners after the activation command, then select the arena corners
after the arena command. The arena determines eligible participants. Use a Survival player
inside that arena when testing targeting. Replace any supplied test coordinates
if you're starting from a preset instead.

## 2. Create the reusable move

In the editor's **Moves** page choose **New move → Built-in → Effect → Create
selected move**. Set **Name** to **Tracking fireball**. Before the first save,
you can expand **Advanced: move ID** and use `tracking_fireball`.

Choose **Build move with questions**, select **Travelling elemental sphere** on
**Pattern**, then use Next. This pattern already has separate Travel and
Explosion stages. Keep **Travelling explosion?** enabled.

## 3. Set the shape, player and tracking

On **Shape**, expand **Travel shape & placement**, **Movement** and **Boss movement**.
Set these fields:

| Field | Example value |
| --- | --- |
| Shape | Sphere |
| Radius | 1 block |
| Offset → X / Y / Z | 0 / 2 / 0 |
| Movement path | Line |
| Aim / placement | Aim at player |
| Target | Nearest |
| Aim point | Body |
| Target tracking | Continuous |
| Default boss behavior | Hold |
| Effect follows | Cast |

Here's what those choices do together. Nearest picks one eligible encounter
player within **64 blocks** when the cast starts. Body aims at the center of
that player's hitbox, and Continuous keeps following that same player's
changing aim point. It won't jump to someone else because they moved closer.
Head uses the eye point, Feet uses the foot position, and Auto uses body
aiming for this directed attack. We'll use Body here.

With Aim at player, the runtime gets the directed endpoint from the target.
The default End position doesn't make this a fixed 16-block shot.
**Travel time** decides how quickly it reaches that aim point. The path has a
clock: following a moving player changes the path without restarting it.
It won't chase forever at a constant speed. If the selected player becomes
invalid or teleports outside the allowed tracking bounds, the cast holds its
last valid aim instead of switching players. If nobody is eligible when the
cast starts, that cast is skipped.

## 4. Choose travel and explosion timing

On **Strikes & warnings**, use **Travel timing**, **Detonation** and
**Explosion shape & timing**. Time controls can show Seconds or Ticks; at normal
speed **20 ticks = one second**, and 0.05 seconds is one tick.

| Field | Example value |
| --- | --- |
| Launch delay | 0 seconds / 0 ticks |
| Travel time | 3 seconds / 60 ticks |
| Movement easing | Linear |
| Enable explosion | True |
| Explode on timer | True |
| Fuse starts at | Launch |
| Fuse delay | 3 seconds / 60 ticks |
| Explode on player impact | True |
| Explode on wall impact | True |
| Impact collider radius | 1 block |
| Explosion shape | Sphere |
| Explosion radius | 4 blocks |
| Explosion duration | 0.5 seconds / 10 ticks |
| Explosion growth | 0 seconds / 0 ticks |

Match the collider to Radius so the visible size and contact size make
sense together. The collider is its own sphere, **0.05–2 blocks**, swept
along the moving origin. Texture masks and decorative particles don't
reshape it.

The **first enabled trigger wins**, so we get one explosion. If the server
finds player/wall contact at or before the fuse deadline, it uses that contact
position. Otherwise the timer detonates at its scheduled position. The other
triggers can't come along afterward and create another blast.

## 5. Keep travel damage separate from blast damage

On **Damage**, open **Travel damage** and **Explosion area damage**:

- Set travel **Damage per hit** to **0**. The travelling sphere is harmless
  until it detonates, even though player contact can trigger it.
- Set **Explosion area damage** to **8 HP** (four hearts before defenses) and
  **Explosion damage type** to **minecraft:explosion**.
- Leave knockback at its native/default policy for this first version.

| Damage source | What this example does |
| --- | --- |
| Travelling shape or deterministic travel particles | 0 damage. A later nonzero travel amount has its own contact and hit-mode settings. |
| Explosion shape | Attempts 8 HP once per eligible player touched during its 10-tick window. Armor, shields, resistance, immunity and mod vetoes still apply. |
| Explosion particles | Visual-only for damage. They do not multiply blast damage or create extra damage per spark. An explicit custom push-only policy is separate. |

Keep damage immunity in mind if you add travel damage later. It is never
cleared, so a travel hit can prevent the explosion hit immediately after it
from being accepted. Contact can still trigger the blast when the participant
is shielded or recently hurt. Another eligible arena player can intercept the
collider too; the selected player is simply the one it tracks.

## 6. Make the fire and trail readable

On **Appearance**, set **Travel appearance → Elemental style** to **Fire** and
**Explosion appearance → Elemental style** to **Fire**. Appearance doesn't choose
a damage type or place actual fire blocks.

On **Particles**, travel and explosion have independent controls. Start with:

| Travel particles | Value |
| --- | --- |
| Particle count | 24 |
| Particle style | Flame |
| Particle lifetime | 0.5 seconds / 10 ticks |
| Particle size | 0.15 |
| Particle speed | 0.5 |
| Attachment | Release |
| Particle color | FFB13B |

Release leaves the particles travelling from where they were born while the
sphere moves on. That's how we get the short trail. Keep spread/gravity
modest to start. If the attachment/program fields are folded away, expand
Advanced controls. The supplied Flame billboard style is enough for this
example; a native Minecraft particle type would also be presentation-only.

For the explosion use **Maximum particles = 48**, Flame style, lifetime **10
ticks**, **Explosion particle speed = 6**, **Explosion particle size = 0.15**
and **Particle spawn location = Surface**. These particles are independent from
the travel trail. Center, Surface and Inside change where they are born; Surface
uses the explosion's size at emission time. Keep **Use explosion color** enabled
for a simple matching palette. The explosion sound can remain the native generic
explode sound. Optional voice/animation cues don't add damage.

## 7. Save and put it in the fight

Before saving, open **Review** and check Travel contact damage and Explosion
values together. **Preview targets** lets you rehearse the motion with
reference players. The preview shows the planned fuse time; it doesn't
simulate player/wall collisions. We'll check those in the actual encounter.

Now choose **Apply to move**, then **Save shared move**. Back in the template's
first phase, open **Move sequence → + Add move → Saved**, pick Tracking fireball
and choose **Use selected move**. Keep the first test simple: let this move
run without another attack getting in the way. Add Recovery afterward if you
want a pause.

**Save** the boss. **Reload saved** applies saved settings to an already loaded
encounter. If you're spawning a fresh test instance:

```text
/boss spawn fireball_boss fireball_test
/boss activate fireball_test
```

Enter the configured arena in Survival. Remove the disposable instance when
finished with `/boss remove fireball_test`.

## Timer-only and impact-with-timeout variations

Want it to explode only on the clock? For **timer-only**, keep Explode on timer
enabled and turn both impact switches off. With Fuse starts at Launch and
Fuse delay 3 seconds, it detonates three seconds after launch regardless of
contact. Turning wall impact off lets the visual pass through blocks. It
still won't find a path around them.

For **impact with a timeout**, keep player/wall impact and timer enabled. The
example above is this version. **Arrival + 0** instead means explode at the
end of Travel time unless impact happens earlier. Arrival + 1 second waits one
second after the scheduled arrival; Launch + 1 second detonates during a
three-second flight. Launch delay is separate from the launch-based fuse.

Don't disable every trigger. With wall checks enabled, unloaded terrain stops
the cast without loading chunks or forcing an explosion. Walls use solid block
collision shapes, not the rendered texture. No blocks are destroyed by this
Effect explosion. Phase changes, reload/removal and action interruption can
cancel the cast before its fuse completes.

## Copyable move document

If you want to see the saved form, here's the complete library move document
for those settings. It isn't a whole boss template. Start with the wizard
and `.cwmove` import/export flow when possible. For file editing, an
administrator stores it as `config/clockwork-bosses/custom-moves/tracking_fireball.json`
with backups and the normal reload/reopen steps. Don't paste it into the
template's `phases` object or overwrite another admin's saved move.

<details>
<summary>Show the move JSON</summary>

```json
{
  "format": 1,
  "id": "tracking_fireball",
  "name": "Tracking fireball",
  "description": "Continuously follows one selected player; first impact or three-second fuse triggers the blast.",
  "action": "clockwork_bosses:effect",
  "settings": {
    "radius": 1,
    "duration": 60,
    "style": {
      "shape": "sphere",
      "offset": {
        "x": 0,
        "y": 2,
        "z": 0
      }
    },
    "movement": {
      "path": "line",
      "aim": "target_at_cast",
      "target": "nearest",
      "aim_point": "body",
      "tracking": "continuous",
      "start_ticks": 0,
      "travel_ticks": 60,
      "easing": "linear"
    },
    "boss_motion": {
      "mode": "hold",
      "attachment": "cast"
    },
    "damage": {
      "amount": 0,
      "source": "shape"
    },
    "appearance": {
      "style": "clockwork_bosses:fire"
    },
    "particles": {
      "count": 24,
      "style": "flame",
      "life_ticks": 10,
      "size": 0.15,
      "speed": 0.5,
      "spread": 0,
      "color": "FFB13B"
    },
    "particle_program": {
      "attachment": "release"
    },
    "detonation": {
      "enabled": true,
      "timer": true,
      "clock": "launch",
      "delay_ticks": 60,
      "players": true,
      "walls": true,
      "hit_radius": 1
    },
    "explosion": {
      "shape": "sphere",
      "radius": 4,
      "duration": 10,
      "growth_ticks": 0,
      "damage": 8,
      "damage_type": "minecraft:explosion",
      "particle_count": 48,
      "particle_speed": 6,
      "particle_size": 0.15,
      "appearance": {
        "style": "clockwork_bosses:fire"
      }
    },
    "explosion_particles": {
      "style": "flame",
      "life_ticks": 10,
      "spawn_location": "surface"
    },
    "timeline": []
  }
}
```

</details>

The JSON was checked against the delivered build.14 schema and source rules;
that isn't an in-game fight result. Move packages are described in
[Moves and sequences](Moves-and-Sequences#import-export-and-backups).

## Short playtest checklist

- [ ] On an open lane, strafe while it travels: it follows the same selected
  player's Body point and the clock doesn't restart.
- [ ] Intercept it with a second eligible player, then with a solid wall: each
  produces one blast at contact, not a second blast when the timer expires.
- [ ] Test timer-only separately, including a flight through a wall with wall
  impact disabled.
- [ ] Check the four-block blast edge and 8 HP setting without armor, then with
  your normal equipment and a recent damage hit. Record immunity/shield results.
- [ ] Leave/die/disconnect as the selected target and check the frozen last aim;
  test no eligible player and unloaded terrain only in a disposable setup.
- [ ] Save/reopen the shared move and boss sequence. Check a second boss using
  the shared move, then a boss-only customization, so you know which one changed.

Windows/shaders, real multiplayer/latency and performance need your own results.
The authoring preview cannot establish any of those.

</details>
