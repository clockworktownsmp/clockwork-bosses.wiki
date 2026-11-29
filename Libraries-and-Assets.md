# Libraries and assets

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current native library layout

Choose the library in the **left vertical rail**. The browser is in the
middle, with preview/details on the right. The top rows offer **New / Import… /
Export** and **Organize / Duplicate / Trash**. Presets use **Create boss**;
Templates/Presets use **Hide/Show** rather than deleting the boss files.

Views and **Location** filter the catalog. **Search…**, **Drafts…** and
**Refresh** share a row; narrow windows compact controls instead of restoring
the old horizontal tab strip. Drafts offers the relevant library/template
recovery choices. Parked template drafts are session-local. Refresh reloads
the current catalog and keeps draft recovery distinct from a saved item.

**Templates → New** opens [boss creation](Creating-a-Boss). Selecting an active
template offers Set as default/Clear default. For existing reusable assets,
child Apply still returns to a private parent draft, then parent Save writes
the shared item. A boss Save and Reload saved are separate operations.

Native **Import…** arms Browse/drop. Selecting a file sends bytes for server
inspection; explicit **Confirm import** publishes admitted assets. Inspection does not
install the copies. In Sounds, choose Voice or Music before Browse/review.
Both review and confirmation use that category. Changing it clears the review
and asks you to select the file again. Browse lists folders plus `.ogg` files,
including uppercase `.OGG`; the extension alone does not prove valid Vorbis.
[The audio walkthrough](Sounds-and-Music#current-development-audio-import)
gives the limits and full-server requirement.

The retained twelve-row web intake matrix describes the earlier admitted web
release. Its **Import independent copies** confirmation is a web label; current
native import uses **Confirm import**. Neither grants the hosted builder beta.17 support.

Let's start with where everything goes. The libraries share the same browser,
so you can search, use folders and groups, keep favorites, find recent items,
and switch between grid/list views. Select something to preview it. When
you're ready, open its editor or choose to use it in the parent draft.

| Library | What you keep there |
| --- | --- |
| Templates / Presets | Whole boss definitions, detached New drafts, previews, organization and portable copies. |
| Moves | Reusable single actions and linked move sequences. |
| Animations | Saved Warden or imported-rig clips and poses. Read-only native Warden Attack, Roar and Sonic Boom entries also support preview and timeline selection. |
| Sounds | OGG clips, voice lists and music playlists. |
| Textures | PNG textures and supported effect images. |
| Visual presets | Reusable visual settings. Applying a visual preset copies visual choices into the draft. |
| Props | Minecraft Java model JSON or GLB equipment. |
| Boss models | Regular Warden setups or imported GLB body models and their dependent assets. |
| Skins | Warden atlases and supported imported-model texture layouts. |

## Import and save

Choose **Import…**, then browse for a supported file or drop one into the
review screen. Check what the editor found before you confirm.

Saving a shared asset can change it for everything linked to it. Want your
own version? Use **Duplicate**. Templates get portable copies of their
dependencies under a new boss ID. If an asset is in use or your revision is
stale, the editor guards against an overwrite. Read that error before retrying.

**Organize** edits names, folders and groups while stable IDs keep links intact.
Templates and Presets have **Hide/Show** browser metadata. Other libraries have
their own guarded Trash/Restore workflow. **Details & dependencies…** shows
what an asset references and where it is used.

## File and model limits

| Input | Current limit or requirement |
| --- | --- |
| General asset import | 8 MiB. A filename extension alone is insufficient. |
| GLB boss model | GLB 2.0, embedded PNGs and triangle meshes. Up to 1,024 meshes, 2,048 nodes, 65,536 vertices and 128 skin joints. External files and Draco/meshopt compression are unsupported. |
| GLB hierarchy | Maximum depth 128, with additional decoded geometry and texture budgets. |
| Props | Minecraft Java model JSON or GLB 2.0 within the 8 MiB import bound. |
| Textures | PNG, up to 2048 × 2048 pixels, within 8 MiB. |
| Warden skin | 128 × 128 PNG. Imported skins require the model's matching UV layout. |
| Animation | `.cwanim` or `.cwasset`, compatible with the rig. Native Warden custom clips are bounded to 48 KiB. |
| Moves | `.cwmove` or `.cwasset`, up to 8 MiB. |
| Nested library archive | 8 MiB compressed and 24 MiB expanded, including the manifest. |
| Whole boss project | `.cwboss`, up to 32 MiB compressed and 64 MiB outer expanded, with at most 512 entries. Nested limits still apply. |

If your model won't fit the 8 MiB GLB cap, start by reducing unnecessary
geometry and embedded texture sizes. Import it again for review afterward.
File size is only one check: decoded resources and motion also have bounds,
so a valid GLB can still be rejected.

Use [saved models and animations](Saved-Models-and-Animations) for equipment,
clips and facing, [Sounds and music](Sounds-and-Music) for audio categories,
and [portable boss projects](Portable-Boss-Projects) for a whole encounter.

## Use the asset editor, then save the right thing

Native moves and Warden animations now return through the common asset editor.
An animation workbench's **Apply animation** returns its changes to that
asset draft; the parent **Save** writes the shared clip and refreshes the
library catalog. Escape or Cancel should return to the current library
workflow, rather than an obsolete move/animation browser.

In the published beta builder, the specialized editor exposes **Edit
model metadata** for independent GLB models, GLB props and JSON props. Set
typed anchors/grips and an optional default anchor there. GLB bodies also
expose facing and persistent equipment. Apply returns to the private asset
draft; the separate confirmed **Save shared asset** publishes the shared edit.
Changing metadata does not replace binary model bytes or change the rig.

Built-in Warden animation entries remain read-only native cues. Imported-rig
animations keep their own model/rig identity; don't expect the Warden entries
to retarget themselves to a GLB.

## Library import and drop coverage

The published beta retains the following 12 library intake targets.
Browse and drop use the same intake for each target. The source, fixture and
hosted anonymous checks do not establish an authenticated-owner browser round trip.

| Section | Accepted formats | Review and confirmation |
| --- | --- | --- |
| Templates | `.cwboss` | Portable boss review, then explicit fresh-name import. |
| Presets | `.cwboss` | Portable boss review, then explicit fresh-name import. |
| Moves | `.cwmove`, `.cwasset` | Inspect, then confirm independent copies. |
| Animations | `.cwanim`, `.cwasset` | Inspect, then confirm independent copies. |
| Sound and music clips | `.ogg`, `.cwasset` | Choose Short sounds / voice lines or Music; inspect, then confirm independent copies. |
| Voice line lists | `.cwasset` | Inspect, then confirm independent copies. |
| Music playlists | `.cwasset` | Inspect, then confirm independent copies. |
| Textures | `.png`, `.cwasset` | Inspect, then confirm independent copies. |
| Visual presets | `.json`, `.cwasset` | Inspect, then confirm independent copies. |
| Props | `.glb`, `.json`, `.cwasset` | Inspect, then confirm independent copies. JSON texture rendering remains in-game-required. |
| Boss models | `.glb`, `.cwasset` | Inspect, then confirm independent copies. |
| Skins | `.png`, `.cwasset` | Inspect, then confirm independent copies. Managed alias filename writes remain reserved. |

For shared-library imports, Browse/drop **sends the selected file bytes to the
connected full server for inspection**. It validates the exact bytes and
returns a review. Inspection creates no installed library copies and doesn't
select, save or publish a boss.

Read the review, check the independent-copy confirmation and choose **Import
independent copies** to install the admitted assets. Choosing one for a boss
and saving/publishing the boss are still separate steps. Wrong type, size,
file count, directories, unavailable owner/session and busy state are rejected.
After an uncertain confirmed transfer, refresh the library before retrying.

The older raw Music, Sound and Skin panels work differently: choosing or
dropping a file stages it locally until **Upload**. The legacy Move panel
stages until **Inspect**, which starts its own server inspection flow.
Those staging steps must not be described as the shared-library behavior.

Server auth/session, CSRF, revisions, overwrite/backups, rate and content
validation remain authoritative. [Shared-library HTTP](Shared-Library-HTTP-API)
records the operation bounds; [portable boss projects](Portable-Boss-Projects)
covers a whole boss and its fresh-name import.
