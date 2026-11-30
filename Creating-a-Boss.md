# Create a boss with the native wizard

**Development 0.3.1-beta.17+build.5 · Minecraft 26.3 / Fabric.** The supplied build is not yet promoted to the official beta. Public [0.2.2](Public-Release-0.2.2) stays separate.

Let's get one small fight working, then build on it. Start a new boss in the
wizard. Once it's created, use the full template editor to keep working on it.

## Choose a starting point

1. Run `/boss template edit`, open **Templates**, then choose **New**.
2. Pick **Ready-to-fight starter**, **Start from a boss preset…**, or
   **Server default · name** when your server has selected a default.
3. Enter a new Template ID: 1–64 lowercase letters, numbers, dots, underscores
   or hyphens. Use an ID that has no existing boss folder.

The starter gives us 120 health, a default Warden skin, a 16-block proximity
activation radius, melee damage 8 and sonic damage 6, and an opening Combat
phase. Check those values again if you choose a preset; it can have different
settings. Keep the encounter/player-support arena separate from the trigger
that wakes the boss. Opening the draft and looking around won't save anything.

## Work through the eight pages

Use **Next ›**, Back or the step list to move around. You can open Review
before the last page if you want to see what still needs doing.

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

Before the boss is published, the server checks the finished draft, its
references and its setup. Give each phase damaging moves or enable combat;
an arrival animation by itself won't give the boss a fight. Missing or invalid
media/library references can block creation too. For attack-animation choices,
open the full editor after creation; that picker isn't in the wizard.

## Reset one page without losing the rest

Want to start one page over? **Reset to default** puts that settings page
back to the template or preset values captured when you opened this draft.
Your unfinished work on the other pages stays there. Review only summarizes
the setup, so you can't reset it.

Check the list after resetting Phases or moves. Reset can bring back that
page's structure, order and related overrides too. You're changing this draft;
the source preset and server default stay as they were.

## Create, then keep editing

On Review, choose **Create boss** and wait for the save to finish. Then choose
**Open template editor** to keep going. The title changes from Boss creation
wizard to the normal editor, so you can tell where you are. **Save** any further
changes there. Use **Reload saved** to apply them to an encounter that's already loaded.

You may also see **Spawn test boss** if you have spawn permission. Use a
disposable encounter for the first test. Cancel before creation and no boss
is created. Once Create succeeds, closing the screen won't undo it.

## Choose the server default deliberately

To choose your server's starting boss, select one active template in Templates
and use **Set as default** in its details. You'll see it marked Default.
**Clear default** removes the selection and keeps the template. You'll need
template-creation permission and the current template revision for this.

The default points to the active template. New drafts read its latest saved
settings, then keep that source revision while you work. If someone changes
the source before you create the boss, reopen the wizard to resolve the conflict.

If the default ID is missing or invalid, or its definition is missing, there's
no selected default; choose Ready-to-fight starter. Unreadable settings, an
unsafe setting path or a corrupt selected template can still produce an error.
Choose the starter yourself or repair that source. Don't count on every error
falling back automatically.

Copied bosses keep their shared library links. If you change a shared move
later, every boss using it can pick up that change. Use an independent portable
import when you need independent copies.

See [Templates and presets](Templates-and-Presets), [Libraries](Libraries-and-Assets)
and [the playtest checklist](Playtest-Checklist).
