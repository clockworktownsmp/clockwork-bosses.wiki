# Loot

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

The reference below retains earlier version-specific details. For this beta's
current editor and transferable assets, start with [Libraries](Libraries-and-Assets),
[the editor](In-Game-Editor) and [portable boss projects](Portable-Boss-Projects).
Use the installed build's schema, action catalog and permission checks when
authoring or integrating an addon. The action API remains experimental and
requires exact-core compatibility. [Testing](Compatibility-and-Testing)
records the current beta evidence and its limits.


<details>
<summary>Earlier version reference and checkpoint notes</summary>

Want the boss to drop a few diamonds, or use a loot table you've already made? Version 0.1's **Loot** page lets you set rewards on templates and presets. Choose **Entry editor** for built-in item rewards or **Datapack table** for a server loot-table ID.

Enable loot, choose the reward source, and decide whether to keep or replace vanilla table drops. Missing loot sections stay disabled.

## Add item rewards

1. Open the template or preset in the [editor](In-Game-Editor).
2. Open **Loot** and choose **Entry editor**.
3. Open **Reward entries → Add item**.
4. Search the creative-style icon grid, using native creative categories and vanilla/mod item IDs.
5. Set the item's quantity range and independent drop chance.
6. Add, reorder, edit, or remove entries as needed.
7. **Save**. For an active template, use **Reload saved** to apply saved changes to loaded bosses.

Each reward entry gets its own drop roll. You could get several rewards from one kill, so don't treat the list as a choice of one item.

Basic entries give players **default items**. You can't edit advanced enchantments/components in the 0.1 entry editor yet; that's a future extension.

## Use a datapack table

Choose **Datapack table** on the Loot page and enter your server loot-table ID. Enable it, choose whether to keep or replace vanilla drops, then Save. Use Reload saved when you want those saved settings applied to a loaded boss.

You can switch sources without deleting your existing datapack IDs, entries, or unrelated extension data. That lets you try the other setup and keep what you already have.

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

Rewards roll once when the boss actually dies. If the reward list is empty, the mod skips building the native table and context. An invalid save leaves the previous file intact.

Changing a preset only affects templates you copy from it afterward. To test loot, save and reload your active template, then actually kill its boss.

## Editing safely

Use the field limits shown by the editor and its validation feedback. Version 0.1 bounds numeric text, precision, and exponents before formatting or arithmetic. Extreme imported percentages still appear in compact form, but invalid edits aren't saved.

The searchable entry editor is available in 0.1. You do not need a datapack just to add ordinary item quantities and chances.

</details>
