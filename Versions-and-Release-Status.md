# Versions and release status

Use this page to choose the right instructions. A mod jar, a website release and a testing-tool build are separate things. Matching version numbers are not required; explicit compatibility is.

## Recorded status

This summary uses the October 13, 2026 checkpoint and the subsequent migration handoffs. Hosted versions were not refreshed during this documentation update. Check the selected host's `build-info.json` and the running server status before relying on a combination.

| Component | Recorded version | What that means |
| --- | --- | --- |
| Stable Clockwork Bosses | **0.2.0** | Preserved stable baseline for Minecraft 26.3/Fabric. Includes merged Workshop integration, optional-client fallback, permissions, schema and experimental API revision 1. |
| Local core checkpoint | **0.3.0-beta.6** | Packaged and automatically tested. Adds encounter PvP protection, Better Combat/potion handling and cosmetic face rules. Not deployed; real multiplayer checks remain pending. |
| Production Workshop website | **0.2.2** | Last verified hosted production release, with saved-draft publication safeguards. A later local build does not update it. |
| Beta Workshop website | **0.3.0-rc.3** | Last verified hosted beta, declaring mod **beta.4**, **beta.3** and **0.2.0** only. It blocked beta.6 writes and lacked its new face controls. |
| Local Workshop source | Beta.6 schema/controls | Passed local regression/browser checks. Isolated Save/Publish fixtures do not prove live-account/cloud publishing. |
| Test Mod / Boss Observatory | **0.4.0-dev** | Separate local development tool using a fingerprinted beta.5 development core snapshot. Not a stable core feature or a published application. |

Do not infer that beta.6 is supported by a host because beta.4 works. The mod's gate checks an exact compatible-version declaration and required capabilities. [Workshop](Workshop#website-compatibility) explains the selection and write rules.

## What stable 0.2.0 includes

Install one universal core jar with Fabric API. No separate web companion is needed. Optional Workshop access uses an outbound TLS WebSocket to a separate Cloudflare relay; no website or inbound web listener is bundled.

Players without the core use native presentation/gameplay fallback. Modded clients need the matching core for the native editor, custom appearance/audio and enhanced presentation. Other installed mods/addons can still require client copies.

The addon API is **experimental revision 1 even in a stable core release**. Exact core pins and addon-specific testing still apply; there is no arbitrary-mob or cross-version binary compatibility promise.

## What beta.6 adds

- Encounter PvP protection with fresh arena checks; attributed player harm is blocked while boss/environmental harm remains separate.
- Potion placement that reads actual inventory and leaves personal equipment in place, including Better Combat two-handed cases. Full inventories fail safely.
- Angry, Neutral, Curious and Sad eyebrow shapes, independent rotation and optional cosmetic rules for attacks, hits and target changes.
- Automatic template-list/autocomplete refresh after successful publication. Running encounters still require `/boss reload` to apply changed settings.

The checkpoint passed 56 native server tests without Better Combat and 63 with it, including a separate 63-test Better Combat/Lithium run, native face/editor checks and 68 local website checks. [Compatibility and testing](Compatibility-and-Testing#local-tested-checkpoint-030-beta6) records exact versions, additional results and limits. These are not real networked multiplayer tests.

## Unfinished work

The Observatory native GUI, dedicated testing-profile launcher and browser connection to the shared testing service are not a completed, runtime-verified flow. The existing local stability runner and imported report viewer have earlier evidence; that evidence does not validate the newer GUI extension.

Combat reactions, stagger/vulnerability, expanded combat APIs and arbitrary mob support remain roadmap work. Cosmetic hit expressions are not combat reactions.

## Reading old evidence

Earlier release and preview sections retain their counts and results as history. A statement that a feature was “source only” or a host was “current” refers to that section's original checkpoint. Use this summary and the later exact artifact results for current instructions.

The migration preserved artifacts/history and passed compilation/UI checks without a fresh runtime playtest. It did not commit, push, install or deploy the projects. [The playtest checklist](Playtest-Checklist) records the human checks still required.
