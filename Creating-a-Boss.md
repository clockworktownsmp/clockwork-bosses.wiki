# Create a boss with the native wizard

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Let's get one small encounter working before we make it complicated. The
wizard creates a new boss; the full template editor is where you return for
further customization.

## Choose a starting point

1. Run `/boss template edit`, open **Templates**, then choose **New**.
2. Pick **Ready-to-fight starter**, **Start from a boss preset…**, or
   **Server default · name** when your server has selected a default.
3. Enter a new Template ID: 1–64 lowercase letters, numbers, dots, underscores
   or hyphens. Use an ID that has no existing boss folder.

The starter has 120 health, a default Warden skin, a 16-block proximity
activation radius, melee damage 8 and sonic damage 6, with an opening Combat
phase. Those are starting values, not a promise that every preset uses them.
The encounter/player-support arena is separate from the wake-up trigger.
Nothing is saved merely by opening or browsing the draft.

## Work through the eight pages

Use **Next ›**, Back or the step list. Review is available before the final
page, so you can check what remains without guessing.

| Step | What to check |
| --- | --- |
| Appearance | Select the body/skin, scale and boss-bar appearance. Preview the actual selected setup. |
| Spawn & arena | Choose saved spawn, trigger and arena. Use my location and corner controls where offered. Keep their dimensions consistent. |
| Fight settings | Set stats and player rules for the encounter. |
| Phases & moves | Add the fight stages and their moves. Select a phase, open Phase moves, and use Preview move on a selected entry. |
| Arrival | Configure emergence, Darkness and atmosphere. Use Preview arrival to inspect the presentation. |
| Sounds & music | Choose the intended sources and clips, then use Preview a selected sound… to audition them. |
| Rewards | Check the loot source and configured items. |
| Review | Read the summary and resolve each reported setup issue before creating the boss. |

The server validates the final draft, references and setup before publication.
Each phase needs damaging moves or enabled combat; an arrival animation alone
isn't a fight. An invalid or unavailable media/library reference can block
creation. The full editor's attack-animation picker is not part of the wizard.

## Reset one page without losing the rest

**Reset to default** restores the selected settings page from the starting
template or preset pinned when this draft opened. It does not blindly replace
the whole boss, and it leaves other pages' unfinished input alone. Review is
a summary, so its reset action is disabled.

Resetting Phases or a move list can restore that page's structure/order and
related override data. Review the restored list before continuing. This is a
draft operation. It doesn't rewrite the source preset or your server default.

## Create, then keep editing

Choose **Create boss** on Review and wait for the saved result. The completion
page offers **Open template editor**; its title changes from Boss creation
wizard to the normal editor. Make further changes there and **Save** them.
**Reload saved** applies saved settings to encounters already loaded.

The completion page may also offer **Spawn test boss**, subject to spawn
permission. Test in a disposable encounter. Cancel before creation does not
create the boss, while closing after a successful Create does not undo it.

## Choose the server default deliberately

In Templates, select one active template and choose **Set as default** in its
details area. The entry is marked Default. **Clear default** removes that
selection; it does not delete the template. This needs template-creation
permission and a current template revision.

The server stores a reference to the active template. Future creation drafts
read its latest saved settings; each open draft pins its source revision.
If that source changes before creation, reopen the wizard instead of bypassing
the conflict. A missing/invalid default ID or missing definition leaves no
selected default; choose Ready-to-fight starter. Unreadable settings, an unsafe
setting path or a corrupt selected template can still raise an error. Choose
the starter explicitly or repair that source rather than assuming every error
will fall back automatically.
Copied bosses keep shared library links; changing a shared move later can
affect all bosses using it. This is not an independent portable import.

See [Templates and presets](Templates-and-Presets), [Libraries](Libraries-and-Assets)
and [the playtest checklist](Playtest-Checklist).
