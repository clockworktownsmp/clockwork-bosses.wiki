# Troubleshooting

Start with matching 0.1 jars, the active template you actually spawned, and the server/client logs. A preset, an unsaved editor draft, and a running encounter can legitimately contain different settings.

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
- Earlier development folder layouts need manual migration.

## I saved, but the boss did not change

Save writes the file. **Reload saved** applies saved templates to loaded bosses. Save first, then reload.

Also check that you edited the active template rather than its source preset. Preset edits affect future copies only.

Some in-flight behavior is deliberately retained. An already charging Sonic Boom uses its captured definition, and the last completed melee swing keeps its captured cooldown/recovery. See [Combat and targeting](Combat-and-Targeting).

## The editor rejects a save

- Check numeric ranges and descending health-phase cutoffs.
- A stale revision means another admin or external edit changed the file. Reopen and compare the newer settings.
- Sessions expire after 30 minutes and clear on disconnect; reopen the editor if needed.
- Invalid edits leave the previous file intact. The rolling `template.json.gui-backup` retains one prior version.

Extreme imported numbers may display in compact form. That does not make an out-of-range edit valid.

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

`switch_chance: 0` does not disable forced rotation at `max_attacks`. Conversely, no alternative means the current target stays. Blocked completed swings count; cancelled charges and rejected attempts do not.

For automatic follow range, set the base to 0 and clear positive phase overrides. Beam range remains independent. Invalid configured regions do not broaden the target pool.

## Sonic Boom will not fire nearby

Enabled melee has priority at close range and can cancel beam charging. Disable melee in the intended phase if you want close-range beams. Then check the captured beam range, line-of-sight requirement, charge time, and cooldown.

## A custom skin is missing

- Set `skin.type` to `custom` and use the exact lowercase filename.
- Put the PNG in that template's own `skins/` folder.
- Use a 128×128 vanilla Warden atlas, at most 512 KiB.
- Use a regular file, not a linked file or directory.
- Run `/boss reload` after replacing it.

Player skins depend on each client's Minecraft/Mojang lookup. Preview failures write an actionable client-log warning per refresh. Check the live boss separately from the alignment preview's stronger glow.

## Sound or music is missing

- Use valid OGG Vorbis in the correct template-local folder.
- Check filename case, size/duration limits, enable switches, channel, volume, and client sliders.
- Empty event/music filenames disable playback. A missing explicitly selected phase sound does not fall back.
- Voice clips belong directly in `sounds/voice-lines/`; only successful hits roll, and a busy voice skips new rolls.
- First-use media may be delayed on a slow connection. Waiting audio can expire before transfer starts.
- Run `/boss reload` after adding or replacing files; invalid selected voices are skipped until reload.
- `/stopsound @s music` clears default-channel encounter requests until re-entry or reload.

Use mono for directional event/voice playback. Stereo acceptance does not give it normal 3D positioning. See [Sounds and music](Sounds-and-Music) for the full limits.

## Darkness seems too weak, too far away, or slow to stop

Darkness centers on the actual boss position, including its underground offset. A small dormant radius may not reach players above it. There is no aura during emergence.

Disabling or changing the aura affects future refreshes. Existing Darkness expires naturally. Increasing the amplifier does not make it visually darker. Keep amplifiers at 0.

## Loot did not update

Check the Loot enabled switch, selected source, reward entries or server table ID, and the keep/replace-vanilla option. Save the active template, then Reload saved. Missing loot sections stay disabled; an omitted `source` uses the legacy table source.

Built-in entries are limited to 32. Check registered non-air item IDs, quantity bounds of 1–64, and chance units: 0–1 in the file, 0–100% in the GUI. See [Loot](Loot) for the field limits.

Basic entries grant default items; advanced enchantment/component editing is not in the 0.1 entry editor. Rewards run once on committed death, so test with an actual encounter death.

## It works alone but not in the pack

Record the Clockwork Bosses version, Minecraft/Fabric versions, mod list, exact reproduction steps, and relevant configuration/media warnings. Use the bounded `/boss debug` capture when investigating attack/support compatibility, then turn it off after reproducing the problem.

See [Compatibility and testing](Compatibility-and-Testing) for what was actually checked and what still needs a real multiplayer test.
