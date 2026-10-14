# Boss Observatory and Test Mod

Boss Observatory is the separate development testing tool for Clockwork Bosses. The server-side Test Mod runs real encounters; the browser shows progress and reports. It is **0.4.0-dev**, not a stable core feature or a published application.

## Status and compatibility

The tested development inputs use a fingerprinted **0.3.0-beta.5 core snapshot** plus Carpet. Do not substitute stable 0.2.0 or beta.6 and assume compatibility: the test hooks use version-pinned helpers and experimental API revision 1. Record exact core/Test Mod/Minecraft/Carpet and other mod versions for each run.

| Available in local development | Unfinished or unverified |
| --- | --- |
| Repeated stability encounters with cleanup assertions and durable evidence | Full native testing-profile launch → GUI → saved-results flow |
| Configurable command-driven fights and paired batches | Browser connection to the new shared server service |
| Browser import, charts, timelines and report comparisons | Complete preset authoring across both interfaces |
| Local stability Start/Stop and report downloads | Public application deployment at the intended Observatory address |

Native GUI classes, a server service and revision-checked preset storage compile. That does not make their complete workflow runtime-tested. The intended hostname is `observatory.clockworkboss.com`; a separately prepared placeholder/hosting project is not a published testing application.

## Keep encounters and tests separate

A **boss template** defines the encounter: phases, attacks, support, visuals and loot. A **test preset/scenario** defines the experiment: encounter, player count, loadouts, bot choices, repetitions, deadlines and expected outcomes.

The shared-system design keeps presets, validation, execution and results on the server, outside either editor. Runs capture their starting preset; revision checks protect concurrent edits. The native GUI and Observatory are intended to edit the same definitions. Their complete integration remains unfinished, so do not treat the existing local viewer as proof of a completed shared editor.

## Use the existing local stability runner

Use an isolated disposable server/world, never the live server. The local project needs Java 25, Node.js, cached Gradle dependencies, Carpet and matching development core inputs. From the Observatory repository, open `ui/open-fight-results.cmd`; the preview is loopback-only and needs its process running.

Choose **Server stability → Repeated encounters & cleanup**, set cycles, timeout and seed, then Start. The lab creates a fresh owned server/world, checks results and stops its own child. It refuses an occupied port rather than displacing another process. Stop preserves evidence and labels incomplete coverage separately.

The earlier local preview readiness does not establish that a migrated preview has started. Migration checks passed without a fresh server playtest or completed GUI test.

## What the first stability suite checks

The low-damage 35-HP fixture rotates empty offhand, occupied shield and full inventory cases with diamond Protection IV/Sharpness V gear and 100 arena HP. It observes four health phases and native boss death, then checks inventory, temporary potions, baseline health/effects and owned world state.

Core restoration is checked **before** the harness clears equipment/effects or disconnects actors. The harness cannot erase a failure and call that successful core cleanup. Expected outcomes, deadlines and pass/fail/not-tested results are retained per cycle.

A historical six-cycle run passed each case twice; each fight took 195 native ticks. This is a lifecycle smoke fixture, not a balanced encounter recommendation. Its evidence predates the newer GUI/service extension and was not rerun after migration.

## Commands

These commands belong to the separate Test Mod, with native owner permission, normally operator level 4. Core installation alone does not provide them.

| Command | Purpose |
| --- | --- |
| `/cwtest init` | Create missing scenario examples under `config/clockwork-test/scenarios/`. |
| `/cwtest scenario <name>` | Run a configured scenario. |
| `/cwtest batch <name>` | Run its paired/repeated variants. |
| `/cwtest stability <cycles>` | Run the stability suite on a marked disposable, empty dedicated server at ordinary tick rate. |
| `/cwtest inspect` | Show progress. |
| `/cwtest cancel` | Stop the current trial/batch. |
| `/cwtest start <template> <players> <seconds> <potions>` | Legacy ordinary-speed manual run with iron gear and a 45% potion threshold. |

The scenario reference uses diamond Protection IV, Sharpness V and drinking below 40% HP. Configure conditions to match the party you intend to test; the legacy command uses different defaults.

## Balance reports and measurements

Existing command-driven batches accept player counts, equipment/enchantments, potion thresholds, seeds and variants. Reports include win/wipe/timeout rates, duration, survivors, lowest/final HP, actual potion healing/doses, targeting and damage by phase/subphase. Final HP is captured before support cleanup changes maximum health; nested damage frames are handled separately.

Import JSON, JSONL or a batch index into **Fight Results** for charts and comparisons. JSON/JSONL copies of one run count once. Cancelled/failed runs are excluded from the balance-rate denominator. Imports stay in the tab; keep original report files. Older reports without timelines are labelled accordingly.

Compare equivalent gear, versions, settings and seeds. Supported RNG is reset/recorded, but native scheduling and addons can vary; seeds do not promise identical traces. Bots have simple melee/cautious behavior and independent reaction timing. They do not reliably dodge, kite, reproduce human decisions or execute Better Combat combos.

Acceleration changes real server tick rate on a designated disposable dedicated server, preserving movement, combat, cooldown and drinking ticks. It requires the disposable flag and no unrelated players, and restores the prior rate on orderly completion/cancellation. Stability runs stay at ordinary 20 ticks/s. This is not simplified damage math.

## Evidence and remaining coverage

Individual fights export JSON, JSONL, sampled CSV and readable text under `clockwork-test-reports`. Stability jobs retain reports, forced checkpoint journals and independently captured console output. Exact settings/artifact fingerprints help distinguish changed inputs. A crash can leave the disposable world dirty; an exit is not proof of cleanup.

Tick measurements include native execution and harness callbacks, with asynchronous work and other exclusions documented. Heap/entity growth is an observation, not proof of a memory leak. Short runs do not establish long-term stability.

Subphases, simultaneous encounters, comprehensive entry/exit/death/disconnect/reconnect cases, duplicate rewards, long soak/leak investigation and empty-server pause/rejoin need additional coverage. Fixture rewards are disabled. Carpet bots do not prove real login, networking, rendering, resource packs, poor connections or human balance.

Expanded behavior controls, overhealing and attack-level reporting, live browser balance controls and the completed shared preset editors remain future work. Use the Observatory repository's `STABILITY.md`, `SCENARIOS.md`, `TELEMETRY.md` and `TEST_EVIDENCE.md` for exact implementation limits. Keep these development results separate from [core release evidence](Compatibility-and-Testing) and [manual playtests](Playtest-Checklist).
