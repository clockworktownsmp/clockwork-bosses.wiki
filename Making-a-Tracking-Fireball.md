# Make a tracking fireball

Let's make a fireball that follows a player, then explodes on player or wall
impact—or after three seconds if neither happens first. You'll save it as a
reusable move and add it to a boss's phase.

This uses the **built-in Effect** in **0.3.1-beta.4+build.2**, not the external
Returnable fireball addon. It creates a travelling effect and server-tested
contact shape, not a ghast projectile. No extra addon is needed. Use the matching
full server jar and matching full **or** companion client, never both client variants.
The matching Workshop is on the development channel; this isn't stable 0.2.2.

## 1. Prepare a small test encounter

Use a disposable world and an open, loaded arena. Give the sphere clear space
around its starting point so it doesn't immediately touch a wall or ceiling.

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

Nearest chooses one eligible encounter player at cast start, within **64 blocks**.
Body uses that player's hitbox center. Continuous follows the same player's
changing aim point; it doesn't keep choosing whoever is nearest. Head follows
the eye point, Feet the foot position, and Auto uses body aiming for this directed
attack. Use Body for this example.

For Aim at player, the runtime calculates the directed endpoint from the target;
don't treat the default End position as a fixed 16-block shot. **Travel time**
controls how quickly it reaches the aim point. This is a timed path, not an
unlimited constant-speed homing projectile. Target movement changes the path
without restarting its clock. If the selected target becomes invalid or teleports
out of the allowed tracking bounds, the cast freezes its last valid aim rather
than switching players. No eligible player at cast start skips this cast.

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

The collider is an independent sphere, **0.05–2 blocks**, swept along the moving
origin. Matching it to Radius avoids a misleading visible/contact size. It is
not automatically shaped by a texture mask or by the decorative particles.

The **first enabled trigger wins**, producing one explosion. The server checks
player/wall contact up to the fuse deadline; an impact at or before that deadline
takes the contact position. Otherwise the timer detonates at its scheduled
position. Later triggers cannot start a second blast.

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

Normal damage immunity is never cleared. If you later enable travel damage, that
hit can prevent the immediately following explosion hit from being accepted.
Impact triggering and damage acceptance are separate: a shielded or recently
hurt participant can still intercept the collider. Other eligible arena players
can intercept it too; only the selected player is tracked.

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

Release keeps each particle's birth trajectory while the sphere moves on,
giving it a short trail. Keep spread/gravity modest. Expand Advanced controls
for the attachment/program fields if they're folded away. A native Minecraft
particle type would also be presentation-only; the supplied Flame billboard
style is enough here.

For the explosion use **Maximum particles = 48**, Flame style, lifetime **10
ticks**, **Explosion particle speed = 6**, **Explosion particle size = 0.15**
and **Particle spawn location = Surface**. These particles are independent from
the travel trail. Center, Surface and Inside change where they are born; Surface
uses the explosion's size at emission time. Keep **Use explosion color** enabled
for a simple matching palette. The explosion sound can remain the native generic
explode sound. Optional voice/animation cues don't add damage.

## 7. Save and put it in the fight

On **Review**, inspect Travel contact damage and Explosion values. The preview's
**Preview targets** can rehearse moving reference players, but player/wall
collisions aren't simulated: it shows the planned fuse time. Scrubbing is not a
live collision test.

Choose **Apply to move**, then **Save shared move**. Return to the template's
first phase, open **Move sequence → + Add move → Saved**, choose Tracking fireball
and **Use selected move**. For the first trial, keep the sequence simple so
another move doesn't obscure what you're testing. You can add Recovery afterward.

**Save** the boss. **Reload saved** applies saved settings to an already loaded
encounter. If you're spawning a fresh test instance:

```text
/boss spawn fireball_boss fireball_test
/boss activate fireball_test
```

Enter the configured arena in Survival. Remove the disposable instance when
finished with `/boss remove fireball_test`.

## Timer-only and impact-with-timeout variations

For **timer-only**, leave Explode on timer enabled and turn both impact switches
off. With Fuse starts at Launch and Fuse delay 3 seconds, it detonates three
seconds after launch regardless of contact. Disabling wall impact allows the
visual to pass through blocks; it doesn't make the path find a way around them.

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

This is a complete library move document for the values above, not a whole boss
template. Prefer the wizard and `.cwmove` import/export flow. An administrator
using the file form stores it as `config/clockwork-bosses/custom-moves/tracking_fireball.json`,
with backups and normal reload/reopen steps. Don't paste it into a template's
`phases` object or overwrite another admin's saved move.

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
