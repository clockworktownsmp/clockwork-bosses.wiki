# In-game editor

**Public release 0.2.2 · Minecraft 26.3 / Fabric.** [Release boundaries](Versions-and-Release-Status#release-boundaries).

You can edit your fight settings right in Minecraft. Open the server's templates or presets in the editor and adjust them there, without opening a JSON file.

```text
/boss template edit
/boss template edit my_boss
/boss template edit preset 2_players
```

The first command opens a picker with **Templates** and **Presets** tabs. The other commands open a specific file directly.

Stable 0.2.2 support [delegated editing permissions](Permissions-and-LuckPerms).
`clockwork_bosses.command.template.edit` allows active templates;
`clockwork_bosses.command.preset.edit` allows reusable presets. Either opens the
picker, which lists only the kinds you can edit. **Reload saved** separately needs
`clockwork_bosses.command.reload`. Released 0.1 retains its operator-only checks.

## Development source: compact workshop layout

The editor now matches the workshop's brown panels, copper accents, brass
headings and cream text. Minecraft's normal text size is retained. Shorter
headers, controls and list rows leave more space for settings; wide forms pair
compatible number/option fields. Filenames and structured values keep their
full width. Narrow layouts stack labels, and a stacked model leaves room for
the skin/face controls. Coordinate fields pair when there is enough room.

Save, Reload and Cancel stay together at the bottom. The **?** button toggles
expanded field/page help. A short footer and field tooltips remain available
with help collapsed. Short darkness explanations still appear by their fields.
Phase/reward dragging and scroll bounds use the same compact row measurements.

The compact layout is inherited from stable 0.2.0. Check your own GUI scale and multiplayer editor session; a later beta fixture is not a 0.2.2 acceptance result.

## Save and reload

| Button | Result |
| --- | --- |
| **Save** | Validates and writes the selected server-owned file. Running encounters do not change yet. |
| **Reload saved** | Runs the saved-template reload and applies it to all loaded bosses. Unsaved draft edits are not included. |
| **Cancel / Close** | Warns before discarding unsaved changes. |

The usual loop is **edit → Save → Reload saved → test**. If you're editing a preset, those changes only apply to templates you copy from it later. Reloading won't copy the preset's new settings into templates you've already made.

## Find the setting

The left index groups:

- Base settings, including Attacks, Targeting, and Warden effects
- Skin preview / eyes
- Spawn
- Sounds, including music, voice lines, and phase sound overrides
- Dormant darkness
- Activation
- Arena / boss bar
- Arena effects, including buffs, fight health, and the reusable potion
- Loot
- Manage phases and the configured phase pages

Scroll the left index to find more sections, and scroll the form to find more fields. Manage phases starts collapsed; expand it to show its child phase pages. Entering a page folds its nested sections. Narrow GUI layouts stack labels above inputs.

Numeric fields show inclusive limits. Hover over a field or focus it to read the same explanation used in generated comments. The GUI displays target switch chance as **0–100%**; the file stores **0–1**.

## Choose shared music in 0.2.2

Use matching 0.2.2 client/server jars. Open **Sounds → Music**, choose **Source: Library**, and select `boss1.ogg`, `boss2.ogg` or another available shared filename. Enable music, **Save**, then **Reload saved** for loaded bosses. Choose **Template** to keep using the selected template's own `sounds/` folder.

The dropdown retains a missing current filename so you can see and repair it; it doesn't silently choose another track. The focused file help identifies the shared folder even if the generic section footer still mentions template sounds. This editor selects existing library files; global uploads/replacements/deletion belong to the owner-only [Workshop Music Library](Sounds-and-Music#shared-music-library-022).

The matching 0.2.2 editor hides transport-only `_documentation` from editable settings. If an older client shows a raw Documentation section, confirm the installed client jar and restart after replacing it. Reloading a template cannot update client code.

## Overrides and mode switches

**Base / inherit** explicitly stores `null` for an override. An empty event sound filename disables that event. Unknown structured settings are preserved.

Mode-specific controls appear only when relevant:

- Box arenas show min/max coordinates; radius arenas show radius.
- Activation shows area corners, a radius, or redstone block coordinates.
- Recovery subphases hide combat controls but retain their values if you switch back to Attack.
- Optional coordinates do not become active just because you open the page or save something else.

## Reorder phases and subphases

Use the drag handle, or the Up/Down buttons for a keyboard-friendly route. While dragging, use the wheel or move near the list edge to reach other rows. Escape or dropping outside the list cancels the move.

You can try a new order in your local draft before you Save. After reordering health phases, check their descending cutoffs. See [Phases and subphases](Phases-and-Subphases).

## Safe saves

- Operational requests require authorization and a server-issued session token. Stable 0.2.2 check the relevant edit/reload node, with game-master fallback. Closing your own session remains possible after revocation.
- Sessions expire after 30 minutes and clear on disconnect.
- Revision checks reject stale edits if another admin or a hosting panel changed the file.
- One rolling `template.json.gui-backup` retains the previous file.
- The server acknowledges a save only after writing and rereading its file.
- Invalid edits aren't saved. Version 0.1 checks numeric size, precision, and exponents before arithmetic, and uses exact decimal comparisons for editor limits.

If the editor says your save is stale, somebody or something changed the file after you opened it. Reopen it and compare the newer settings before trying again. If a preview fails, check the client log for the warning from that refresh.

Use [Skins and face controls](Skins-and-Face-Controls) for the model preview and [Loot](Loot) for the item picker.

## Development source: shared definitions

The later schema foundation uses the same core field labels, help, types and
validation limits as this editor. Addon declarations also feed the schema export.
The automatically managed `format_version` is hidden from editable fields.
For a registered action, **Action default** writes null and uses that setting's
declared default. It does not copy a parent's `action_settings`. Base/parent
inheritance for ordinary phase/combat overrides retains its existing meaning.

Shared definitions are included in stable 0.2.2. The old optional-client test jar is historical and must not be used to infer current support. See
[Templates and presets](Templates-and-Presets#development-source-format-and-schema).

## Development source: shared control visibility

Action and geometry controls now use one shared visibility rule with the
exported schema. Legacy attack children expose their attack budget; recovery
children expose duration. Registered actions use their own Action settings.
Melee-only actions hide Sonic overrides, and Sonic-only actions hide melee.
Recovery/roar/burrow hide unused combat overrides. Hidden values remain stored
so switching back does not lose them. The core roar's filename control and saves
apply the same lowercase OGG rules as other sounds. These definitions are included in stable 0.2.2; real addon-specific editor interactions still need their own playtest.

## Experimental addon controls

With stable 0.2.2, compatible installed action addons appear in the subphase Type dropdown alongside core actions. Their declared fields appear under **Action settings**. The server supplies labels, help, defaults, choices and ranges; clients generate ordinary number fields, boolean choices and text/dropdown controls from those descriptions.

The server sends descriptions of the settings, not Java code for the client to run. That means an addon using native visuals can provide these controls from the server without players installing the addon. New assets, renderers, entities, or custom networking may still need a client installation.

Changing Type resets `action_settings` to the selected action's defaults. Other stored native combat overrides remain preserved; controls irrelevant to the action are hidden. Missing/null declared scalar settings use their registered defaults. Unknown settings remain preserved without becoming arbitrary editable/executable fields.

Saves are validated against the server's action catalog. Missing action IDs and invalid settings fail validation. Installing a new addon requires a restart; Reload saved cannot discover new Java classes. Try [the lightning walkthrough](Lightning-Addon-Walkthrough) for a concrete example. Server-only editor interaction and runtime behavior still need in-game verification.

## Development source: pupil controls

**Skin preview / eyes → Pupils** now has visibility, independent X/Y size,
left/right offsets and a Both/Left/Right positioning cross pad. Reset restores
automatic placement; -1 follows the inner/bottom edge of the owning eye. Scale
1 gives a one-pixel pupil. Pupils move with their eyes and clip to fit them.
The website exposes the same settings and previews; imported omissions remain
unchanged. See [Skins and face controls](Skins-and-Face-Controls#development-source-pupil-controls).

Pupil controls are included in stable 0.2.2. The separate Workshop uses the connected server schema to expose supported fields. Real multiplayer visual checks remain separate from the recorded stable evidence.
