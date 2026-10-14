# Workshop troubleshooting

Use this when login, saving, publishing or media work fails. Keep a Download JSON copy of browser edits before refreshing or switching documents. The core owns server files and validation; the browser owns its unsaved fields and previews. A relay outage pauses browser access while encounters continue.

## Login does not open

Run `/boss workshop open` in Minecraft with native owner permission, normally operator level 4, on an online-mode server with Workshop access enabled. Ordinary boss permission nodes do not grant Workshop ownership. Console cannot issue a player login.

The private link is one-use and expires after two minutes. Restarting Minecraft invalidates links/sessions, so request a fresh link. Use `/boss workshop logout` to revoke your own links and sessions, including during an outage. Keep links private.

The server needs outbound TLS on port 443; no additional inbound web port or separate companion jar is required. [Workshop setup](Workshop#upgrade-and-settings) explains the canonical settings.

## The website reports an unsupported version

Read the installed mod version, selected channel/origin and compatibility reason in server status. Check the selected host's `build-info.json`; website and mod versions are independent, and the installed version must be explicitly supported.

At the last verified checkpoint, hosted beta 0.3.0-rc.3 excluded core beta.6. Installing the jar or changing its version label cannot update the website or bypass its gate. Use standalone Import/Download for local recovery while waiting for a tested compatible release.

Unsupported writes/autosave stay paused. Login/logout and permitted authenticated downloads/previews remain available for recovery. Beta/dev missing or invalid metadata does not fall back to a production host. See [Versions and release status](Versions-and-Release-Status).

## Save succeeded, but the boss has not changed

**Save draft** stores the server draft. **Publish draft** validates and commits that saved draft and its media. **`/boss reload`** applies saved settings/media to already spawned bosses. Wait for each successful result before the next step.

Publication does not read unsaved browser fields or reload running encounters. Beta.6 refreshes autocomplete after publishing; stable 0.2.0 and older beta builds need manual reload for the name list too. `/boss workshop reload` applies connection settings, not boss settings.

## Active template changed or a stale edit is rejected

Another admin, the native editor, a hosting panel or spawn/arena commands may have changed the active document after your draft was loaded.

1. Download JSON to preserve browser edits.
2. Load and review the **Active** version under Saved templates.
3. Reapply only the intended fields, preserving newer spawn and arena coordinates.
4. Save draft successfully, publish successfully, then reload bosses if needed.

Importing an entire older download can restore obsolete coordinates. Revision checks protect newer work; do not force an old draft over it.

## A save or publication has an uncertain result

A failed or uncertain save clears approval to publish an older draft. Editing fields while confirmation is open requires saving again. Reopen/review the saved draft and Active document before retrying; do not assume the latest browser fields were stored.

Transient reconnects do not replay interrupted save, upload or publish requests. A reconnect can retain a session, but restart, disabling access or changing origin revokes it. Request a new login when needed.

## Sound upload or preview is missing

Upload support comes from the server opened by your login link and its schema/capabilities, as well as the matching website UI. A new core jar does not update the hosted UI. Confirm which server the link accesses.

Local preview files are not uploaded server files. Authenticated OGG uploads target draft media only; active files change after successful publication. Event/voice limits are **1 MiB minus 1 KiB / 30 seconds**; music limits are **8 MiB minus 1 KiB / 10 minutes**. Use path-free lowercase OGG names and actual OGG Vorbis content; changing the extension is not a conversion. Mono is needed for normal positional playback.

If a reconnect interrupts an upload, review the saved draft before retrying. [Sounds and music](Sounds-and-Music) covers folders/playback; [Workshop](Workshop#drafts-and-media) covers validation and backups.

## The wrong channel opens

Version spelling and Git branch names do not select a host. An explicit testing channel takes priority; otherwise an existing `relay_url` remains pinned. Build-channel selection applies only when enabled by the settings, and legacy files retain their stable default.

Testing origins use separate identities. Use a separate test server/world/configuration and a fresh login for the deliberately selected host. Do not copy the production identity to another origin or expect unavailable beta metadata to redirect to production. [Workshop channels](Workshop#beta-preview-explicit-workshop-channels-030-beta4) explains the precedence.

## What to include in a report

Record core version, website version/build, selected channel, approximate time, operation, exact error, and whether the saved draft/Active version changed. Include relevant logs with private login links, keys, cookies and tokens removed. A successful local fixture is separate from an authenticated cloud reproduction.
