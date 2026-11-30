# Troubleshooting

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current development checks

- **Long music is rejected as a voice clip:** choose Music before inspection,
  update the full/server and client to build.5, reselect/review and Confirm.
  The cap is still 8 MiB minus 1 KiB and 600 seconds; use OGG Vorbis.
- **Browse shows only folders and OGG:** that is the new audio filter;
  uppercase .OGG remains visible. An extension alone does not validate audio.
- **The wizard reset changed a list:** Phases/move-list resets restore that
  page's starting structure and related order/override data. Other pages stay.
- **An object cannot be hidden separately:** a continuous imported skinned
  mesh does not give every joint its own surface. Use separate mesh groups.
- **A particle seek is still preparing:** cold ground-collision seeks may take
  several bounded frames. The flat preview is not a loaded-world collision test.
- **The builder refuses build.5:** confirm the dev host and exact native
  version. The JAR still defaults to beta; use `testing_channel=development`,
  reload Workshop and obtain a fresh owner link. Don't bypass the gate.

See [audio import](Sounds-and-Music#current-development-audio-import),
[creation](Creating-a-Boss), [animation](Animation-Visibility-and-Opacity) and
[particles](Particle-Randomness-and-Ground-Collision).

## Staged beta: animation and project problems

If the animation won't open, check which model you're using: a saved Warden
setup or an imported GLB. Use its matching route and let the preview assets
finish loading. For a rig mismatch, check joint IDs, hierarchy, rest pose and
bind matrices. Renaming the file won't make those match. See
[saved models and animations](Saved-Models-and-Animations).

Save before converting or exporting. If the boss revision is stale, reopen
it. If the package changed, inspect it again. Choose an unused name for import,
and fix missing dependencies at the source; a similarly named destination
asset isn't a substitute. Keep project metadata in place instead of deleting
it to force a legacy fallback. See [portable boss projects](Portable-Boss-Projects).
These draft instructions have source/isolated evidence; final client acceptance
still needs its own check.

## Staged beta fixes for import recovery and effect editors

- If **Save** is disabled in a new boss draft, wait for the initial move
  catalog before trying the first save.
- An automatic attack animation duration above 12,000 ticks is rejected.
  Increase the playback speed or choose an explicit duration within the limit.
- If a clip fails model validation, select an animation for the boss's current
  body and revision. The boss-owned picker filters available clips.
- Photon is unsupported for this beta. Use a supported shader setup and compare with shaders off.

- If startup reports a boss import recovery conflict, keep the project files
  and journal together and record the error. Recovery checks file hashes and
  stops when it finds a later edit or a conflicting receipt.
- If export, inspect or import reports **Busy**, wait for capacity before
  retrying. Workshop returns HTTP `429` with a five-second retry hint.
- The dormant visual default particle size of `0.08` previously failed shared
  effect validation. The staged fix validates a separate harmless copy and
  preserves saved values that dormant visuals ignore.
- Secondary shape editors show controls for their own cues. To edit shared
  cues, use **Move controls & shared cues…** to return to the main shape.

## Skin library choices or resumed drafts look stale

On native build.23, the named picker appears when the texture is custom and
PNG storage is Library. Use **Library…** beside the filename. Another model's
skin, an owned part, an unavailable/deleted asset or an invalid filename is
not a usable Warden choice. Edit a managed skin through its asset workflow,
not by overwriting its generated PNG alias.

Resume the draft to refresh the server catalog hints while keeping your
unsaved fields and original conflict revision. If someone changed the boss
elsewhere, review the saved version first. Refreshing the catalog won't make
that old boss revision safe to overwrite.

## Local web previews or Apply fail

Let the model/equipment media finish loading. If a refresh fails, the reviewed
scene waits for a new source notification. Once repaired, it returns to the
retained tick and playback intent. Check a changed owner/model/revision
separately; don't bypass that review to get the preview running.

Invalid typed metadata blocks Apply. A sequence's changed shared revision,
link or parent also rejects stale Apply; retry a transient lookup or reopen
the current document. Camera or playback controls do not save assets. JSON
prop texture rendering requires Minecraft for this beta. See
[the preview guide](Previewing-Models-and-Effects) and [save scopes](Moves-and-Sequences#customize-a-linked-sequence-in-the-local-web-candidate).

<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Template update fails before reading a template

In development builds through **0.3.1-beta.4+build.6**, the expanded effect
schema can make `/boss template update` report **Could not prepare template
update: JSON is too deeply nested or complex**. The schema exceeds an older
value-count allowance; this does not mean your template is corrupt. Removing
template comments does not fix it because preparation has not read them yet.

**0.3.1-beta.4+build.7** gives the server-generated schema its own bounded byte
and value-count allowance. Update the server jar, use matching client/addon
builds, restart and retry the update command. Existing template/control limits
and backup behavior remain unchanged. Nested and overly complex JSON now
produce distinct errors. This is a development fix, separate from public 0.2.2.

## Build.14 moves: start with scope and timing

If a change appears on every linked boss, check whether you edited the shared
move. **Customize for this boss** needs a boss Save, while per-use options belong
to one sequence entry. Save/reload the right layer before testing again.

A continuously tracking cast keeps one player; it doesn't automatically switch
targets on loss. No eligible starting target skips it. Freeze-on-loss is
different from an explicit Refresh aim/Change target cue. An Effect preview
doesn't test player/wall collision. Check the enabled fuse/impact triggers and
the independent collider radius in the [fireball walkthrough](Making-a-Tracking-Fireball).
Native immunity can reject a blast after recent travel damage; it isn't cleared.

For mouth emission, match build.14 on server/client and test a new cast after a
scale change. Only mouth height/forward placement scales; particle dimensions,
speed and reach do not. The preview actor remains normal size. This isn't live
animation-bone tracking. [Moves](Moves-and-Sequences) and [Effects](Effects-API)
separate these controls and their limits.

Start with the basics: do your installed server and client builds match? Are you editing the active template you actually spawned? Is there an error in the server or client log? A preset, an unsaved draft, and a running fight can all have different settings.

## Known issues

- **Melee movement:** fixed in 0.2.0. Movement keeps the original wind-up;
  reach and visibility at impact decide whether damage can land. Native regressions
  pass. Retest chasing with a nonzero charge time in your multiplayer encounter.
- **Reported whole-skin color flash:** 0.2.0 restricts the tendril tint mask to
  native tendril UVs, removing confirmed opaque body/face coverage. Loaded client
  mask/model checks pass with tested EMF/ETF versions. A replacement model exposing
  the old full-atlas mask is a possible cause; the exact modpack frame has not been
  reproduced. Confirm in game that only the glow regions pulse.

## A player without the client mod disconnects near a boss

The older 0.1 jar sends extra Warden metadata that a client without Clockwork Bosses cannot decode safely. Stable 0.2.0 and beta.6 include recipient-specific filtering/native fallback. Confirm the installed server jar, and use matching builds on clients that install the core; `/boss reload` cannot update code. Real mixed-client login/latency checks remain separate from native fixtures. See [optional-client compatibility](Compatibility-and-Testing#development-source-optional-client-support).

With the new server source, players without the mod intentionally see a vanilla Warden and hear no custom file audio. They cannot open the editor. If a player has Clockwork Bosses installed, its build must still match the server; the fallback is not a repair for mismatched old client jars. Other mandatory mods and addons can still have their own client requirements.

## A player without the mod sees the Warden stay invisible after burrowing

Minecraft's native Warden keeps its digging and emerging animation states running. The Clockwork client clears them, but a player without the mod can keep seeing the Warden underground after the server has restored it.

The local current-dev and 0.2.2 source fix refreshes the tracked Warden only for viewers without the mod when it leaves either animation pose. This covers digging into emergence, normal completion and cancellation. It keeps the same server entity and encounter, and uses the existing native metadata filter.

**Private candidates compiled:** both core versions now have separate jars containing this change. Actual unmodded/mixed-client burrow checks remain pending. Use a server jar containing the fix and restart; `/boss reload` cannot install a code change. Previously published jars are unchanged.

## Commands are missing or denied

- Confirm Clockwork Bosses loaded on the server.
- Use `/boss`, not vanilla `/bossbar`.
- Check native game-master permission, normally operator level 2.
- Selector clicks recheck permission, even after the arrow has been issued.

## A template is not listed

- It must be a named folder under `config/clockwork-bosses/boss-templates/` with a `template.json` inside.
- Presets do not appear in the active-template list. Copy one with `/boss create preset <preset> <template>`.
- Use a valid lowercase folder name with no spaces.
- Run `/boss reload` after external edits or manual copies.
- If you're using an earlier development folder layout, move it to the current layout manually.

## I saved, but the boss did not change

Save writes the file. **Reload saved** applies saved templates to loaded bosses. Save first, then reload.

Also check that you edited the active template rather than its source preset. Preset edits affect future copies only.

Some behavior that's already in progress keeps its earlier settings. An already charging Sonic Boom uses its captured definition, and the last completed melee swing keeps its captured cooldown/recovery. See [Combat and targeting](Combat-and-Targeting).

## The editor rejects a save

- Check numeric ranges and descending health-phase cutoffs.
- A stale revision means another admin or external edit changed the file. Reopen and compare the newer settings.
- Sessions expire after 30 minutes and clear on disconnect; reopen the editor if needed.
- Invalid edits leave the previous file intact. The rolling `template.json.gui-backup` retains one prior version.

Extreme imported numbers may display in compact form. That doesn't make an out-of-range edit valid.

## The boss stays dormant

- AREA/radius activation needs an outside-to-inside crossing. Being inside at spawn does not trigger it.
- Redstone needs an off-to-on edge. Keep the pulse on for at least 10 ticks.
- Check dimension, region size, and saved emergence position.
- Trigger edits on reload reset the occupancy baseline; leave and re-enter for another test.
- Use `/boss activate <name>` to test manual activation separately.

## Boss bar or support is missing

- A dormant boss has no boss bar, and support starts only after activation.
- Activation and arena regions are separate unless you used the selector's final `true` option.
- Box limits are 256 blocks per axis; radius limits are 1–256 blocks and include height.
- Check the separate switches for Beacon effects, Fight health, and Reusable potion.
- Fresh default templates leave the Beacon effects master switch off. The six player-count presets enable it with only Regeneration I. Both enable fight health and the reusable potion.
- Older files missing those sections remain disabled.
- A full inventory can prevent the offhand potion gift.

Existing effects from potions, beacons, or other mods take precedence over area buffs, even when weaker. First-entry healing is once per encounter; re-entry, reconnect, and reload do not repeat it.

## The boss keeps its target or switches unexpectedly

Target hold time takes priority over attack-count rotation. Check `min_target_ticks`, `min_attacks`, `max_attacks`, and eligible alternatives.

`switch_chance: 0` does not disable forced rotation at `max_attacks`. If there's no eligible alternative, the boss keeps its current target. Blocked completed swings count; cancelled charges and rejected attempts do not.

For automatic follow range, set the base to 0 and clear positive phase overrides. Beam range remains independent. Invalid configured regions do not broaden the target pool.

## Sonic Boom will not fire nearby

Enabled melee has priority at close range and can cancel beam charging. Disable melee in the intended phase if you want close-range beams. Then check the captured beam range, line-of-sight requirement, charge time, and cooldown.

## A custom skin is missing

- Set `skin.type` to `custom` and use the exact lowercase filename.
- Put the PNG in that template's own `skins/` folder.
- Use a 128×128 vanilla Warden atlas, at most 512 KiB.
- Use a regular file, not a linked file or directory.
- Run `/boss reload` after replacing it.

Player skins use each client's Minecraft/Mojang lookup. If a preview fails, each refresh writes a warning to the client log. Check the live boss too; the alignment preview deliberately uses stronger glow.

## Sound or music is missing

- Use valid OGG Vorbis in the correct template-local folder.
- Check filename case, size/duration limits, enable switches, channel, volume, and client sliders.
- Empty event/music filenames disable playback. A missing explicitly selected phase sound does not fall back.
- Voice clips belong directly in `sounds/voice-lines/`; only successful hits roll, and a busy voice skips new rolls.
- First-use media may be delayed on a slow connection. Waiting audio can expire before transfer starts.
- Run `/boss reload` after adding or replacing files; invalid selected voices are skipped until reload.
- `/stopsound @s music` clears default-channel encounter requests until re-entry or reload.

Use mono for directional event/voice playback. Stereo files are accepted, but they won't have normal 3D positioning. See [Sounds and music](Sounds-and-Music) for the full limits.

## Shared music is silent in 0.2.2

- Match the installed 0.2.2 server/client jars and restart after replacing them. Unmodded fallback clients don't play custom file audio.
- Check **Sounds → Music → Source**. Library uses `config/clockwork-bosses/music/`; Template uses that template's `sounds/`. Identical names in the two folders aren't interchangeable, and there is no fallback.
- Choose a filename and enable music. Startup supplies missing `boss1.ogg` and `boss2.ogg` without overwriting administrator files, but selects neither automatically. If seeding failed, read the server's shared-music warning.
- Save the active template, reload saved settings, activate the encounter and enter its saved boss-bar arena. An unset box admits no listeners. The music update doesn't create or resize that arena.
- Keep Master and the selected music channel unmuted. Check file-validation diagnostics and the [Vorbis limits](Sounds-and-Music#shared-music-library-022).

If an older client shows raw `_documentation` controls, check its installed jar too. Matching 0.2.2 hides those transport fields; a configuration reload cannot change an older client.

## Darkness seems too weak, too far away, or slow to stop

Darkness centers on the actual boss position, including its underground offset. A small dormant radius may not reach players above it. There is no aura during emergence.

Disabling or changing the aura affects future refreshes. Existing Darkness expires naturally. Increasing the amplifier does not make it visually darker. Keep amplifiers at 0.

## Loot did not update

Check the Loot enabled switch, selected source, reward entries or server table ID, and the keep/replace-vanilla option. Save the active template, then Reload saved. Missing loot sections stay disabled; an omitted `source` uses the legacy table source.

Built-in entries are limited to 32. Check registered non-air item IDs, quantity bounds of 1–64, and chance units: 0–1 in the file, 0–100% in the GUI. See [Loot](Loot) for the field limits.

Basic entries grant default items; advanced enchantment/component editing is not in the 0.1 entry editor. Rewards run once on committed death, so test with an actual encounter death.

## Experimental addon actions are missing or stopped

These checks apply to the experimental API in stable 0.2.0 and beta.6; the old 0.1 jar has no API.

- Check the addon's exact core dependency in its jar metadata. Current example source pins the version used for compilation; rebuild it when changing the core. An API revision number alone does not promise binary compatibility.
- Install the action addon on the server and restart. Reloading templates cannot load a newly installed jar.
- Check its metadata entrypoint, registered ID and namespace. Duplicate/invalid registration or a failing entrypoint can prevent initialization.
- A missing action ID rejects template validation. Restore the addon or edit the template to use an available action; saved settings are not silently replaced with another mechanic.
- A recoverable runtime exception closes that action and attempts cleanup. It stays stopped until a transition or reload, so read the action error in the server log before retrying.
- An old execution cannot finish a new subphase after interruption. Phase changes, reloads and unloads intentionally cancel pending addon work.
- Burrow returns to its original surface if no eligible player or safe loaded destination is available. Check arena limits, standing-body clearance, hazards and target-assignment vetoes before treating fallback as a malfunction.

Use [Addon API](Addon-API) for the lifecycle and [Lightning addon walkthrough](Lightning-Addon-Walkthrough) to understand the example's warning, eligibility and cleanup.

## It works alone but not in the pack

When reporting a problem, include the Clockwork Bosses version, Minecraft/Fabric versions, mod list, steps that reproduce it, and relevant configuration/media warnings. For attack/support problems, turn on the bounded `/boss debug` capture, reproduce the problem, then turn it off again.

See [Compatibility and testing](Compatibility-and-Testing) for what was actually checked and what still needs a real multiplayer test.

## An addon reports a server-thread or integer-bound error

`Action context requires the server thread` means addon code used a live context from a worker or timer. Resolve players/entities and change game state on the server thread. Copy immutable settings or capture a UUID-based snapshot there before using data elsewhere.

`Whole-number action settings require 32-bit integer bounds` means the addon declared a range outside `integer(key)`'s supported values. The addon author needs to fix its setting definition. You can't repair that schema by changing a template.

Temporary action-owned entities intentionally cannot use portals or teleport across dimensions. This prevents native entity replacement from escaping cleanup. Ordinary entities retain their normal behavior, and same-world teleport is still available. A failed action remains stopped until a transition or reload; diagnose its logged error instead of expecting an automatic retry every tick.

## Workshop writes or login fail

Use [Workshop troubleshooting](Workshop-Troubleshooting) for unsupported versions, owner permission, channel selection, stale drafts, uncertain saves/uploads and reconnects. A Workshop outage does not stop boss fights.

## Testing-tool results or GUI are missing

The [Test Mod and Boss Observatory](Boss-Observatory-and-Test-Mod) are separate development work. Core installation alone does not add `/cwtest`, a testing profile or a finished GUI. Keep incomplete/unsupported tests labelled separately from passed scenarios.

</details>
