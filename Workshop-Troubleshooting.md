# Workshop troubleshooting

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current development is not yet admitted by the builder

The supplied native beta.17 build.5 is newer than both hosted declarations.
Dev admits beta.8 build.2; beta Workshop rc.3 admits beta.13 builds 23/24.
An unsupported-version message is expected for beta.17. This documentation
publication does not change it. Use the native editor and keep the installed
server's state intact; don't change identities or bypass the gate to force it.
Older recovery/login steps below keep their original admitted-version scope.

The reference below retains earlier version-specific details. For this beta's
current editor and transferable assets, start with [Libraries](Libraries-and-Assets),
[the editor](In-Game-Editor) and [portable boss projects](Portable-Boss-Projects).
Use the installed build's schema, action catalog and permission checks when
authoring or integrating an addon. The action API remains experimental and
requires exact-core compatibility. [Testing](Compatibility-and-Testing)
records the current beta evidence and its limits.


<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Development build.14 checks

- Confirm your exact full server build, one matching full/companion client,
  matching optional addons and the deliberately selected dev origin. The current
  dev declaration admits builds 12/13/14; production/beta aren't interchangeable.
- Apply updates the open move/boss draft. Save shared move changes the library;
  Customize for this boss needs a boss Save. Browser Save draft isn't Publish,
  and Publish doesn't reload an already running boss.
- With a tracking move, preview collisions aren't authoritative. Check movement,
  detonation triggers, fuse clock and collider separately in a disposable fight.
- A media list may ignore archive notes but still refuse invalid `.ogg`/`.png`
  names, oversized or nonregular media and exhausted limits. Read the exact
  failure; don't bypass owner/revision/backups or blindly replay a failed write.

See [current channel and workflow guidance](Workshop#build14-development-workshop)
and [Moves and sequences](Moves-and-Sequences). Older checkpoint limits below
aren't a new diagnosis of the current development build.

## Unreleased beta.12: server catalogs and larger encounters

**Old names remain after deleting template folders:** check the source. The
candidate separates **Active templates** from **Server drafts**. Drafts live
independently and remain available for recovery. Refresh replaces the active
list; it does not delete drafts or files.

**Presets differ from the server:** the matching candidate's **Server presets**
reads the installed preset folders, including custom presets. **Bundled examples**
means an offline/legacy connection. A supported catalog failure reports an error.
Check the selected server, paired core/website and fresh owner login. A refreshed
older hosted UI cannot acquire a source change that has not been deployed.

**Addon fields are missing:** the matching candidate imports the schema from the
connected server automatically. That schema reflects the addons registered on
that server. Older connections may still need the explicit exported-schema import.
An imported unknown action remains preserved; a schema does not install an addon.

**The native editor says a preset is too large:** the previous form cap was only
65,536 characters. The new source allows 896 KiB UTF-8 of expanded form data and
4 MiB template files, including comments. Update the server and the full or
companion client together. Older clients get an update message for large forms.
Save still uses a bounded scalar patch: save smaller groups of edits if a single
patch exceeds 24,000 bytes/512 fields. The 16-phase/16-subphase limits stay intact.

The matching beta.12 jars compiled and passed focused core/API regressions
and native Linux integrated Save/reopen with 16 phases and 16 subphases each:
both preset and active template, all 256 subphases edited, two Save batches.
Node editor/relay checks passed. Windows, remote multiplayer, audio and hosted
real-owner acceptance remain pending. Website changes remain local; refreshing
the hosted page cannot install an undeployed change. Historical checks below
cover their earlier candidates.

The native form validator now permits 65,536 nodes instead of 4,096, so
supported 16-by-16 encounters can Save. Byte, nesting, phase-count and
per-Save patch guards remain; this is not an unlimited document budget.

Having trouble logging in, saving, publishing, or uploading files? Start here. Before refreshing or opening another template, use **Download JSON** to keep a copy of your edits. The server handles saved files and validation, but unsaved changes and previews are still in your browser. If the relay goes down, your fights keep running.

## Login does not open

Run `/boss workshop open` in Minecraft. You'll need native owner permission, normally operator level 4, and an online-mode server with Workshop access enabled. Permission to edit bosses doesn't automatically give you Workshop access. You also can't generate a player login from the console.

Your login link works once and expires after two minutes. After restarting Minecraft, get a fresh link; the old links and sessions won't work. You can use `/boss workshop logout` to revoke your links and sessions, even during an outage. Don't share your login link.

The server needs outbound TLS on port 443; no additional inbound web port or separate companion jar is required. [Workshop setup](Workshop#upgrade-and-settings) explains the canonical settings.

## Shared Music Library is missing or a track cannot be selected

Production Workshop 0.2.4 supports core 0.2.0/0.2.1/0.2.2. To manage shared music, you also need a connected **0.2.2** server that advertises music support and an owner login from that server. Opening the website by itself won't give you its files. Check the installed server jar, selected origin and session. After changing a jar, restart and get a fresh login.

If the library rejects a change because its revision or reference impact has changed, Refresh and review the new impact before confirming again. You can't delete a track that's in use. Confirmed library writes change the shared files straight away; template-local sound uploads stay in draft media. **Use in open template** still needs **Save draft → Publish draft**, then `/boss reload` for an already loaded encounter. See [the music guide](Sounds-and-Music#shared-music-library-022).

## The website reports an unsupported version

Check the mod version, selected channel/origin, and compatibility message in server status. Then check that site's `build-info.json`. The website has its own version number, so look for explicit support for your installed mod version.

For stable core, the separate 0.2.4 publication receipt records production support for **0.2.0, 0.2.1 and 0.2.2**. The October 16 beta checkpoint is hosted beta **0.3.0-rc.7**, supporting **beta.9**, **beta.6**, **beta.5**, **beta.4**, **beta.3** and **0.2.0**. The rc.5 texture restoration remains an earlier checkpoint. The earlier rc.3 checkpoint excluded beta.6; that is historical now. If writes are still blocked, check the selected origin, exact installed version and reported reason rather than bypassing the gate. Installing a jar alone cannot update a website. Standalone Import/Download remains available for local recovery.

Unsupported writes/autosave stay paused. Login/logout and permitted authenticated downloads/previews remain available for recovery. Beta/dev missing or invalid metadata does not fall back to a production host. See [Versions and release status](Versions-and-Release-Status).

Website support doesn't install or restart a Minecraft jar. The beta.9 core has its own committed rebuild and isolated checks; website deployment doesn't install it on your server. API and compatibility checks don't replace real-owner live browser Save/Publish, an authenticated Minecraft login or a multiplayer test.

## Save succeeded, but the boss has not changed

**Save draft** stores the server draft. **Publish draft** validates and commits that saved draft and its media. **`/boss reload`** applies saved settings/media to already spawned bosses. Wait for each successful result before the next step.

Publishing uses the saved draft, so save your browser changes first. It also doesn't reload a running fight. Beta.6 refreshes autocomplete after publishing; stable 0.2.0–0.2.2 and older betas need a manual reload for the name list too. Be careful with the command: `/boss workshop reload` reloads the connection settings, not your bosses.

## Active template changed or a stale edit is rejected

Another admin, the native editor, a hosting panel or spawn/arena commands may have changed the active document after your draft was loaded.

1. Download JSON to preserve browser edits.
2. Load and review the **Active** version under Saved templates.
3. Reapply only the intended fields, preserving newer spawn and arena coordinates.
4. Save draft successfully, publish successfully, then reload bosses if needed.

An old download can bring old spawn and arena coordinates back with it. The revision check is there to protect newer changes. Review them, and don't force an old draft over newer work.

## A save or publication has an uncertain result

If a save fails or its result is unclear, approval to publish the older draft is cleared. If you change something while the confirmation is open, you'll need to save again too. Reopen the saved draft and Active version before retrying so you know what actually made it to the server.

A temporary reconnect won't repeat an interrupted save, upload or publish request for you. It may keep your session, but restarting, disabling access or changing the origin revokes it. Get a new login when needed.

## Sound upload or preview is missing

Upload support comes from the server opened by your login link and its schema/capabilities, as well as the matching website UI. A new core jar does not update the hosted UI. Confirm which server the link accesses.

Choosing a file for a local preview doesn't upload it. When you're connected to the server, template-local OGG uploads go into the draft's media folder. Those active files only change after you successfully publish. Music Library uploads/replacements/deletions are separate global writes when confirmed.

Event sounds and voice lines are limited to **1 MiB minus 1 KiB / 30 seconds**. Music is limited to **8 MiB minus 1 KiB / 10 minutes**. Use lowercase OGG filenames without a path, and make sure the audio is actually OGG Vorbis. Renaming an MP3 to `.ogg` won't convert it! Use mono for normal positional playback.

If a reconnect interrupts an upload, review the saved draft before retrying. [Sounds and music](Sounds-and-Music) covers folders/playback; [Workshop](Workshop#drafts-and-media) covers validation and backups.

## The vanilla preview has no texture

Beta **0.3.0-rc.5** restores the four Warden PNGs. If an older beta tab still shows the neutral fallback, Download JSON first to keep unsaved edits, then refresh. The publisher checked a fresh page displaying **Vanilla Warden texture.** and the textured model. If it still fails, check which host/build is open and whether its texture requests succeed.

This browser preview fix doesn't change the core's in-game skin/rendering behavior or prove Minecraft gameplay compatibility. For a future beta upload, public-source preparation alone excludes those textures: the publisher needs the private overlay. Keep the PNGs and private capture out of wiki/GitHub.

## The wrong channel opens

Version spelling and Git branch names do not select a host. An explicit testing channel takes priority; otherwise an existing `relay_url` remains pinned. Build-channel selection applies only when enabled by the settings, and legacy files retain their stable default.

Testing origins use separate identities. Use a separate test server/world/configuration and a fresh login for the deliberately selected host. Do not copy the production identity to another origin or expect unavailable beta metadata to redirect to production. [Workshop channels](Workshop#beta-preview-explicit-workshop-channels-030-beta4) explains the precedence.

## What to include in a report

Include your mod version, website version/build, selected channel, roughly when it happened, what you were doing, and the exact error. Tell us whether the saved draft or Active version changed. Logs help, but remove private login links, keys, cookies, and tokens before sharing them. If you tested locally, say so; a local test doesn't confirm the same thing works through a signed-in cloud session.

</details>
