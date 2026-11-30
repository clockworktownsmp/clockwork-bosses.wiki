# Shared library HTTP API

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

## Current native server versus hosted admission

The current full/server build retains the versioned shared-library contract;
the companion does not host it. Native audio import now sends its selected
category through inspection and confirmation, with existing finite limits
and final decoding/publication checks in the shared media store.

API availability does not itself grant hosted admission. The separately
verified dev website now admits exact native beta.17 build.5; beta still admits
beta.13 builds 23/24. The contract table and older web evidence retain their
version scope. Owner/session, revision and final server validation still apply.

This is the full server's **build.23 contract**, consumed by published beta
Workshop **0.3.1-rc.2**. It is separate from the stable 0.2.2 API. The client companion contains editor defaults
and metadata but does not host HTTP. Existing owner/session, revision,
capability and commit-time permission checks still apply.

## Version and scope

The server advertises `shared_libraries` version **1**, with authoring version
**1**. Those versions are separate from the experimental Java action API.
Routes live under `/api/library/v1`. The libraries use the existing native
stores and validators; no browser request runs addon Java or bypasses them.

| Operation | Contract |
| --- | --- |
| Catalog | `GET /api/library/v1/catalog/<kind>/active` or `/trash`. Templates/Presets are presentation/catalog adapters. |
| Shared document | `GET`/`PUT /api/library/v1/document/<id>`, with exact identity/revision checks. Template documents still use draft/publish, not direct shared-document PUT. |
| Media | `GET`/`HEAD` blob/resource routes for the selected asset and its admitted resources. |
| Import | Bounded `PUT` inspect/import routes for an asset kind and file; inspection is required before installation. |
| Authoring defaults | `GET /api/library/v1/authoring/<kind>`, supplying the server's admitted creation metadata. |
| Native cues | `GET /api/library/v1/builtins/animations`, distinct from saved custom animation IDs and imported rigs. |
| Model animation draft | `POST /api/library/v1/authoring/model-animation`, pinned to the selected model revision/base clip. It returns a detached document. |
| Detached entry preview | `POST /api/library/v1/preview/sequence-entry`, compiling one detached entry with exact dependency revisions. It doesn't save a document or start an action. |
| Packed image write | `PUT /api/library/v1/skin/new` or `/skin/asset/<id>`, with packed-image, model/layout, revision and ownership validation. |

Copy, organize, trash/restore, export and animation-choice operations remain
guarded library operations. A library Save is separate from saving/publishing
a template. The shared operation limit is **two**; Busy returns HTTP **429**
with `Retry-After: 5`.

## Bounds belong to the operation

General asset documents/packages are capped at **8 MiB**. Nested library
archives expand to at most **24 MiB**. The GLB import cap remains **8 MiB**;
decoded model/texture/geometry limits also apply.

Authoring preview requests and compiled results are bounded to **512 KiB**,
with at most **128 pinned dependencies**. Packed-skin input is at most
**8 MiB**, with a separate **56 MiB expanded** bound and **2 KiB options**
bound. These are different operations: the expanded skin bound does not
raise the GLB or nested-library import limits.

## Managed Warden skin aliases

`GET /api/skin-library` retains its existing protocol version while including
eligible active independent Warden skins. A managed entry's filename is
`cw_<canonical UUID without hyphens>.png`; its `library_asset` identifies
that exact asset and its `read_only` flag is true. Validate these fields
together. Ordinary physical PNG entries omit the managed-identity fields.

Managed entries expose saved PNG blob identity and complete reference impact.
Owned model parts, non-Warden layouts and unavailable/deleted choices are not
native Warden skin-picker candidates. Generated aliases aren't ordinary
upload/delete destinations: manage them with packed asset Save and asset
Trash/Restore at the current revision. Saved references still block in-use
Trash. Existing physical PNG operations keep their own behavior.

Build.23 changes the native picker and parked-draft catalog refresh. Its
parsed settings/routes equal build.22; generated JSON object ordering gives
the schema a different raw identity. [The native skin walkthrough](Skins-and-Face-Controls#choose-a-library-skin-in-native-build23)
shows how a boss stores the safe reference.

## Evidence boundary

Source/exact-JAR API checks validate the recorded HTTP contract. The reviewed
published beta website consumes it, and the final 223-asset capture and relay receipts
are verified. The [intake matrix](Libraries-and-Assets#library-import-and-drop-coverage)
distinguishes formats and confirmations. Browse/drop sends shared-library
file bytes for server inspection; only explicit reviewed Import installs
independent copies. Legacy raw-file staging waits for Upload or Inspect.

The standalone kit doesn't proxy the server or establish authenticated owner,
library/GLB, save/reopen/publish or media acceptance. Its bounded browser smoke
doesn't establish GPU, gameplay, shader, context-loss, multiplayer or performance
acceptance. See [Compatibility and testing](Compatibility-and-Testing).
