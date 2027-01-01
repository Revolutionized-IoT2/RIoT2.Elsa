# Changelog

All notable changes to `RIoT2.Elsa`. A version is released by pushing a git tag. CI then builds and
pushes the Docker image to GitHub Container Registry.

## [Unreleased]

- Added: the template `system-health.json`. The orchestrator's system state report (Orchestrator 1.29.0) sets a
  "System healthy" variable, and a device that didn't recover sends a push notification.
- Changed: Elsa 3.12.0 (package `RIoT2.Elsa.Workflows` 2.5.0). The first start migrates the database, so back up
  `/app/Data` before you upgrade; going back to 2.4.0 needs that backup.
- Security: .NET runtime 10.0.16 base image, and `YamlDotNet` 18.1.2 (GHSA-r5w3-c3gf-w53h).
- Fixed: the designer's catalog said "Elsa 3.9.0" whatever the engine's version.

## [2.4.0] - 2026-12-08

- Added: the template `defa-power-prices.json`. The Electricity Price device's `prices` series (RIoT Trigger) goes to
  DEFA Power's `prices` command (RIoT Output) whenever it changes, so each charged quarter-hour is costed with its spot
  price. It is the forwarding the EV charging guide described, as a template.
- Fixed: updated `RIoT2.Core.*` to 2.5.1, which fixes `LenientStringConverter` throwing `NotSupportedException` on
  `Dictionary<string, TValue>` keys (such as `ValueSchema.Properties`).

## [2.3.0] - 2026-12-01

- Added: the template `monthly-charging-report.json`. On the 3rd of every month at 08:00 (RIoT Schedule `daily`, RIoT
  Compare on the day) DEFA Power's `createReport` writes last month's EV charging cost report; the `monthlyReport` report
  that follows (a second RIoT Trigger) is mailed with its CSV and PDF as attachments by a Messaging device's `mail`
  command, when it is last month's (RIoT2.Net.Devices with the charging cost report).
  `ActivityPackTests` runs its mail path and the guide's prices forwarding script.
- Added: the template `voice-assistant.json`. A voice satellite's transcript goes to RIoT Run LLM (tools `ReadValues`
  and `SendCommands`, the commands you allow), and RIoT Output speaks the answer with the satellite's Speak command
  (the Voice satellite device, RIoT2.Net.Devices 2.3.0); a failed run says a short apology.

## [2.2.0] - 2026-11-14

- Added: the template `sauna-ready-announcement.json`. When the sauna gets above 80 °C, a Google Cast speaker says
  "Sauna is ready" (RIoT Trigger, RIoT Threshold, RIoT Output to the Speak command of a Google Cast speaker device,
  RIoT2.Net.Devices 2.2.0). It speaks again after the sauna has cooled below 60 °C.
- Changed: Elsa 3.9.0 → 3.10.1; the database is migrated on the first start (new bookmark queue dead-letter and
  workflow inbox tables). Existing workflows and runs read back unchanged.
- Changed: `RIoT2.Core.*` 2.3.0 → 2.4.2 (includes the MQTT fix that holds the connected handlers until the
  subscriptions are in place), `Grpc.AspNetCore` 2.84.0 → 2.85.0, `Microsoft.EntityFrameworkCore.Sqlite`
  10.0.12 → 10.0.15 (11.x needs .NET 11), `MSTest.Sdk` 4.4.1 → 4.5.3 with `Microsoft.NET.Test.Sdk` 18.12.0.
- Changed: SQLitePCLRaw 3 (brought by Elsa 3.10) ships the native SQLite itself, so the old
  `SQLitePCLRaw.lib.e_sqlite3` 2.1.12 pin, which would add a second copy, is replaced by
  `SQLitePCLRaw.bundle_e_sqlite3` 3.0.5 (SQLite 3.53.4).

## [2.1.0] - 2026-11-04

Forecasts and command plans ([ADR 0019](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/adr/0019-forecasts-and-command-plans.md)).
Built on `RIoT2.Core.Contracts` 2.3.0. Needs Orchestrator 1.23.0 for the new activities; existing workflows are unchanged.

- Added: **RIoT Forecast** (`RIoT2.RIoTForecast`). It reads a window (`all`, `today`, `tomorrow`, `next` hours,
  `range`) of a forecast report and gives `Min`, `Max`, `Average`, `Sum`, `Current`, `Complete`, `Points`, the `Rank`
  `Lowest` and `Highest` points, and the whole `Summary`. It continues on `Done`, or on `Unavailable` when there is no
  forecast yet or, with `RequireComplete` (the default), it doesn't cover the window.
- Added: **RIoT Command Plan** (`RIoT2.RIoTCommandPlan`). It gives the orchestrator a list of `{ at, value }` steps for a
  command, also as Run LLM's JSON answer (`{ "steps": [...] }`) or forecast points (`start`). The plan replaces the
  command's previous one, and empty steps end it. It continues on `Done` with `PlanId` and `StepCount`, or on
  `Failed` with `Error`.
- Added: `IRIoTDataService.GetForecastAsync`, `SubmitCommandPlanAsync` and `CancelCommandPlanAsync`, with default
  implementations, so other implementations still compile. The remote host calls `GET /api/v2/forecasts/{id}` and
  `/api/v2/command-plans`.
- Added: Run LLM's `PlanCommands` tool (`LlmTools.PlanCommands`), which plans values of the allowed commands.
- Added: the selector setting `forecastOnly` (`RIoTForecastOptionsProvider`); the designer then lists only forecast
  reports.
- Added: the templates `forecast-preheat.json` (preheat before a cold day in today's cheapest price slots) and
  `llm-heat-schedule.json` (a language model plans the heat pump when the forecast drops below 3 °C).

## [2.0.0] - 2026-11-03

The integrated designer, the embedded mode and Run LLM ([I55](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-3-4.md#i55-integrated-workflows-and-run-llm-m),
[ADR 0016](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/adr/0016-integrated-workflows-and-llm.md)). Breaking: read the
[upgrade notes](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/guides/upgrading.md#integrated-workflows-and-run-llm-elsa-200-orchestrator-1210-ui-1110)
first. Existing workflows load unchanged.

- Removed: Elsa Studio (`RIoT2.Elsa.Studio`), Elsa Identity with its built-in admin login and
  `ELSA_IDENTITY_SIGNING_KEY`, and the Elsa Workflows API. Workflows are designed on RIoT2.UI's
  *Workflows* page through the orchestrator (Orchestrator 1.21.0, UI 1.11.0).
- Added: the `RIoT2.Elsa.Workflows` package with every activity, `AddRIoT2Workflows()` and the
  workflow management service, so the orchestrator can run workflows itself (its default since
  1.21.0). The container is now for `RIOT2_WORKFLOW_MODE=remote`, under the compose profile
  `remote-workflows`.
- Added: `/riot/workflows` on the host (list, catalog, save, import, export, versions, publish,
  retract, delete, runs and cancel; Viewer, Admin and Operator policies). The orchestrator's
  `/api/workflows` forwards to it in the remote mode.
- Added: the **Run LLM** activity (`RIoT2.RIoTRunLlm`). It sends instructions and input to a
  language model through a connection kept by the orchestrator, answering as text or as JSON checked
  against a schema. Optional tools read values (`ReadValues`) and send allowed commands
  (`SendCommands`), within command, tool call and time limits. The host runs it with
  `POST /api/llm/run` on the orchestrator.
- Changed: Elsa 3.7.1 → 3.9.0; the database is migrated on the first start. Saved workflows' type
  names (`RIoT2.RIoTTemplateItem` and the old `RIoT2.Elsa.Studio.Models.RIoTTemplateItem`, `ElsaReport`,
  `CommandConfirmation`, `Command`, `Variable`) are registered aliases, so they read back as before.
- Changed: the C# namespaces are `RIoT2.Elsa.Workflows.*`; activity type names stay `RIoT2.*`.
- Fixed: the triggers in `templates/` now have `canStartWorkflow`, so imported templates start.
- Changed: also references `RIoT2.Core.Http` 2.0.0 (the outbound URL policy).

## [1.11.0] - 2026-11-03

The activity pack ([I48](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-3-4.md#i48-elsa-activity-pack-m), [automation guide](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/guides/automation.md)).
No port, user or volume changes; existing workflows are unchanged.

- Added: `RIoT Schedule`, a trigger at a local time of day or at sunrise or sunset (with an offset),
  on chosen days, fired by the new `ScheduleService`. New optional settings `RIOT2_LATITUDE` and
  `RIOT2_LONGITUDE` for sunrise and sunset.
- Added: `RIoT Compare` and `RIoT Threshold` (hysteresis), which use the triggering report when no
  value is given; `RIoT Debounce` and `RIoT Throttle`, with state kept between runs by key (in memory).
- Added: `RIoT Wait for state`, which suspends the workflow until a report has a value, or times out;
  it resumes on the same stimulus as `RIoT Trigger`.
- Added: `RIoT Notification` (a push or a mail through a Messaging device's command) and
  `RIoT Webhook` (outbound policy purpose `webhook`).
- Added: the workflow templates `templates/motion-light.json` and `templates/price-based-heater.json`,
  generated from code and tested to import like Elsa Studio's import.

## [1.10.0] - 2026-11-03

- Changed: built on `RIoT2.Core.Contracts`, `.Mqtt` and `.Hosting` 2.0.0 ([I45](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-3-4.md#i45-core-20-remove-compatibility-layers-m)): no Newtonsoft.Json
  through Core. No change to the activities, the wire format or the settings.

## [1.9.0] - 2026-11-02

A command activity that waits for the device ([I36](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-3-4.md#i36-sync-and-command-status-in-the-ui-m), [design 7.1](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/design/reliable-delivery.md) phase 4). No port, user,
volume or variable changes; existing workflows are unchanged.

- Added: "RIoT Command with confirmation" (`RIoTConfirmedCommand`). It sends the command like RIoT
  Output, through `POST /api/v2/commands` with `"wait": true` and a timeout of 1 to 50 seconds
  (default 30), and continues on `Done` (`executed`, `duplicate`, or `sent` to a node that doesn't
  report results) or `Failed` (`failed`, `unknownCommand`, `expired`), with `Status` and `Error` as
  outputs. Needs Orchestrator 1.4.0 or later.
- Security: ASP.NET Core WebAssembly packages 10.0.14 and `Microsoft.AspNetCore.SignalR.Common`
  10.0.14 (pinned over Elsa Studio's 10.0.3): GHSA-g27p-qf6j-c96c, GHSA-qjpx-jqm5-h2c4,
  GHSA-334f-vvp4-7g6p.

## [1.8.0] - 2026-11-02

The optional security mode's seams ([I34](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-2.md#i34-security-seams-with-the-mode-fixed-at-off-m), [design 7.5](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/design/security-mode.md) phase S0), with RIoT2.Core 1.18.0 (was 1.14.1).
No port, user, volume or JSON changes; with the default mode `off` nothing is enforced, and Elsa
Studio's login is unchanged.

- Added: `POST /riot/trigger/{id}` and the gRPC trigger service have the `Operator` policy, which
  the `LocalTrust` scheme passes while the mode is `off`. Elsa's own authentication stays the
  default scheme.
- Added: `RIOT2_SECURITY_MODE` (only `off` is accepted; `audit` or `on` stops the start),
  `RIOT2_SECURITY_FEATURES`, `RIOT2_API_KEY` (sent in `X-RIoT2-Key` on calls to the orchestrator)
  and `RIOT2_CORS_ORIGINS` (used once the `api` feature exists; any origin while `off`, as before).
- Added: `RIOT2_MQTT_TLS` and `RIOT2_MQTT_CA_FILE` connect to a TLS broker.
- Changed: the orchestrator client passes the outbound URL policy (allow-all while `off`).
- Changed: an empty configuration command (`null`) is logged as a warning, where it threw a
  `NullReferenceException` that was logged as an error. Built with the nullable-annotated Core.

## [1.7.2] - 2026-11-02

Supply chain ([I33](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-2.md#i33-supply-chain-s)). No port, user, volume, variable or JSON changes.

- Build: the Dockerfile's base images are pinned by digest (`<image>:<tag>@sha256:...`), rebuilt on
  the current .NET 10 / base image patches. Renovate updates the digests.
- The image carries an SPDX SBOM and a provenance attestation; the tag now names an image index.
  `docker pull` and compose are unaffected.
- Build: `renovate.json` extends the shared Renovate preset ([I33](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-2.md#i33-supply-chain-s)). Renovate opens grouped
  update pull requests once the app is installed (MA7).
- Build: the shared `Directory.Build.props` sets `Nullable=enable` for every project ([I32](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-2.md#i32-nullable-reference-types-m)).
  The projects here already had it, so nothing changes.
- Build: the threading analyzers ([I31](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-2.md#i31-async-cleanup-part-2-and-threading-analyzers-m)) run in every project from the shared
  `Directory.Build.props` and `.editorconfig`: a blocking wait, `async void` or an unobserved task
  fails the CI build. No change to the shipped binaries.

## [1.7.1] - 2026-11-01

- Fixed: the image starts again (1.7.0 failed with `FileNotFoundException` for
  `Microsoft.Bcl.AsyncInterfaces`): built with RIoT2.Core 1.14.1, whose `RIoT2.Core.Mqtt` declares
  that dependency ([I28](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-2.md#i28-narrow-references-and-generated-models-m)). Don't run 1.7.0.

## [1.7.0] - 2026-11-01

Narrow Core references ([I28](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-2.md#i28-narrow-references-and-generated-models-m), plan M1 step 4), with RIoT2.Core 1.14.0. No port, user, volume,
variable or JSON changes.

- Changed: references `RIoT2.Core.Contracts`, `RIoT2.Core.Mqtt` and `RIoT2.Core.Hosting` instead of
  the `RIoT2.Core` facade, so the image no longer carries the device SDK, the node runtime or Quartz.

## [1.6.0] - 2026-11-01

System.Text.Json on the wire ([I25](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-2.md#i25-systemtextjson-on-the-wire-m)), with RIoT2.Core 1.11.0. No port, user or volume
changes; the orchestrator responses and MQTT messages Elsa reads are the same.

- Changed: the report value an `RIoTData` activity returns holds a `JsonElement` for an entity
  (it was a Newtonsoft `JObject`), the same as the trigger data of `RIoTTrigger`; numbers, text and
  booleans are unchanged.
- Tests: `GoldenMessageTests` reads the orchestrator's template listings from the new golden files
  `http/templates-*.json` ([I23](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-2.md#i23-orchestrator-restructure-m)). No code change.

## [1.5.0] - 2026-11-01

Metrics ([I22](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-2.md#i22-metrics-m), design 7.4 phase 4), with RIoT2.Core 1.10.0.
No port, user or volume changes.

- Added: the meter `RIoT2.Elsa`: `riot2.workflow.triggers` (by result, `received` or `duplicate`, and
  transport) and `riot2.workflow.faults` (faulted workflow executions, by definition id).
- Added: `OTEL_EXPORTER_OTLP_ENDPOINT` exports them, with `riot2.mqtt.*`, ASP.NET Core and runtime
  metrics, over OTLP; `RIOT2_TRACING=true` adds traces. Unset, nothing is exported.

## [1.4.0] - 2026-11-01

Consistent logging ([I20](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-2.md#i20-consistent-logging-s), design 7.4 phase 2), with RIoT2.Core 1.9.0.

- Changed: Elsa logs through `AddRIoT2Logging()` (RIoT2.Core.Hosting) like the other services:
  Serilog to the console and to `Logs/RIoT2.log` (`/app/Logs`; the image creates it), rolled
  daily and at 50 MB, 14 files kept, text or JSON (`RIOT2_LOG_FORMAT`), at `RIOT2_LOG_LEVEL`.
  Before, it logged to the console only. An invalid setting is now also logged as critical.
- Added: a gRPC trigger starts its workflow in a `MessageId` log scope.
- Removed: the `Logging` sections of `appsettings.json`.

## [1.3.0] - 2026-10-14

Deduplicated workflow triggers ([I11](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-0-1.md#i11-durable-workflow-delivery-m),
[design 7.1](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/design/reliable-delivery.md) phase 1).
Built on `RIoT2.Core` 1.5.0. No deployment change is needed; release it before RIoT2.Net.Orchestrator
1.3.0, which redelivers triggers.

- Added `message_id` (field 3) to the gRPC `TriggerRequest`. A trigger whose id was seen in the
  last ten minutes is answered with success and not run again. A duplicate that arrives while the
  first run is in progress waits for it, and a failed run is forgotten so its redelivery runs.
  Requests without an id (older orchestrators, `POST /riot/trigger/{id}`) always run.
- Changed: a gRPC trigger whose deadline has already passed when it arrives is rejected with
  `DeadlineExceeded` and not run. The orchestrator sets the deadline to the trigger's expiry.
- Removed the unused `SetRIoTAppLifetime` extension, which blocked on the MQTT stop with `.Wait()`
  ([I09](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-0-1.md#i09-async-cleanup-part-1-s)). The hosted `MqttBackgroundService` already stops MQTT in `StopAsync`. No behaviour
  change.

## [1.2.0] - 2026-10-13

MQTT client robustness ([I08](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-0-1.md#i08-mqtt-client-robustness-m)). Built on `RIoT2.Core` 1.3.0. No deployment change is needed.

- Changed: the workflow engine publishes and subscribes at QoS 1, keeps at most 10,000 outgoing messages
  while the broker is unreachable (the oldest are dropped and logged), and logs a failing MQTT
  handler instead of losing it.
- Added `RIOT2_MQTT_PORT` (default 1883) for a broker on another port.
- Changed: MQTT messages are handled in arrival order; they used to be handled in parallel
  background tasks.

## [1.1.0] - 2026-10-13

Typed configuration ([I07](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-0-1.md#i07-typed-configuration-s)). Built on `RIoT2.Core` 1.2.0. No deployment change: the variable names
are the same.

- Changed: `WorkflowOptions` reads and validates every setting at startup, including
  `RIOT2_WORKFLOW_GRPC_PORT` and `ELSA_IDENTITY_SIGNING_KEY`. A start with missing or invalid
  settings fails with one message that lists them all, for example `Invalid workflow configuration:
  RIOT2_WORKFLOW_ID is required; ELSA_IDENTITY_SIGNING_KEY is required outside Development.`
  `RIoTConfigurationService` receives `IOptions<WorkflowOptions>`.
- Changed: with `RIOT2_MQTT_USERNAME` unset, Elsa now connects without a user name, like the
  orchestrator and the node; it used to send an empty one. Brokers that allow anonymous clients
  accept both.
- Added `GoldenMessageTests` ([I05](https://github.com/Revolutionized-IoT2/.github/blob/main/docs/increments/phase-0-1.md#i05-golden-files-and-route-contract-m)): Elsa reads the golden report, command and variable
  responses, and posts commands in the golden format. CI clones RIoT2.Core for the files.

## [1.0.2] - 2026-10-12

No deployment change.

- Changed the Dockerfile: the GitHub Packages token is the BuildKit secret `nuget_token` and is no
  longer stored in an image layer. The `NUGET_AUTH_TOKEN` build argument is gone.
- CI: every push runs the tests, the image build and a secret scan; a tag validates before it
  pushes the image. `.gitignore` no longer hides `.github/workflows`.

## [1.0.1] - 2026-10-12

Built on `RIoT2.Core` 1.0.1 and .NET 10. Tag `1.0.0` failed the Docker build and was never
published.

- Changed package management to central `Directory.Packages.props`, with `RIoT2.Core` 1.0.1,
  `Grpc.AspNetCore` 2.84.0 and ASP.NET Core / Entity Framework package versions at 10.0.12.
- Changed `RIoT2.Elsa.Tests` to `MSTest.Sdk` 4.4.1.
- Updated the Dockerfile restore layer to copy `Directory.Build.props` and
  `Directory.Packages.props`.
- Fixed the Docker build: the build stage uses the Debian SDK image, because the glibc-linked
  `protoc` from `Grpc.Tools` cannot run on Alpine. The runtime image is still Alpine. Added a
  `.dockerignore`, so local `bin`/`obj` and SQLite files are not copied into the image.
- Documentation: `AGENTS.md` is the AI instruction file, `CLAUDE.md` imports it, and README
  upgrade notes moved into this file.

## Earlier versions

Tags `0.1.1`-`0.1.3`. See `git log` and the tags; there are no release notes for them.
