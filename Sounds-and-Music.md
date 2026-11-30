# Sounds and music

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current development audio import

Let's choose the category before choosing the file. Open **Sounds → Import…**,
set **Category: music** for a long track or **voice** for a short clip, then
Browse or drop one supported file into that armed import screen.

1. Browse through folders and choose an `.ogg` file. Uppercase `.OGG` is shown
   too; unrelated files are filtered from this sound/music Browse list.
2. Wait for inspection and read the detected asset/category. Nothing is
   installed merely by reviewing it.
3. Choose **Confirm import**, wait for the result, then reopen the saved library item.
4. Select that library reference on the boss and Save it. Reload saved settings
   separately for an encounter that is already loaded.

| Category | Existing compressed-byte ceiling | Existing duration ceiling |
| --- | --- | --- |
| Voice / short effects | 1 MiB minus 1 KiB protocol allowance | 30 seconds |
| Music | 8 MiB minus 1 KiB protocol allowance | 600 seconds / 10 minutes |

Use a complete mono/stereo **OGG Vorbis** file. Renaming Opus to `.ogg` won't
convert it. Build.5 keeps the limits above and fixes how inspection and
confirmation use the category, so Music won't get checked as a short Voice
clip. The server's shared audio store still does the full decoding and final
publication validation.

Changed your mind about the category? Select and inspect the file again;
changing it clears the review. If you aren't sure an upload finished, refresh
or reopen the library before retrying.

Update the **full/server JAR** along with the client. The companion can't fix
an old server's importer. The current dev web builder uses your chosen audio
category too, but raw Upload and reviewed Import independent copies save in
different ways. Both still have finite limits and final server decoding/publication checks.

Start in **Sounds** when you want to hear a clip, voice list or music playlist.
Preview, pause, replay or stop it there, then choose where it belongs on the
boss. Template, phase, move and sequence references each have their own scope. A filename-only sparse sequence override inherits its original
library source; explicit `source: null` resets the source. Portable export
includes and remaps the selected media. Focused build.11 native-companion checks
cover sequence override save/reopen and standalone effect audio. See
[Libraries](Libraries-and-Assets) and [portable projects](Portable-Boss-Projects).

## Native shared-clip filename choices

For supported event, voice and roar filename fields, choose Library as the
source before selecting a shared clip. The native filename choices come from
the server's available OGG catalog. A currently selected missing/unavailable
filename stays visible so you can correct it; it isn't silently replaced.

If the catalog won't load or a clip is invalid, read the diagnostic. Close
and reopen the editor when it asks you to refresh. A missing shared clip won't
use a template-local file just because the names match. Music and playlists
keep their own category and controls. The recorded sound-picker checks ran
headlessly; you'll still need to listen to the result.

<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Development beta.7 and later: music per phase

Phases can now override individual music settings or request silence. See
[Phase music and shader appearance](Phase-Music-and-Shader-Appearance) for
inheritance, transitions and a step-by-step setup. Public 0.2.2 is unchanged.

## Build.13 and later: archive-aware shared libraries

Build.14 retains the shared server roots `config/clockwork-bosses/sounds/`,
`music/` and `skins/`, separate from template-local media. Missing-only seeding
preserves administrator replacements. Template JSON keeps references, not a
copy of every shared file; move packages have their own supported dependency
export. Uploading media does not automatically select or publish a template.

Build.13's listing filters non-media archive/note entries before reading media:
sound/music catalogs consider `.ogg`, skin catalogs `.png`. A `death.ogg.bak`
isn't a live clip; `death_backup.ogg` is. A matching extension still has to pass
filename, regular-file, size and content checks—uppercase/invalid media isn't
silently treated as a good file. Listing remains bounded and doesn't recursively
open archives. Managed quotas and backup limits still apply.

Owner/revision/reference-impact checks, backups and in-use deletion refusal
remain. Library replacement is a shared server operation; template draft uploads
remain isolated until Publish. If the list fails, inspect the exact invalid-file
or capacity message instead of repeatedly retrying a mutation. Stable 0.2.2
guidance below is separate from these later listing changes.

Give your boss some personality! Each template can have event sounds for moments in the fight, voice lines when it lands a hit, and one music track for the arena.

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

Use OGG Vorbis with lowercase ASCII filenames and no spaces or directory paths. The server sends the selected audio to clients, so players don't need a separate resource pack or their own copy of each file. Run `/boss reload` after adding or replacing files.

## Event sounds

Set the filenames under:

- `sounds.spawn.file`
- `sounds.phase_change.file`
- `sounds.death.file`

Leave the filename empty to disable that event sound. You can also set its volume, pitch, and audible range.

The spawn sound plays once when the dormant boss activates and begins emerging. `/boss spawn` itself is silent. Initial health-phase assignment is not a transition, so it does not play the phase-change sound.

A phase can override `phases.<phase>.sounds.phase_change`. Null or omitted fields inherit the shared phase-change sound. An explicit phase filename takes precedence even if the file is missing; `""` mutes that transition.

Use **mono** clips for audio positioned at the boss and fading with distance. Stereo is accepted but lacks normal 3D positioning. A long clip keeps playing from the position where it started, so it won't follow a moving boss.

Custom event and voice playback follows Minecraft's Master/Hostile sliders, pause/resume behavior, category volume changes, and applicable `/stopsound` commands. Vanilla Warden audio has its own `sounds.mob_volume`: **0–1**, default **0.25**. This includes the heartbeat; custom OGGs retain their separate settings.

## Automatic spatial distance (0.2.beta.3)

New templates and bundled presets use `range: 0` for activation/spawn,
phase-change, death, voice-line and custom-roar audio. Zero means the arena's
radius or full 3D box diagonal, using inclusive lengths `max - min + 1`.
The source is `boss_bar.visibility_area`, not the activation trigger. The server
resolves this when a sound triggers, before media delivery. No usable arena in
the boss's dimension falls back to 32 blocks; playback is bounded to 1–512.

Positive manual distances keep their meaning. Older omitted/null base ranges
still mean 32, including what the native editor displays. Phase and legacy roar
null/missing overrides inherit; an explicit 0 chooses automatic distance.
Registered core roar `action_settings.range` uses its own declared default 0
when omitted or null. Legacy inherited roar lists omitted everywhere keep 32.

This is attenuation around the sound's starting position, not a strict arena
membership filter. A boss outside a fixed box or underground can put an edge
listener outside the sphere; nearby non-participants can hear clips. Encounter
music continues to use arena membership. Install matching updated client/server
jars; old clients can retain their previous 128-block attenuation cap.

Offline compilation, 189 focused distance assertions and the existing
5,216-assertion regression suite passed. Independent schema validation also
accepted 14/rejected 11 existing fixtures and accepted 28/rejected 18 added
audio-distance cases. This core update is packaged separately;
no new in-game audio/latency test or server/client installation was performed.
Those are historical checks from the initial spatial-audio update, now included in stable 0.2.0. The Workshop is separate from the mod and uses the connected schema/capabilities; real audio and latency checks remain separate.

## Attack voice lines

Put voice files directly in the template's `sounds/voice-lines/` folder. The mod finds up to **64 valid filenames** when it loads or reloads the template, ignoring subfolders. Leave the folder empty if you don't want voice lines.

These are the default settings:

```json
{
  "voice_lines": {
    "enabled": true,
    "chance": 0.25,
    "volume": 1.0,
    "pitch": 1.0,
    "range": 0.0
  }
}
```

| Field | Range or meaning |
| --- | --- |
| `chance` | 0–1; `0.25` means a 25% roll. |
| `volume` | 0–4. |
| `pitch` | 0.5–2. |
| `range` | 0 = automatic arena distance; positive = manual blocks, maximum 512. |

Each successful melee or Sonic Boom hit gets one chance to play a voice line, as long as the boss isn't already speaking. Failed/blocked hits and cancelled charges don't roll, and attacks during a busy voice are skipped.

Each client allows only one pending or playing voice per boss, including while decoding or paused. On a slow connection, at most the latest waiting voice is retained; it expires after **8 seconds** before transfer starts. Event sounds such as death remain independent.

Disabling voices prevents new lines and lets the current clip finish. An invalid selected clip is skipped until reload.

## Roar interludes

Roar lists live with their health phase. Their sound fields inherit the phase's `roar.sound`, then base `attacks.roar.sound`.

An empty roar filename uses the normal Warden roar. A custom filename with volume `0` gives a silent animation. See [Phases and subphases](Phases-and-Subphases) for sequencing.

## Encounter music

For template-local music, place the track in the template's `sounds/` folder, then add or edit this root section. In 0.2.2, omitted or null `music.source` keeps this original source:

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

Music starts on activation for players in the selected boss-bar arena. Players who arrive late hear the track from the beginning; they don't join at a shared timestamp. Leaving, death, boss removal, and unload fade it out; disconnect stops it immediately. Dormant bosses do not play music.

Choose a channel in the GUI:

- `music`: follows the Music slider and is the fallback for missing/invalid values.
- `record`: follows Jukebox/Note Blocks.
- `master`: follows Master only.
- Other selectable native categories follow their own category behavior.

Every category follows Master. The selected channel affects live volume changes, category-specific `/stopsound`, and menu pause exemptions.

### Shared music library (0.2.2)

Want several bosses to use the same song? Keep one copy in `config/clockwork-bosses/music/` and select **Library** as the source. On startup, 0.2.2 validates and copies bundled `boss1.ogg` and `boss2.ogg` only when each file is missing. It preserves existing administrator files and selects no track automatically.

1. Install matching 0.2.2 jars on the server and modded clients, then restart.
2. Open `/boss template edit <template>`, choose **Sounds → Music**, set **Source** to **Library**, and select a filename.
3. Enable music, **Save**, then **Reload saved** for loaded bosses. Activate the encounter and enter its configured boss-bar arena with Master and the selected sound channel unmuted.

This partial object selects one bundled song:

```json
{
  "music": {
    "enabled": true,
    "source": "library",
    "file": "boss1.ogg",
    "volume": 0.75,
    "channel": "music",
    "loop": true,
    "fade_out_seconds": 2.0
  }
}
```

`music.source` accepts `template` or `library`. Template uses that template's `sounds/` folder; Library uses the shared `music/` folder. A missing/null source means Template. You can have the same filename in both folders and get two different songs. The mod only uses the selected source: a missing or invalid library track reports a problem instead of borrowing a different song. Leave the filename blank to disable music.

The existing saved boss-bar arena still decides who hears it. An unset box admits no listeners; music selection doesn't fill in arena bounds. Volume, channel, looping and fades remain per-template settings. Unmodded fallback clients hear no custom file audio.

The library allows **64 files / 64 MiB**. Each track must be mono/stereo OGG Vorbis at **8–96 kHz**, at most **8 MiB minus 1 KiB / 10 minutes**. Opus is not accepted. Use lowercase, path-free OGG filenames and avoid reserved device names.

Templates, presets, drafts and JSON exports keep a reference to a library song, without copying the song itself. If you're backing up or moving a server, include the shared folder separately. Replacing a track can affect every template that uses it. Workshop replacement backups go in `config/clockwork-bosses/music-backups/`.

In supported Workshop 0.2.4, sign in from your 0.2.2 server and open **Music Library**. **Use in open template** changes the open template's source/file fields; **Save draft → Publish draft → /boss reload** applies that choice to an existing boss. Local Play only previews audio.

Library uploads, replacements and deletions change the shared files on the server as soon as you confirm them. Saving and publishing a template draft are separate steps. You need server-owner access to manage these files. Check the complete list of references and the current revision before confirming; replacements need backups, and you can't delete an in-use track. If the library has changed, Refresh and review it again. Selecting an existing song in the native editor only needs ordinary template-edit permission; it doesn't give you global music management.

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

Event/voice files also have a **4,096-page OGG limit**, **128 KiB** limits on each comment/setup header, and bounded Vorbis structure checks. Client decoded event/voice audio is capped at **8 MiB** and **30 seconds**. A file can still be rejected for oversized tags, unusually complex structures, or checksum failures, even if it has the right extension.

Media uses **16 KiB chunks** with a **64 KiB in-flight window**. First-use downloads can arrive late on slow connections. Music streams through the native decoder rather than allocating a full decoded track, and keeps a four-file compressed cache.

For sample event and voice clips, copy `boss-sounds-example`. In 0.2.2, `boss1.ogg` and `boss2.ogg` are bundled separately for the shared music library; no track is selected by default. See [Templates and presets](Templates-and-Presets).

## Connected Workshop audio

With a supported server login, the Workshop can list/play server sounds and upload template-local OGG files into a draft. Shared-library uploads are separate global operations, as described above. A local browser preview is not an upload. Save the draft, publish successfully, then run `/boss reload` for bosses already spawned.

Draft event/voice uploads allow at most **1 MiB minus 1 KiB / 30 seconds**; music allows **8 MiB minus 1 KiB / 10 minutes**. Filenames must be path-free lowercase OGG basenames, and the server validates the decoded content. Use mono for positional clips. See [Workshop](Workshop#drafts-and-media) for backups and publication, or [Workshop troubleshooting](Workshop-Troubleshooting) if a capability is missing.

## Development source: interrupted music delivery

Skin transfers take priority when a player’s bounded media queue fills. If this removes waiting music, the transport now cancels that playback request and returns its listener to a retryable state. The existing arena-membership scan retries once capacity is available; no new tick task or unbounded queue is added. Replacement attempts have separate ownership, so cancelling an older queued delivery cannot stop a newer one. This local source change is not published.

### Development source: a full client audio pool

If Minecraft has no streaming channel available, encounter music waits 100 milliseconds before retrying, increasing to at most two seconds between attempts. The cached file’s content and Vorbis validation are reused; unattached decoders are still closed. Acquiring a channel or reloading the audio device resets the delay. Invalid audio and actual scheduling failures retain their existing stop behavior. This source change is not published.

### Development source: shared Vorbis header guard

Native sound/music decoding and Workshop uploads now use one pure Vorbis header allocation guard. Their existing facades and individual file-size, duration, channel, and sample-rate policies remain separate. Header validation still rejects excessive metadata, codebooks, and residue allocations before decoder allocation. This refactor is local source and has not been published.


## Beta.12: voice lines and explicit roars

These core features require **0.3.0-beta.12 on server and modded clients**. They are not added to the released 0.2.2 core. The 0.2.2 addon pack contains the combat changes only.

Every subphase has an optional `voice_line` object next to `type` and `action_settings`. Its file is a lowercase OGG Vorbis basename in that template's `sounds/` folder, separate from the random hit `sounds/voice-lines/` catalog. The cue is attempted once when the action starts, not once per target/strike/volley. Blank `file` disables it. `volume` is 0-4 (default 1), `pitch` 0.5-2 (default 1), and `range` 0-512 (default 0, automatic arena sound distance). Missing/null values use these declared defaults, not parent-phase values.

```json
{
  "type": "clockwork_lightning_example:lightning",
  "voice_line": {"file": "lightning.ogg", "volume": 1, "pitch": 1, "range": 0},
  "action_settings": {"target_mode": "random", "target_count": 2, "strike_count": 3}
}
```

The cue uses the existing validated audio cache, native volume controls and bounded media delivery. It shares the boss's one-voice gate: a boss already speaking skips a new cue rather than overlapping. Pending file/delivery work is cancelled when its action closes; a clip already playing may finish. No filesystem read or directory scan runs in the action's tick.

Automatic **Roar between** controls and interludes are removed in beta.12. Add an explicit **Roar** subphase wherever it belongs in the sequence, then set **Action settings -> Sound filename**, volume, pitch and range. A blank roar filename keeps the native roar. Legacy `roar_between_subphases` and separate `roars` data are preserved on save/export but ignored by this beta; they are not silently converted or deleted. Existing 0.2.2 behavior is unchanged.

Native editor definitions and the exported schema include these fields. The separately hosted beta Workshop needs the matching schema, controls and compatibility metadata before it can be claimed ready for beta.12; its handoff is prepared separately. No website deployment is part of this source update.

This section describes an uncommitted beta.12 candidate. Earlier published-version behavior and historical checks elsewhere on this page apply to their original versions. Current compilation/package evidence and unrun native acceptance are recorded with the candidate.


## Beta.12 candidate: shared event and voice clips

The new full/client pair adds **Template / Library** sources for spawn, death,
phase changes, action voice cues and explicit Roar sounds. Missing/null source
keeps template-local behavior. Phase-change source and filename inherit
independently. A missing library clip never borrows a same-named template file.

Nine included clips seed missing-only into `config/clockwork-bosses/sounds/`:
`spawn.ogg`, `death.ogg`, `phase2.ogg`, `phase3.ogg`, `phase4.ogg`, and
`line1.ogg` through `line4.ogg`. New sound-example presets reference these files;
installed preset/template JSON and existing local audio are preserved. Existing
local sounds continue to work. Music remains in its separate `music/` library.

Random hit voices are selected **per boss**, using `voice_lines.source` and an
explicit `voice_lines.files` list of at most 64 distinct lowercase OGG filenames.
With Library, only selected files play; an empty list is silent. With Template,
a nonempty list selects files under that template's `sounds/voice-lines/`, while
an empty/missing list retains directory scanning. Uploading a library clip never
changes another boss's voice pool. For example:

```json
{"voice_lines":{"enabled":true,"source":"library","files":["line1.ogg","line3.ogg"],"chance":0.25}}
```

The native editor exposes these sources and library filename choices. Its voice
list accepts comma-separated filenames; **Add** selects a server clip, and
editing the list removes entries. Save preserves your selected values; reload
applies them to loaded fights. A common action cue plays once per action,
regardless of targets/strikes, using the existing one-voice gate.

Short clips keep the 1 MiB minus 1 KiB / 30 second Vorbis limit, mono/stereo at
8–96 kHz. The shared sound library allows 64 files / 64 MiB, within the combined
managed-audio quota. Owner-only library writes require current revisions and
complete reference impact; replacements/deletes retain raw backups in
`sounds-backups/`. In-use clips cannot be deleted. Missing bundled names seed
again on server initialization. Back up the library separately from JSON exports.

Matching beta Workshop work adds **Sound Library**, previews and an upload
destination choice between library and template draft. Capability checks keep
older jars on existing controls. Website delivery and acceptance are tracked
separately; opening the old voice/Roar update does not prove this feature.

Use the exact new full/client pair; earlier private beta.12 jars can lack the
negotiated library-sound channel. Full/client compilation and package inspection
passed. Native Save, game audio/listening and new library regression acceptance
are pending; existing 0.2.2 release behavior is unchanged.


### Shared-sound beta Workshop available

The matching **0.3.0-rc.10** beta site now includes Sound Library and upload
destinations for Shared Library or Selected Template Draft. Use the paired
new beta.12 server/client jars, then reopen `/boss workshop open`. Choose a
per-boss voice list, Save draft, Publish draft and `/boss reload` to apply it.
Library writes are immediate global operations; draft uploads remain isolated
until publication. Existing voice pools never absorb new library uploads.

Isolated API/SDK uploads, rendered file-picker uploads for both destinations,
and rendered Save/Publish passed. Library uploads preserved each boss's selected
voice pool; draft uploads remained isolated until publication. Real hosted-owner
use and native Minecraft/editor/audio acceptance still need human checks. [Qualification details](Compatibility-and-Testing#subsequent-shared-sound-workshop-qualification).


## 0.3.1 development: refreshed voice recordings

In **0.3.1-beta.2 development**, fourteen exact supplied recordings plus the three
retained phase cues make a 17-clip shared sound bundle: `cannotdefeat.ogg`, `death.ogg`,
`killyou.ogg`, `laser.ogg`, `needalight.ogg`, `over9000.ogg`, `shocking.ogg`,
`sigh.ogg`, `smellyou.ogg`, `touchgrass.ogg`, `villagers.ogg`, `wardensmash.ogg`,
`wither.ogg`, `zombies.ogg`, and the retained `phase2.ogg`, `phase3.ogg`,
`phase4.ogg`. The old `line1.ogg`–`line4.ogg` and `spawn.ogg` bundle no longer
ships, and the bundled `death.ogg` contains the new recording. The three phase
clips and two boss music tracks are unchanged. Supplied recordings keep their
original bytes; build checks are not human listening acceptance.

The new sound example leaves spawn audio blank, uses the new `death.ogg`, keeps
the phase cues, and selects `cannotdefeat.ogg`, `killyou.ogg`, `smellyou.ogg` and
`touchgrass.ogg` for random hit voices. Other recordings are available for the
owner to select as action, event or random-hit cues; adding a library file does
not automatically select it in existing fights.

Existing server files still win over bundled defaults. A jar update does not
replace an existing `death.ogg` or delete old library clips. Use the Sound
Library's confirmed replacement to upload the new `death.ogg`; it reviews
references and creates a backup. Change saved/running references before deleting
retired clips. Installed templates/presets are preserved. New absent clips seed
at server initialization. The matching development Workshop supports this
beta.2 authoring flow, while stable 0.2.2 and beta 0.3.0 keep their own guidance.
Use matching full or companion client jars, never both client variants. No live
Minecraft installation was changed by the delivery or this documentation review.

</details>
