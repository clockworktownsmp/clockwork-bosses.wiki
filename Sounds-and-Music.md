# Sounds and music

Each template owns its audio. Use short event clips for moments in the fight, voice lines for successful hits, and one encounter track for the arena.

```text
config/clockwork-bosses/boss-templates/my_boss/
  sounds/
    spawn.ogg
    phase2.ogg
    death.ogg
    boss_music.ogg
    voice-lines/
      voice01.ogg
```

Use OGG Vorbis, lowercase ASCII filenames, and no spaces or directory paths. Clients receive the selected audio from the server; they do not need a separate resource pack or local copy. Run `/boss reload` after adding or replacing files.

## Event sounds

Set the filenames under:

- `sounds.spawn.file`
- `sounds.phase_change.file`
- `sounds.death.file`

An empty filename disables that event. Each event can also configure volume, pitch, and audible range.

The spawn sound plays once when the dormant boss activates and begins emerging. `/boss spawn` itself is silent. Initial health-phase assignment is not a transition, so it does not play the phase-change sound.

A phase can override `phases.<phase>.sounds.phase_change`. Null or omitted fields inherit the shared phase-change sound. An explicit phase filename takes precedence even if the file is missing; `""` mutes that transition.

Use **mono** clips for audio positioned at the boss and fading with distance. Stereo is accepted but lacks normal 3D positioning. A long clip stays at the position where playback started rather than following the boss.

Custom event and voice playback follows Minecraft's Master/Hostile sliders, pause/resume behavior, category volume changes, and applicable `/stopsound` commands. Vanilla Warden audio has its own `sounds.mob_volume`: **0–1**, default **0.25**. This includes the heartbeat; custom OGGs retain their separate settings.

## Attack voice lines

Put voice files directly in that template's `sounds/voice-lines/` folder. Discovery considers up to **64 valid filenames**, ignores subfolders, and happens on load/reload. An empty folder is silent.

The documented defaults are:

```json
{
  "voice_lines": {
    "enabled": true,
    "chance": 0.25,
    "volume": 1.0,
    "pitch": 1.0,
    "range": 32.0
  }
}
```

| Field | Range or meaning |
| --- | --- |
| `chance` | 0–1; `0.25` means a 25% roll. |
| `volume` | 0–4. |
| `pitch` | 0.5–2. |
| `range` | 1–128 blocks. |

Each successful melee or Sonic Boom hit rolls once while the boss's voice is idle. Failed/blocked hits and cancelled charges do not roll. Attacks during a busy voice are skipped.

There can be only one pending or playing voice per boss on a client, including decoding and pause. On a slow connection, at most the latest waiting voice is retained; it expires after **8 seconds** before transfer starts. Event sounds such as death remain independent.

Disabling voices prevents new lines and lets the current clip finish. An invalid selected clip is skipped until reload.

## Roar interludes

Roar lists live with their health phase. Their sound fields inherit the phase's `roar.sound`, then base `attacks.roar.sound`.

An empty roar filename uses the normal Warden roar. A custom filename with volume `0` gives a silent animation. See [Phases and subphases](Phases-and-Subphases) for sequencing.

## Encounter music

Place the track in the template's `sounds/` folder, then add or edit this root section:

```json
{
  "music": {
    "enabled": true,
    "file": "boss_music.ogg",
    "volume": 0.75,
    "loop": true,
    "fade_out_seconds": 2.0
  }
}
```

A blank filename disables music. Volume is **0–4**. Fade-out is **0–10 seconds**, default **2 seconds**; `0` stops immediately. Music can be mono or stereo because it plays evenly across the arena without distance attenuation.

Music starts on activation for players in the selected boss-bar arena. Late entrants join from the beginning, not a shared timestamp. Leaving, death, boss removal, and unload fade it out; disconnect stops it immediately. Dormant bosses do not play music.

Choose a channel in the GUI:

- `music`: follows the Music slider and is the fallback for missing/invalid values.
- `record`: follows Jukebox/Note Blocks.
- `master`: follows Master only.
- Other selectable native categories follow their own category behavior.

Every category follows Master. The selected channel affects live volume changes, category-specific `/stopsound`, and menu pause exemptions.

### Overlapping encounters and interruptions

One encounter track plays per client. The most recently entered ready encounter takes priority, with up to **16 overlapping requests**. Switching fades the previous track first. Vanilla ambient music is held during the boss track/fade, then resumes normal scheduling.

For the default music channel:

```text
/stopsound @s music
```

This clears encounter requests until re-entry or `/boss reload`. Device/resource reloads resume eligible cached music from the beginning.

## File limits

| Audio type | Maximum compressed size | Maximum duration |
| --- | --- | --- |
| Event and voice clips, including custom roars | 1 MiB minus 1 KiB | 30 seconds |
| Encounter music | 8 MiB minus 1 KiB | 10 minutes |

Event/voice files also have a **4,096-page OGG limit**, **128 KiB** limits on each comment/setup header, and bounded Vorbis structure checks. Client decoded event/voice audio is capped at **8 MiB** and **30 seconds**. Oversized tags, unusually complex structures, or checksum failures can cause rejection even when the file extension looks right.

Media uses **16 KiB chunks** with a **64 KiB in-flight window**. First-use downloads can arrive late on slow connections. Music streams through the native decoder rather than allocating a full decoded track, and keeps a four-file compressed cache.

For a ready-made starting point, copy `boss-sounds-example`. No music track is bundled. See [Templates and presets](Templates-and-Presets).
