# Loot

Version 0.1 includes a **Loot** page for templates and presets. Choose **Entry editor** for built-in item rewards, or **Datapack table** for a server loot-table ID.

Enable loot, choose the reward source, and decide whether to keep or replace vanilla table drops. Missing loot sections stay disabled.

## Add item rewards

1. Open the template or preset in the [editor](In-Game-Editor).
2. Open **Loot** and choose **Entry editor**.
3. Open **Reward entries → Add item**.
4. Search the creative-style icon grid, using native creative categories and vanilla/mod item IDs.
5. Set the item's quantity range and independent drop chance.
6. Add, reorder, edit, or remove entries as needed.
7. **Save**. For an active template, use **Reload saved** to apply saved changes to loaded bosses.

Each entry has its own chance. Treat entries as independent reward rolls rather than assuming the list chooses only one item.

Basic entries grant **default items**. Advanced enchantment/component editing is a future extension; it is not part of the 0.1 entry editor.

## Use a datapack table

Choose **Datapack table** and enter the server loot-table ID in the Loot page. Configure enabled state and the keep/replace-vanilla-drops option, then Save and Reload saved as appropriate.

Switching sources retains existing datapack IDs, entries, and unrelated extension data. You do not need to delete one setup to try the other.

## Configuration fields and limits

The Loot section contains these fields:

| Field | Meaning |
| --- | --- |
| `enabled` | Enables or disables loot. |
| `source` | `entries` for built-in item rewards or `table` for a datapack table. Omission preserves the legacy table source. |
| `loot_table` | Server loot-table ID used by the table source. |
| `vanilla_drops` | `keep` retains vanilla table drops; `replace` replaces them. |
| `entries` | A named object containing 0–32 built-in reward entries, not an array. |

Each item entry uses `type: "item"` and these fields:

| Field | Meaning and limit |
| --- | --- |
| `item` | A registered, non-air item ID, at most 256 characters. |
| `min_count` | Inclusive minimum quantity, integer 1–64. |
| `max_count` | Inclusive maximum quantity, integer 1–64; must be at least `min_count`. |
| `chance` | Independent drop chance: 0–1 in the file, displayed as 0–100% in the GUI. |

A reward list supports at most **32 entries**. Entry keys are **1–48 characters**, using lowercase letters, digits, underscores, or hyphens.

This partial template gives `reward_1` an independent 25% chance to grant 2–5 diamonds and replaces vanilla table drops:

```json
{
  "loot": {
    "enabled": true,
    "source": "entries",
    "loot_table": "",
    "vanilla_drops": "replace",
    "entries": {
      "reward_1": {
        "type": "item",
        "item": "minecraft:diamond",
        "min_count": 2,
        "max_count": 5,
        "chance": 0.25
      }
    }
  }
}
```

Use `"vanilla_drops": "keep"` if you want to retain the vanilla table drops as well. Merge the example into the existing template, then Save and Reload saved as appropriate.

## When rewards run

Native rewards run once on committed death. An empty reward list skips native table/context construction. Invalid saves retain the previous file.

Preset edits affect future template copies only. Test the active template's rewards with an actual encounter death after saving and reloading it.

## Editing safely

Use the field limits shown by the editor and its validation feedback. Version 0.1 bounds numeric text, precision, and exponents before formatting or arithmetic. Extreme imported percentages remain visible in compact form; invalid edits publish nothing.

The searchable entry editor is available in 0.1. You do not need a datapack just to add ordinary item quantities and chances.
