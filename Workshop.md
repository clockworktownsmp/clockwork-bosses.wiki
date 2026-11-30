# Hosted Workshop and development compatibility

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## What the hosted builder currently supports

The [development wiki](https://dev.clockworkboss.com/wiki/) documents native
**0.3.1-beta.17+build.5**. The builder at the same host is a different release.

| Builder | Declared native versions |
| --- | --- |
| [Dev](https://dev.clockworkboss.com/) · unnumbered development | Exact 0.3.1-beta.17+build.5 |
| [Beta](https://beta.clockworkboss.com/) · 0.3.1-rc.3 | 0.3.1-beta.13+build.23 and build.24 |
| [Stable](https://workshop.clockworkboss.com/) · 0.2.4 | 0.2.0, 0.2.1 and 0.2.2 |

Use dev for build.5; that website deployment has been verified separately.
Beta and stable still support the versions listed above. Check the wiki label,
website and installed JAR each time you connect. Don't bypass a version or
owner check to get an incompatible server through.

## Reading docs and editing a server are separate

Reading `/wiki/` needs no owner session. Connected editing requires an
admitted full/server build, owner permissions and a fresh server-issued
`/boss workshop open` link. A client-only companion does not host the HTTP API.
Native build.24 and later are packaged with beta routing, but that default
does not expand the beta site's declared version support.

Get a fresh link after changing and reloading the channel; the reload can
invalidate your session. Changing channels and logging in won't save a boss.
Keep dev/beta/live relay identities separate, and don't copy keys or reuse a
fragment on another host. Publishing this wiki doesn't change live server settings.

## Keep each save scope clear

Here's the part to keep track of while editing. In the native editor, child
**Apply** puts the change in its private parent draft. The parent's shared-asset
**Save** writes that library item. Save the boss separately, then reload saved
settings if you want an already loaded encounter to use them.

In the existing supported web release, **Save draft** stores the private
server draft; **Publish draft** explicitly publishes it. Shared-library
Browse/drop transfers bytes for inspection. Inspection installs no independent
copies and does not select/save/publish a boss. Reviewed **Import independent
copies** is the separate library installation step. Older raw Music/Sound/Skin
panels stage locally until **Upload**, while the legacy Move panel waits for
**Inspect**. These remain separate from a boss draft Save or Publish.

The earlier beta.13 web walkthrough below remains versioned reference. Current
native [libraries](Libraries-and-Assets), [boss creation](Creating-a-Boss) and
[preview limits](Previewing-Models-and-Effects) have their own guides.

## Connect build.5 to development

Start with the matching build.5 full/server JAR and full-or-companion client.
If Workshop is already enabled on your test server, connect it like this:

1. Open `config/clockwork-bosses/workshop.properties` and keep unrelated settings.
2. Keep `enabled=true`, `template_access_enabled=true` and `use_build_channel=true`
   for the intended connected-editing setup. Set **`testing_channel=development`**.
   The accepted value is `development`, not `dev`.
3. Run `/boss workshop reload` as owner or from the server console.
4. In Minecraft, run `/boss workshop open` to obtain a fresh one-use owner link.
   It should start under `https://dev.clockworkboss.com/s/`.
5. Check the selected server and exact version before editing. Save draft,
   Publish draft and reloading saved encounters remain separate steps.

Build.5 still comes with beta as its default. This testing override selects
dev for the connection. When you clear it, the configured build-channel/explicit
URL behavior takes over again. Check those settings, reload and get a fresh
link each time you switch. Update the full server when needed; the companion
doesn't host or update its API.

## Create a browser draft, then use the full editor

The browser can use your server's selected default to start a detached draft.
To change that selection, **set or clear the server default in Minecraft**.
Work through the eight browser pages, try the preview and audition the sounds.
Page Reset uses the starting values pinned for that draft.

Cancel leaves the parent as it was. Choose **Open template editor** to carry
the draft into the full editor. You haven't run native Create boss by doing
that. Use **Save draft** and **Publish draft** as separate explicit actions.

Open the full browser editor when you want to add, reorder or link phases
and shared sequences. Do placement and guided creation validation in-game.
Check JSON prop textures in Minecraft too. The ground-collision preview has a
flat floor; it doesn't use your loaded world terrain. [Testing](Compatibility-and-Testing#verified-dev-website-evidence)
records what the automated and isolated software-browser checks covered.

<details>
<summary>Published beta.13 build.23 reference and earlier history</summary>

## Published beta authoring

[Workshop 0.3.1-rc.2](https://beta.clockworkboss.com/) is the published beta
builder for exact native **0.3.1-beta.13+build.23**. The full server supplies
the shared-library HTTP API. A client companion supports native editing but
does not host that API. Connected editing uses the server-issued owner login,
schema, permissions, capabilities and revision checks.

The beta wiki is served separately at [beta.clockworkboss.com/wiki/](https://beta.clockworkboss.com/wiki/).
Reading it needs no owner session. Publication does not establish a completed
authenticated-owner or Minecraft gameplay test.

## Author the boss without changing shared assets by accident

Choose a boss, then use the common libraries for moves, animations, sounds,
textures, visuals, props, models and skins. The Boss Sheet, setup/skin and
model-library previews use the selected Warden setup or imported GLB with
equipment visible by default. Play/Pause, scrub, camera and Show equipment
controls are private preview choices.

Use **Customize for this boss** for a linked sequence's private settings.
**Apply to boss draft** writes sparse patches on that boss, and **Cancel**
writes nothing. **Edit shared sequence (all bosses)** opens a separate shared
edit with a confirmation before **Save shared asset**. See
[Moves and sequences](Moves-and-Sequences#customize-a-linked-sequence-in-the-local-web-candidate).

Model/prop metadata works the same way: the child editor's Apply changes
the parent asset draft. Saving that shared asset is a separate confirmed
operation. A boss draft Save, server publication and reloading a loaded
encounter are also separate steps. Read each result before moving on.

## Preview and import boundaries

[Previewing models and effects](Previewing-Models-and-Effects) covers the
shared scene, authored clips, framing and cleanup. Imported GLBs retain their
own materials; built-in Warden cues are not automatically retargeted to them.
JSON prop texture rendering requires Minecraft in this beta.

The server's [shared-library contract](Shared-Library-HTTP-API) supplies
defaults, compatibility, inspected imports, detached sequence-entry preview
and packed-image writes. The final [12-row intake matrix](Libraries-and-Assets#library-import-and-drop-coverage)
records formats and confirmation flows. Shared-library Browse/drop transfers
file bytes for server inspection; it doesn't install copies until reviewed
Import confirmation. Legacy raw-file panels stage locally until Upload or
Inspect. Authenticated browser editing remains an acceptance step.

## Stable wiki and builder

The released 0.2.2 builder and its [stable wiki](https://workshop.clockworkboss.com/wiki/)
remain separate from this published beta. The
[GitHub wiki](https://github.com/clockworktownsmp/clockwork-bosses/wiki) also
remains the reviewed public-release documentation. The beta wiki branch and
static mirror do not replace either stable surface or alter the builder's
authentication/relay behavior.

## Use the standalone local kit

The frozen R2 kit is a standalone visual editor. The human starts **Start
local Workshop.cmd**, then manually opens the supplied loopback URL. It
doesn't auto-open a browser, proxy a companion, invent an owner session,
write through APIs, contact a server or install a persistent service.

For the default Warden path, import `default_warden_visual.json` from the kit,
or choose **Skin & glowing face → Texture source → Type = Default**. The two
supplied presets intentionally reference custom server PNGs that are absent
offline. Shared-library imports, server GLB resources and authenticated
save/reopen/publish/media workflows need the separate owner/server playtest.

Sam's bounded local browser smoke observed the default Warden, emergence/
portal transitions, camera controls and byte-preserving Cancel with no console
warnings/errors. It doesn't replace the remaining browser, GLB, GPU or game
checks. [Testing](Compatibility-and-Testing#bounded-local-browser-observation)
records that exact boundary.

## Connect your build.23 server

Let's connect the server you actually want to edit. Use the matching build.23
full/server JAR and matching full or companion client. Website rc.2 admits
that exact native build; an older beta is not automatically compatible.

1. On an already Workshop-enabled test server, open the server-owned
   `config/clockwork-bosses/workshop.properties`. Keep its other settings.
2. Set `use_build_channel=true` and `testing_channel=beta`. Keep
   `enabled=true` and `template_access_enabled=true` for connected editing.
3. Run `/boss workshop reload` as owner or from the server console.
4. In Minecraft, run `/boss workshop open` for a fresh one-use owner link.
   It should open under `https://beta.clockworkboss.com/s/`.
5. Check the selected server and compatibility status before editing. Save
   a draft before Publish, then reload saved encounters separately when needed.

Build.23 is packaged as development, so its default build channel points to
dev. The explicit testing override selects beta ahead of an old `relay_url`;
it does not change the JAR's packaged identity. A channel reload can invalidate
sessions, so use the fresh link rather than a dev link or an old fragment.
Keep channel identities separate; don't copy or overwrite dev/live relay keys.

To leave the testing override, clear `testing_channel`, review the remaining
build-channel/explicit URL settings, reload Workshop and obtain another fresh
link. Opening the standalone website alone does not sign you into a server.
These are owner instructions, not a report that a live server was changed.

<details>
<summary>Earlier version reference and checkpoint notes</summary>

## Build.14 development Workshop

The current development editor at [dev.clockworkboss.com](https://dev.clockworkboss.com/)
explicitly admits **0.3.1-beta.2+build.12**, **build.13** and **build.14**. Stable
0.2.2 uses [the production host](https://workshop.clockworkboss.com/); the separate
0.3.0 beta uses [the beta host](https://beta.clockworkboss.com/). Keep the selected
server, schema and site matched; version suffixes alone don't override an
owner's saved origin pin.

To deliberately follow the development build, enable `use_build_channel`, clear
an explicit `relay_url` and leave `testing_channel` blank, then reload Workshop
settings and get a fresh `/boss workshop open` login. Preserve the existing
identity/config; don't copy production secrets to another origin. An explicitly
chosen `relay_url` or testing channel still wins.

The current browser route has **Moves**, a phase's **Move sequence** and the
unified Saved/Built-in/Addons picker. Effect moves use the matched attack wizard
and shared definitions. Shared edits, boss customization, Apply, Save draft,
Publish draft and boss reload are distinct scopes. See [Moves and sequences](Moves-and-Sequences)
and [the tracking-fireball tutorial](Making-a-Tracking-Fireball). Use the native
tutorial's settings where the browser exposes the same definition; button
wording/layout can differ. Preview targets/camera/timeline aren't live collisions.

The publisher's build.14 record confirms dev-only publication, browser/native
mouth-position parity and hosted capture checks. It doesn't prove a fresh
authenticated owner edit, rendered Minecraft fight, multiplayer or performance.
The preview boss is normal-size. Production and beta providers/metadata remain
separate; website publication doesn't install core/addon jars or reload fights.
Earlier publication records below describe their original checkpoints.

## Unreleased beta.12: server catalogs and larger encounters

The matching core and Workshop source candidate adds **Server presets**, using
the actual installed `boss-presets/<name>/template.json` folders. **Active
templates** shows current active files. **Server drafts** keeps the separate
recovery drafts; removing a template does not remove a draft. Refresh replaces
these lists and Load reads the selected current file. The connected server's
schema supplies installed addon controls automatically. Offline/legacy
connections use explicitly labelled **Bundled examples**.

Template files and Workshop import/export/saves allow 4 MiB UTF-8, including
generated comments. Larger saves use the existing bounded upload stream; older
cores retain their smaller ceiling. The native editor separately allows 896 KiB
of expanded form data and needs the matching full or companion client for large
responses. Its small scalar Save patches, permissions and validation remain.

The matching full/client beta.12 jars compiled and packaged after focused
core/API regressions and a native Linux integrated editor test. Both a preset
and active template with 16 phases and 16 subphases each retained all 256
subphase edits after Save in two batches, close and reopen. Node editor/relay
checks passed. Windows, remote multiplayer, listening and hosted real-owner
acceptance remain pending. Website changes remain local and undeployed. The
released 0.2.2 instructions below retain their existing behavior.

The native form validator now permits 65,536 nodes instead of 4,096, so
supported 16-by-16 encounters can Save. Byte, nesting, phase-count and
per-Save patch guards remain; this is not an unlimited document budget. See [template limits](Templates-and-Presets#unreleased-beta12-server-catalogs-and-larger-encounters).

Use the Workshop to edit templates in your browser. Clockwork Bosses **0.2.2** includes the connection and the sound uploads from companion version 0.3.7, so you only install **one Clockwork Bosses jar** with Fabric API. Players can use that same jar for the in-game editor and visuals, or join without it using the vanilla fallback. The Workshop connection starts on dedicated servers only. You don't need to host a website or open an inbound HTTP port.

The editor stays at https://workshop.clockworkboss.com. The mod connects through
an outbound TLS WebSocket. Failed connections pause browser access while fights
continue. Publishing the mod does not publish the separate Cloudflare website.

## Stable Workshop 0.2.4 and shared music

The 0.2.4 publication receipt records production support for core **0.2.0, 0.2.1 and 0.2.2**, with no mandatory capabilities. Shared-library controls additionally need a signed-in 0.2.2 server advertising music-library support. A newer website alone cannot add this to an older core.

Open **Music Library** to browse or preview the shared server tracks. **Use in open template** sets `music.source` to `library` and chooses the filename. Save the draft, publish that saved draft, then `/boss reload` for existing encounters. The native editor can select the same tracks without opening the hosted Workshop.

When you confirm a library upload, replacement or deletion, it changes the shared files on the server. It doesn't wait for a template draft to be published. The server rechecks owner permission, references and revisions, requires a backup before replacement, and refuses to delete an in-use track. Download JSON keeps the references without downloading the songs. See [Sounds and music](Sounds-and-Music#shared-music-library-022) for folders, limits and native setup.

Production 0.2.4 and beta rc.7 are separate website checkpoints. The publication receipt records production rendering and metadata/asset checks; it does not establish a fresh hosted real-owner login/Save/Publish session or Minecraft gameplay acceptance.

## Upgrade and settings

1. Stop Minecraft; back up both old jars **outside `mods/`**.
2. Remove the old core and companion jars, then install the merged core jar.
3. Restart the server yourself. Open a new workshop login after restart.

Remove the old `clockwork_bosses_web` companion before starting the server, but keep its config/data. Fabric rejects that jar alongside the merged mod before either one initializes, and the adapter has its own matching upgrade check.

On its configuration worker, startup copies an existing
`config/clockwork-bosses-web.properties` into
`config/clockwork-bosses/workshop.properties` **byte for byte**. Comments, unknown
properties, flags and secrets survive. The original remains; an existing
canonical file wins. Invalid, oversized, linked or concurrently changed source
files are rejected without replacing settings. Reload does not resurrect a
deleted canonical file. Fresh installations default both access flags to false.

Identity, drafts, draft media, backups and publication journals remain under
`config/clockwork-bosses-web/`. Keeping those paths preserves the relay address
and recoverable publications. Templates, presets and active media remain under
`config/clockwork-bosses/`. No media is bulk-moved or reset. Browser sessions and
one-use links are memory-only; restart invalidates them as before.

To enable access, edit the canonical server settings:

```properties
enabled=true
template_access_enabled=true
relay_url=https://workshop.clockworkboss.com
```

## Commands and permissions

| Command | Purpose |
| --- | --- |
| `/boss workshop open` | Private one-use login link; expires after two minutes. |
| `/boss workshop logout` | Revoke your links/sessions, including during an outage. |
| `/boss workshop reload` | Apply workshop settings asynchronously. |

Run Open in game with Minecraft's native **owner** permission, normally operator level four, on an online-mode server. Boss permission nodes don't give you Workshop ownership. The console can reload settings, but it can't issue a player login. Your host needs outbound TLS on port 443; you don't need an extra inbound web port.

The old `/bossworkshop open`, `logout` and `reload` commands are temporary aliases
with identical handlers/permissions. `/boss reload` applies **gameplay settings
and media**, separately from the connection settings above.

Reloading unchanged settings keeps valid sessions. Disabling access or changing the origin revokes them, while an invalid reload leaves the previous settings in place. A temporary reconnect can keep your session, but it won't replay an interrupted save/upload/publish. Check the draft before retrying. Logout still revokes access while disconnected.

## Drafts and media

### Publication and autocomplete — prepared 0.3.0-beta.5

**Save draft** keeps a draft on the server. **Publish draft** commits its
validated template/media and automatically updates the game's template
autocomplete list. Future spawns read the published settings from disk.

Publish uses the **saved server draft**. Save your browser edits and wait for **Save draft** to succeed, then wait for **Publish draft** to succeed before reloading. If you get **Active template changed**, the operation was rejected because the active document changed after you loaded the draft. Even an in-game spawn or area command can do that.

Use Download JSON to keep your browser edits, then open **Active** under Saved templates and review the newer version. Reapply the fields you meant to change, save and publish again. That keeps newer spawn/arena coordinates intact. Importing an entire older download can put the old coordinates back, so don't bypass revision protection to force a stale save.

**Run `/boss reload` to apply these changes to bosses that are already spawned.**
Publishing preserves running encounters' current settings. `/boss workshop
reload` reloads the workshop connection settings; it does not reload boss settings.

The existing web file worker refreshes one owned template's name in an immutable
suggestion snapshot after the publication commits. It adds no tick scan and
never reloads a running boss. If refreshing suggestions fails, publication is
still saved successfully; run `/boss reload` to refresh the list manually.
Older mod versions, including beta.4, require that manual reload for autocomplete.

Automatic template-list refresh was introduced in beta.5 and is included in the locally packaged/tested beta.6 checkpoint. The Minecraft artifact is not deployed. Stable 0.2.0–0.2.2 and older beta builds require manual `/boss reload` to refresh autocomplete. Beta website rc.3 excluded beta.6 at the October 13 checkpoint; deployed **rc.4** now explicitly supports it. Website release and Minecraft jar installation are separate steps.

Save creates a complete immutable JSON/media draft from its selected preset,
active template or prior draft. Publish rechecks draft/active revisions,
validates with the **live core/addon schema**, backs up replaced files, then
commits. Unknown addon properties and precise number tokens survive. Native
editor saves and web publication share a worker-only lock to reject stale edits.

Template-local sound uploads target drafts; shared-library uploads write globally through Music Library. Event/voice files accept path-free, lowercase OGG
Vorbis names, at most **1 MiB minus 1 KiB / 30 seconds**. Music accepts at most
**8 MiB minus 1 KiB / 10 minutes**. Use mono event/voice clips for positional
playback; music can be mono or stereo. Full bounded decode, CRC, duration and
filename checks validate contents. Confirmed replacements get backups;
publication journals recover interrupted writes. The hosted UI also needs the
matching upload capability; a jar upgrade does not update that UI.

Sound uploads are included in merged Clockwork Bosses; no separate companion is
required. Upload availability comes from the running server opened by your login
link. If the page reports missing upload support, install Clockwork Bosses
0.2.0-beta.4 or newer and restart that Minecraft server. Live and test workshop
links access separate server installations.

The relay refreshes older connection metadata automatically when an upload first
needs a capability added by a website update. This reconnect leaves boss fights
running. Review the saved draft before retrying any interrupted save or upload;
the relay never replays those operations automatically. Explicitly unsupported
servers remain connected and receive the normal upgrade message.

## Privacy, ownership and limits

Keep `clockwork-bosses-web/relay-server.key` private and backed up. Losing it changes the server address; copying it to another running server lets that server replace the connection. Login secrets stay in private chat fragments and limited memory, never logs. API operations and commits recheck native ownership. Cookies are scoped, secure and HttpOnly, and changes require CSRF protection.

File guards reject linked ancestors, including Windows junctions. OS permissions
must still exclude untrusted local writers: addons/processes with server
privileges are not sandboxed. Queues, deadlines and retries are bounded; shutdown
cancels requests, streams, workers and timers. No workshop tick watcher exists.
Minecraft state stays on its thread; blocking file/network work stays on workers.

See [Performance audit](Compatibility-and-Testing) for exact limits and
[Preflight](Compatibility-and-Testing) for test evidence and remaining playtest limits.
Automated codec/relay checks do not replace rendered multiplayer tests or a
live-server TPS profile.


## Beta preview: explicit Workshop channels (0.3.0-beta.4)

### Explicit release channels — beta preview 0.3.0-beta.4

`workshop_build_channel` in `gradle.properties` is packaged into Fabric metadata.
Allowed values are **stable**, **beta**, **development**. This checkout explicitly
uses beta. Version spelling, prerelease suffixes and Git branches never
choose a host. The immutable released 0.2.0 jar retains its existing stable
behavior and protocol; it was not rebuilt or modified.

| Channel | Browser and outbound relay origin |
| --- | --- |
| stable | `https://workshop.clockworkboss.com` |
| beta | `https://beta.clockworkboss.com` |
| development | `https://dev.clockworkboss.com` |

Selection order in `workshop.properties`:

1. Nonempty `testing_channel` deliberately selects one of those channels.
2. Otherwise an existing explicit `relay_url` stays pinned to its exact origin.
3. Otherwise `use_build_channel=true` uses the packaged channel.
4. Legacy files missing both fields retain the old stable default.

New default files include `use_build_channel=true`, blank `testing_channel`,
and disabled access flags. They do not create an identity or open a connection
until enabled. Existing files are not rewritten. Browser links, websocket and
metadata reads use one normalized exact origin; no host fallback or release
routing negotiation exists. Invalid reloads retain previous settings with an
error; a valid selection with unavailable metadata stays on that selected host
and pauses writes.

**Credential/trust behavior:** first upgrade preserves the old key and records
its currently configured origin in the non-secret `relay-server.origin` beside
it. That adoption trusts the owner's existing explicit `relay_url`. Later
attempts to reuse that identity on another origin are refused. Testing overrides
and build-selected non-stable hosts generate independent keys under
`clockwork-bosses-web/relay-identities/<origin-hash>/`; they never copy, derive
from, rotate or migrate the production key. Changing the connection revokes old
links/sessions. Use a separate online-mode test instance with separate configs
and worlds: different cloud namespaces do not separate a shared filesystem.
No actual server credentials/settings were touched by this development task.

Example for an **isolated test instance**, applied manually with
`/boss workshop reload`:

```properties
enabled=true
template_access_enabled=true
use_build_channel=true
testing_channel=beta
```

### Website compatibility

The new `/api/status` adds exact installed `mod_version`, packaged `mod_channel`,
selected `workshop_channel` (including `custom` for self-hosted URLs),
`workshop_origin` and `workshop_compatibility`. The latter reports state,
`writable`, reason, `web_version` and build. Website metadata channel names
`production/beta/dev` map to mod names `stable/beta/development`. An intentional
override may make the mod and selected workshop channels differ.

Before server saves, copies/renames, publishing or sound uploads, the mod checks
the selected host's credential-free `/build-info.json`. The installed version
must appear **exactly** in `compatible_mod_versions`; all `required_capabilities`
must be available. Website and mod patch versions are independent: website
0.2.1 can support mod 0.2.0. Unknown requirements fail closed. Existing feature
flags/codec checks, permission, CSRF, revision and commit guards stay in place.
Checks are cached for at most 30 seconds, bounded to 16 KiB/five seconds, run on
existing workers and never follow redirects. No tick watcher is added.

A stable or existing custom relay returning 404 for metadata retains legacy
protocol v1 with an unverified diagnostic. Missing/malformed/timed-out metadata
on beta/dev never becomes legacy access; malformed-present stable metadata also
pauses writes. Login/logout and authenticated downloads/previews remain usable
for recovery. The prepared browser SDK also revalidates before writes, pauses
autosave and checks separately before raw XHR uploads. Local Import/Download
JSON and local recovery remain available.

**Historical beta deployment (October 13, 2026):** website **0.3.0-rc.3** (build `c68627b1`)
explicitly supports mod versions **0.3.0-beta.4**, **0.3.0-beta.3**, **0.2.0**. Required capabilities are empty;
optional features retain their capability gates. Website/mod version equality
is not required. Owner authentication, CSRF, exact origins, session isolation,
schema validation and revision checks still control publication.

Beta includes the same saved-draft publication safeguards as live Workshop
0.2.2, while retaining its newer interface, schema, presets and compatibility
checks. A failed or uncertain save clears approval to publish an older draft.
Editing fields while the confirmation is open also requires saving again.
Conflict messages explain how to download browser edits, review the Active
template, reapply changes, and save and publish successfully.

Hosted files, release metadata and safeguard presence were verified. Real
authenticated Minecraft-to-Workshop editing and publishing still need
playtesting. This website update requires no new mod jar or server restart.

Use a fresh `/boss workshop open` link on the deliberately selected beta
connection. An existing production URL remains pinned unless the owner sets
`testing_channel=beta` and runs `/boss workshop reload`; that override uses a
separate identity. Server settings and credentials were not changed for this
publication. During this beta-only update, live Workshop 0.2.2 and dev kept
their existing releases and public file hashes. Earlier frozen releases are retained.
Actual-account/cloud relay end-to-end playtesting remains to be done.

## Deployed beta texture restoration: 0.3.0-rc.5

The October 14 publisher receipt records beta website **0.3.0-rc.5**. It restores four original Warden PNGs without changing public rc.4 code/assets. Exact support remains beta.6, beta.5, beta.4, beta.3 and 0.2.0, with required capabilities unchanged.

The publisher verified all 29 hosted assets, HTTP 200 and PNG CRC/decompression checks for the four images, and a fresh browser textured vanilla preview. Existing exact-jar HTTP and SDK/Java/workerd workflows passed with 0.2.0 and beta.6; the beta.6 Java HTTPS metadata reader reports `writable=true`. This is publisher-reported website/API evidence, not a new player-login or combat test.

The PNGs live in private local inputs and the ignored release capture, not tracked public source. After preparing public source for a future beta upload, the publisher must reapply that private overlay. Do not add the images or texture-containing capture to the wiki or GitHub. Production stays reported at 0.2.2 with its 27 asset hashes unchanged, and no core/server restart occurred.

## Deployed beta website: 0.3.0-rc.4

At the earlier October 14 checkpoint, beta metadata was checked for **0.3.0-rc.4**. This historical release explicitly supports core **0.3.0-beta.6**, **0.3.0-beta.5**, **0.3.0-beta.4**, **0.3.0-beta.3** and **0.2.0**, with no required capabilities. Its exact build is recorded locally.

The release receipt verifies all 25 hosted asset hashes, a schema matching the exact beta.6 jar export and that jar's Java HTTPS compatibility check returning `writable=true`. The face controls are now deployed to beta. Exact origins, ownership, schema, capability, CSRF and revision checks still apply.

The receipt records 41 editor and 40 relay checks and disposable real-HTTPS API/relay/SDK runs, including one-use link exchange, validated uploads, saved-draft publication, cross-server isolation, permission denial and disconnect recovery. No existing Minecraft server was touched and no jar was installed or restarted. A fresh authenticated Minecraft login, real multiplayer/runtime checks and real speaker output remain separate.

Production remains reported unchanged at website **0.2.2** in that receipt; this wiki update did not independently refetch it. Website deployment does not deploy the beta.6 Minecraft artifact or make Observatory acceptance-ready.

## Local beta.6 and recovery

The canonical local Workshop source includes the new face controls and passed 68 regression checks plus a real browser Import/Download round trip against the beta.6 schema. Its authenticated Save/Publish checks use isolated fixtures. Those earlier fixtures did not establish hosted support. The separately verified rc.4 website release above now declares beta.6 support and adds disposable HTTPS relay evidence; real-player checks remain separate.

At the October 13 hosted checkpoint, production website **0.2.2** and beta website **0.3.0-rc.3** had the saved-draft publication safeguards, but beta excluded mod beta.6 and lacked its new face controls. That gap was resolved by the separately deployed **rc.4** website release. Installing a core jar alone still cannot update the site.

Use [Versions and release status](Versions-and-Release-Status) for the recorded combinations and [Workshop troubleshooting](Workshop-Troubleshooting) for unsupported versions, stale drafts, failed mutations and reconnection.

## Beta.9 candidate and local preview checks

The matching local editor includes `max_target_ticks` at base/phase/subphase scope, the beta.9 schema, previews that follow the expression being edited and the skin controls below the model. Local rendered-browser expression/rotation, body animation, layout and Import/Download checks passed. Save/Publish has API evidence; clicking those buttons in an authenticated browser remains untested.

Beta website **0.3.0-rc.7** is now deployed with explicit beta.9 support. The release verification below is separate from local preview checks and does not certify real-owner live Save/Publish or gameplay. Production Workshop remains unchanged by this task. Check [Versions and release status](Versions-and-Release-Status) before connecting.

## Verified beta deployment: 0.3.0-rc.7

On October 16, beta website **0.3.0-rc.7** was deployed from local Workshop commit `b46a128e824c8539dc26279f82b19519810e6245`. Its exact capture and deployment identities are recorded locally.

The exact compatible mods are **0.3.0-beta.9**, **0.3.0-beta.6**, **0.3.0-beta.5**, **0.3.0-beta.4**, **0.3.0-beta.3** and **0.2.0**; required capabilities are empty. The root public metadata was independently read for this wiki update. The publisher reports matching session-prefixed metadata, all 30 static asset hashes and the actual committed core compatibility assessment passing. The sealed deployment receipt has its exact identity recorded in local release evidence; its file hash was independently checked for this wiki update.

Production stays at website **0.2.3**, supporting core 0.2.0 and 0.2.1. Its public metadata was also independently read and is unchanged. Public stable core remains **0.2.0** until a separate release decision.

The sealed receipt records **78 editor tests**, **45 relay tests**, **11 actual beta.9 jar API/app checks** and **10 legacy 0.2.0 SDK flow groups**. A hosted public browser smoke also passed: rc.7 header, textured full Warden, live Melee selection with events disabled and the skin row, with no console warnings/errors. The test tab was closed. These are publisher-reported checks, not a rerun by the wiki task.

Real-owner authenticated live browser Save/Publish remains **NOT TESTED**. Standalone exact-jar/API checks and captured Worker/SDK tests are separate from that flow, and the results don't certify Windows graphics, real multiplayer, full modpacks or gameplay. No Minecraft jar installation or restart follows automatically from a website deployment.


## Beta.12 candidate: shared short-sound handoff

The paired core/client candidate advertises `shared_sound_library`. Matching beta
Workshop work adds Sound Library management, available source/file selectors,
per-boss selected voice clips and upload-to-library or upload-to-template-draft.
Library writes are explicit global owner operations; Save draft and Publish
draft still publish references/media separately. Replacements show complete
reference impact and retain backups; in-use deletion is refused. Older beta.12
jars without the capability retain their existing controls.

The previous voice-line/explicit-Roar website update and the new shared-sound
feature have separate candidates and acceptance. Core compilation alone does
not establish browser upload/Save/Publish or a hosted owner session. Consult the
current website candidate receipt before assuming its shared-sound UI is deployed.


### Shared-sound Workshop qualification

Beta website **0.3.0-rc.10** is deployed for the paired beta.12 shared-sound
candidate (paired full and companion artifacts recorded locally).
Its recorded capture was verified on the beta host; stable and dev retain their previous versions.
Sound Library, per-boss voice selections and template/library upload destinations
are included. Restart with the paired jars, then open a fresh beta Workshop session.

The reviewed qualification includes 97 editor and 35 relay checks, real packaged
Java API/storage fixtures, SDK uploads, and rendered Save/Publish/Download.
Owner fixtures were synthetic. Subsequent rendered file-chooser checks passed
for both shared-library and template-draft uploads after the file prompts were
approved, including media preservation through Save/Publish. A real hosted owner
session, native Minecraft editor/audio delivery and listening remain pending.

</details>

</details>
