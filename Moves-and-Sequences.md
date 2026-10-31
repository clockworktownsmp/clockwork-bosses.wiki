# Moves and move sequences

This guide is for **development 0.3.1-beta.2+build.14**. Use the matching full
server jar and one matching full or companion jar on each modded client. These
controls are separate from released 0.2.2 and the 0.3.0 beta baseline.

A move is an attack or action you can reuse. A phase's **Move sequence** says
which moves this boss runs and in what order. Make a fireball once, then use it
in several encounters without rebuilding it each time.

## Create and save a move

1. Open `/boss template edit <template>` and choose **Moves** in the left index.
2. Choose **New move**. The chooser filters **Built-in** and **Addons** actions;
   search by name or addon. Pick **Effect** and **Create selected move** for a
   custom visual/damaging attack. Installed addons and ordinary Combat, Recovery,
   Roar, Burrow or Summon actions use the same flow.
3. Give it a **Name**. **Advanced: move ID** exposes its stable link ID before
   the first save. IDs use 1–48 lowercase letters/numbers/underscores/hyphens and
   start with a letter or number. Renaming the display name doesn't break links.
4. **Build move with questions** opens the attack wizard for an Effect move.
   **Edit / preview shared move** opens its full controls. Non-Effect actions use
   **Edit shared move settings** and their own declared fields.
5. Use **Apply to move**, then **Save shared move**. Apply changes the open draft;
   it doesn't save the shared library. A new move can't be used until saved.

Start with [a tracking fireball](Making-a-Tracking-Fireball) if you want a complete
worked example. The built-in Effect needs no external addon.

## Add it to a phase

Open the phase's **Move sequence**, choose **+ Add move**, then select from
**Saved**, **Built-in** or **Addons** in **Choose a move**. Click **Use selected
move**. Merely browsing or cancelling doesn't change the boss draft.

Saved entries link to the library. Built-in/addon entries keep settings directly
on that sequence entry. You can use **Save as reusable move** to explicitly turn
a direct entry into a library move. Use **Duplicate as a new move** for an
independent shared copy. A move cannot contain another move link.

Order the sequence, save the boss template and use **Reload saved** for loaded
encounters. Saving the shared move and saving the boss are separate operations.
Preset edits affect future copies; they don't update existing boss templates.

## Shared, boss-specific and this-use settings

| Where you edit | What changes |
| --- | --- |
| **Edit shared move (all bosses)** / **Save shared move** | The library move. Linked bosses inherit the changes when their saved settings reload. |
| **Customize for this boss** | A sparse override on this template, applied to every use of that move on this boss. Save the boss afterward. Other templates and the shared move are untouched. |
| This sequence entry's move options | Just this use: the supported target override and, for Effect moves, damage multiplier. |

Boss settings you haven't overridden keep inheriting later shared edits. **Inherit**
restores a field; **Reset this boss to shared defaults** clears that boss's move
patch. Objects merge, while an overridden array is one whole replacement. The
sequence entry is applied after the shared move and boss-specific patch.

An Effect's per-use damage multiplier is **0–10**, default **1**, and scales both
travel/shape damage and explosion area damage. Zero removes those damage amounts;
an explicitly enabled push-without-damage policy can still move players. Summon
supports its target override. Other actions use their own damage/target fields;
leave unsupported per-use choices at Move default / multiplier 1.

## Import, export and backups

Use **Export move** or **Export all** to save a `.cwmove` ZIP package. **Copy folder**
copies the export directory. Drag a package onto Moves, or enter its path and
choose **Import file**. Review conflicts before choosing:

- **Import as new copies** creates independent IDs.
- **Update matching IDs** replaces the matching shared moves; every linked boss
  can receive those changes after reload. It is not a boss-only customization.

Packages contain move documents and their supported custom effect-image/sound-cue
dependencies. They contain settings, not Java code. Required addon actions must
still be installed. The importer validates assets, revisions and references;
stale changes are refused and replaced documents are backed up. An in-use move
cannot be deleted. Don't bypass a conflict to overwrite someone else's edit.

The server library is `config/clockwork-bosses/custom-moves/`. Its limit is **128
moves**, **512 KiB per move**, and **8 MiB per imported/exported package**. A boss's
plain template JSON contains move links, not a replacement for a `.cwmove`
package. Keep the library and required media with your server backups.

## Built-in Summon and external addons

**Summon mobs** is built into this development core. It offers allowed regular
hostile mobs and hostile chickens, count **1–64**, spawn radius, warning, lifetime,
health and speed controls. Native AI/gamerules still apply. The boss can fight
during the wave; action-owned summons/offspring are temporary and cleaned up when
the action ends. Wither and Ender Dragon summoning remain future work; Giant is
excluded because it has no functional native attack.

The four external actions are **Example lightning**, **Returnable fireball**,
**Wither skull shot** and **Summon baby zombies**. Install their exact build.14
compatibility set on the full-core server and restart. Their existing IDs and
behavior are retained; there are **54 declared scalar settings** across them.
Baby Zombies allows **1–64 per wave**, default 4, not 64 per player.

The returnable Fireball addon fires native projectiles that do not home after
launch. Use the built-in travelling Effect for the tutorial's continuously
tracking fire sphere. See [the addon guide](Attack-Addons) and
[all addon settings](Attack-Addon-Settings).
