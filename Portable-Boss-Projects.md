# Portable boss projects

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Want to move a boss to another server without chasing down all its assets?
A portable `.cwboss` file brings the saved boss and a snapshot of its linked
dependencies together. Import gives you a new boss with independent copies,
so changing that copy won't change the original shared moves and assets.
You'll still need the right jars; the package doesn't contain a jar or a
running encounter.

## Save, convert, export or import?

| Action | What it does |
| --- | --- |
| **Save** | Saves to the boss's existing live format and retains its shared-library links. It does not silently convert a legacy boss or make dependencies private. |
| **Convert to project · keep legacy backup** | Explicitly changes a saved legacy boss to the live project layout and retains its original JSON bytes. Shared-library links stay linked. |
| **Export boss project…** | Collects the saved boss and its linked dependencies into a portable `.cwboss` snapshot. It does not convert or rewrite the source boss. |
| **Confirm import** | Installs the reviewed package under a fresh boss name, copying dependencies and remapping the imported references. |

Keep editing the live JSON under the boss folder. Use the `.cwboss` archive
when you want to share or transfer it; don't replace the live JSON with the ZIP.

## Convert a legacy boss deliberately

1. Open the saved boss in the native editor. Save any pending edits first.
2. Open **Boss project** in the left index.
3. Choose **Convert to project · keep legacy backup** and wait for completion.
4. Reopen the boss and check its settings before changing anything else.

The live layout becomes:

```text
config/clockwork-bosses/boss-templates/<name>/
  project/
    manifest.json
    boss.json
    legacy-template.json
  skins/
  sounds/
```

`project/legacy-template.json` is the exact legacy file, including its original
bytes. The project manifest records its backup identity. The old top-level
`template.json` can also be retired as `template.json.legacy-backup`; that extra
rename is optional cleanup, not the only backup.

Once `project/` exists, the loader uses `project/boss.json`. If that project
is invalid, you'll get an error. It won't quietly load the older legacy
definition. Keep your backups and check the error before changing files;
deleting project files to force a fallback can hide the problem. If you still
have an older draft open, reopen it and review the revision before saving.

Ordinary **Save** keeps a legacy boss in legacy format and a converted boss in
project format. Keeping the format doesn't mean every edited JSON byte stays
unchanged; the exact-byte promise here is for the conversion backup.

## Export the saved boss

Save your edits, open **Boss project**, then choose **Export boss project…**.
The native client writes a timestamped `.cwboss` file to `clockwork-exports/`
inside that Minecraft instance's game folder. Wait for the exported-file message.
If the boss changed elsewhere, reopen it before exporting again.

The package snapshots linked moves, shared animations, model/prop assets and
supported media dependencies discovered from the saved boss. Template-local
skin, sound and voice files are included where supported. It does not export
the entire server library. Exporting a legacy boss does not require converting
it first and does not make its original shared links private.

You'll still need the required mods and addons on the destination server.
The package carries definitions and supported assets. Their Java
implementations, the Minecraft world and a live fight aren't included.

## Review and import a copy

1. In the boss picker, choose **Import boss project…**. An open boss also offers
   **Boss project → Import another boss project…**.
2. Choose **Browse…**, or drop one `.cwboss` file onto the import screen.
3. Wait for inspection. Review the boss name and file summary, then set
   **New boss name** to an unused valid lowercase name without spaces.
4. Choose **Confirm import** and wait for the completion message.
5. Open the new boss and review its copied moves, model, animations, music and
   other settings before loading an encounter.

Confirm the same file you inspected. The package hash has to match, so if
you change the archive, inspect it again. Import won't replace an existing
boss folder, even if its name matches the package. If the suggested `_copy`
name is already taken, choose another one.

Import creates independent dependency IDs and rewrites the imported links,
including supported boss-specific move overrides. Existing bosses and shared
definitions stay intact. Source music and voice files with the same basename
retain their separate categories. Missing packaged dependencies are rejected;
they aren't silently borrowed from a similarly named destination asset.

For sparse sequence sound overrides, replacing only the filename
inherits the original sequence entry's library source. Export includes that
exact media and independent import remaps the copy to its new reference.
An explicit `source: null` resets the source to its default.

Changed your mind before confirming? **Cancel** leaves the package uninstalled.
Once you've confirmed, let the operation finish and check its result.

If the process stops during an import, the staged startup recovery uses a
journal scoped to that import. A receipt in the final boss project identifies
completed publication. For an incomplete import, recovery checks exact file
hashes before rolling back dependency writes. If a file has a later edit or
the recovery data conflicts, it stops and preserves the files and journal for
review. Keep them together when collecting the startup error.

The recorded tests exercised abrupt JVM exit, including a full import halted
before publication. Native server restart and power-loss behavior still need
separate verification.

## Limits and common errors

The beta accepts a boss archive up to **32 MiB compressed**, **64 MiB outer
expanded** and **512 archive entries**. The nested library package has separate
limits of **8 MiB compressed** and **24 MiB expanded**. Each nested package must fit those bounds, including its manifest.

Export, inspect and import share the same capacity limit for decoded projects.
If you get **Busy**, give the current work time to finish before retrying.
Workshop returns HTTP `429` with `Retry-After: 5`.

- **Save your edits before converting or exporting:** save the boss first.
- **Boss changed:** reopen and review the saved boss; don't reuse an old revision.
- **Package changed:** inspect the selected file again before confirming.
- **Choose a new boss name:** use a name with no existing boss folder.
- **Missing dependency or local media:** repair the source references and export
  a complete package. Renaming a ZIP does not supply its missing files.

## Use the matching builder

The native editor and [published beta builder](https://beta.clockworkboss.com/)
use the connected server's project contract. Workshop **0.3.1-rc.2** supports
exact native **0.3.1-beta.13+build.23**. Use [the connection steps](Workshop#connect-your-build23-server)
and a fresh owner link after selecting beta. Export, inspection, fresh-name
import and explicit conversion remain separate operations.

Public [0.2.2](Public-Release-0.2.2) keeps its release-specific instructions.
See [Compatibility and testing](Compatibility-and-Testing) for current evidence.

## Keep portable import separate from asset authoring

The build.23 shared-library HTTP contract and the beta asset
editors do not turn a `.cwboss` import into a shared asset Save. Keep whole-boss
inspection/fresh-name confirmation, per-asset import review and confirmed
shared edits separate. The final [library intake matrix](Libraries-and-Assets#library-import-and-drop-coverage)
is included in the published beta builder.
Shared-library Browse/drop transfers bytes for server validation. Inspection
installs no copies and doesn't select/save/publish a boss. Whole-boss imports
retain their distinct package review and explicit fresh-name confirmation.
