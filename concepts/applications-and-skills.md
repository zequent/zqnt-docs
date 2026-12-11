# Applications & Skills

Applications and Skills are how you build multi-step, autonomous behavior on Zequent without writing a state machine by hand for every workflow. If direct commands (takeoff, go-to, open cover) are the platform's verbs, Skills are how you compose them into sentences — and Applications are how you package, version, and deploy those sentences. This model replaces the 1.3.x Mission/Task model for defining automated behavior. Scheduler CRUD itself (`createScheduler`/`getScheduler`/etc.) keeps the same method shapes, but confirmed directly against the protocol and both SDKs, what a schedule *points at* changes: `SchedulerDTO`'s `missionId`/`taskId` fields are retired (`reserved` in the 2.0.x proto, not just deprecated) and replaced with a direct capability-execution target — an asset plus either a single command or an Application+Skill pair, along with execution parameters and an auto-start flag. A schedule now fires a Skill execution directly instead of triggering a Mission/Task. The Java and Python client SDKs disagree on field names for this: Java's `SchedulerDTO` uses `assetSn`/`commandId`/`capabilityPackageId`/`capabilityId`/`executionParametersJson` (a JSON string) while Python's uses `asset_sn`/`command_id`/`application_id`/`skill_id`/`execution_parameters` (a dict) — same concept, different names, not yet reconciled between the two SDKs.

## Concepts

| Term | What it is |
| --- | --- |
| **Skill** | A graph of steps describing one automated behavior — e.g. "patrol perimeter and report," "inspect roof and land." Authored visually as a node graph in the Admin Console. |
| **Application** | A versioned, named bundle of one or more Skills. Applications are what you deploy and promote across environments (development → staging → production). |
| **Skill Execution** | One run of a Skill, usually against a specific asset (or one the platform chooses; see [Which asset an execution runs on](#which-asset-an-execution-runs-on)). Created, started, tracked, and controlled through the Client SDK or the Admin Console. |
| **Skill Contract** | The set of commands (and their schemas) that a given asset/adapter actually supports, self-reported by each edge adapter and used to validate Skills at authoring time. |

## Building a Skill

Skills are authored in the Admin Console's graph editor. A Skill graph is built from nodes:

| Node type | Purpose |
| --- | --- |
| **Command** | Executes a single device command (e.g. `flight.takeoff`, `navigation.go_to`, `dock.open_cover`) against the target asset. |
| **Skill** | Calls another Skill as a sub-step, so common sequences can be reused across Applications. |
| **Condition** | Branches the graph based on a boolean expression (e.g. battery level, telemetry value). |
| **Parallel Gateway / Join Gateway** | Fans work out into concurrent branches and joins them back together. |
| **Wait** | Pauses for a fixed duration before continuing. |
| **Event Wait** | Pauses until an external event (e.g. an asset state change, a detection) signals it forward. |
| **Human Approval** | Pauses until a human operator approves continuation from the Admin Console. |
| **End** | Terminates the graph. |

The graph starts at the first node with no incoming edge unless you choose a different **start node** in the editor. A node that no path reaches is never scheduled: it is marked skipped, and the execution can still succeed without it. A parameter value that arrives as text (from an Integration Hub bridge, an MQTT payload, a CSV column) is converted to the type the command expects, for example `"41.01"` to a number, instead of being refused. For a published Application, the editor marks nodes that have gone stale: a command that was retired, a provider that stopped publishing, a contract that drifted incompatibly, or a node reading an output field its upstream command no longer produces.

Each node can also set a **failure strategy** (`STOP`, `RETRY`, `CONTINUE` or `COMPENSATE`) and a **timeout** in seconds, from the node's settings in the editor.

You don't need to write any of this by hand — the graph editor validates each Command node's parameters against the target asset's live Skill Contract, so you find out about an unsupported command while authoring, not at execution time.

## Which asset an execution runs on

A run whose steps need no asset has none. That is a run of nothing but [Integration Hub](../integrations/integration-hub.md#applications-of-nothing-but-bridges-run-without-an-asset) bridges and platform-run steps such as `route.plan_path`, approvals, waits and conditions. No asset is selected or held for it, it is never refused because an asset is busy, and an asset named on the request is ignored. Its idempotency key is unique within its organization. Its safety checks that are about an asset (telemetry, capabilities, launch limits) do not apply; the organization's risk and schema-drift rules do.

For every other run, an explicit asset serial number on the request always wins. When the request names none, the platform resolves one from the Application, most specific first, and each step runs only if the one before it found nothing:

1. **Asset scope** — an `ASSET` scope entry pins the Application to one known asset.
2. **Theatre scope** — a `THEATRE` scope entry picks among that theatre's assigned assets (online, highest battery).
3. **Policy** — with nothing pinned, the platform selects from every registered asset using your policies, in priority order. The Skill's required asset capabilities filter the candidates, and a location in the execution parameters lets a `NEAREST` strategy rank them. If a policy cannot choose (for example `NEAREST` with no location), the next policy is tried.

Only an asset that publishes every command the run sends it is offered. An asset served by an Edge Node that is reachable only over a tiny link (LoRa, ELRS, satellite) is offered only when each of those commands has a tiny encoding (`tiny_schema_id` on its published capability); otherwise it is left out as *not deliverable*, with the commands its link cannot carry. Assets that connect through an adapter directly are not affected, and when Edge Link is not running the check does not apply.

Every execution has a priority: a manual run from the Admin Console or the SDK is 0, a scheduled run is 50, and an event trigger is 75 unless it sets its own. Selection prefers a free asset. A busy asset is only offered to a run that is more important than the work it is doing, and then the one doing the least important work. When every available asset is busy with work at least as important, the run is refused as busy. A more important run only takes an asset from a run that can let go of it:

- A run that only waits at a human approval or decision (nothing else running, nothing about to start) gives the asset up and keeps waiting; its approval stays open. The run shows "Asset X reassigned to" the run that took it. Once the approval is approved or the decision taken, the run ends and is resumed: the resumption keeps the answer, waits for an asset (another one, or the same one once the other run is done), and flies again from its first command. It never commands the taken asset again. A rejected approval, or one nobody answered in time, ends the run without a resumption.
- A run that has not started yet is cancelled and resumed later.
- A run with a command in flight, flying a route or waiting on a timer or event is flying. Routine work never interrupts it; the more important run takes another asset or waits for this one. An alarm or incident reaction (priority 75 or more) does: the flying run is cancelled, its asset is sent home or re-tasked, and the run is resumed later and flies again from its first command. The threshold is `ZQNT_EXECUTION_PREEMPTION_IN_FLIGHT_MIN_PRIORITY` (default 75; above 100 nothing takes a flying run). `ZQNT_EXECUTION_PREEMPTION_IN_FLIGHT=true` lets any more important run take it.

A run of several assets (asset roles) only counts as waiting when all its members wait. Only the members the more important run needs are taken; once answered, the whole run is resumed with a newly chosen crew. A flying crew taken by an alarm reaction is taken as a whole: a crew in the air cannot go on without one of its members, so the run is cancelled, every member is sent home, and it is resumed with a newly chosen crew. A low-battery return home takes its asset from any run and is never taken itself. When no asset can be taken, the run and the console list every asset with the reason: offline, battery too low, busy, reserved by run X waiting since a given time, or flying for run X (with whether an alarm reaction may take it). Two executions that only wait on events from the same asset never conflict.

An Application that pins no asset, declares no theatre and gets no asset from any policy fails with an error that names each asset and why it was not used (for example "busy with priority-75 work (this run: 50)", "offline (no telemetry in the last minute)", "Battery 15% below minimum 20%" or "reachable only over a tiny link (LoRa, ELRS, satellite), which cannot carry camera.take_photo"). When no policy matches at all, the error says how many policies are active and what kept them out. The platform seeds an **Any Available Asset Fallback** policy (global, most battery, available and at least 20% battery, priority 10) so a run is not left without a policy. A Skill that needs a specific drone can still declare its scope in the editor.

## Several assets in one run (asset roles)

An Application can command a group of assets in one run, for example three drones that take off, turn and come back together. Declare an **asset role** on the Application and bind nodes to it:

- **Asset role**: an id (`drones`), a name, how many assets it wants (`count`) and optionally a minimum (`minCount`) the run still starts with when not all are free. Optional required capabilities limit which assets qualify; by default an asset must offer every command the role's nodes send.
- **Node binding**: a node bound to a role runs once per asset of the role, each on its own asset. A bound Skill node runs the whole composed Skill once per asset. A node of no role runs once, on the run's own asset (the first asset of the first role).

When the run starts, the platform selects and reserves every asset of every role up front, with the usual selection (scope, site, policies, priority). If a role cannot get its minimum, the run is refused before anything moves, with the role, how many were needed and why the other assets were left out. A run with asset roles does not wait in the queue for assets. All reserved assets count as busy until the run ends.

**Joined steps.** Edges between nodes of one role are followed per asset, so each drone flies its own chain. To make all drones reach a step before the next one starts, lead the role's nodes into a **Join Gateway** in `ALL` mode: it releases the next step only when every asset is there. A step of no role that follows role nodes must be reached through a Join Gateway, and two different roles meet at a Join Gateway before one waits for the other; saving an Application with other edges is refused.

**When one asset fails.** A failure that a node's own FAILURE or TIMEOUT edge handles stays with that asset. Otherwise the Application's member failure policy decides:

- **Others return home** (default, `MEMBER_FAILURE_RETURN_ALL`): the run fails with the failed asset's reason and every asset of the run is sent home, around the no-fly zones.
- **Others go on** (`MEMBER_FAILURE_CONTINUE`): the failed asset is sent home and skips its remaining steps; the Join Gateways wait only for the assets still flying. The run fails once every asset of a role has failed.

**Mappings.** Inside an asset's chain, `$.nodes.<id>.output.<field>` of a node of the same role is that asset's own output. From anywhere, `$.nodes.<id>#<n>.output.<field>` reads the output of asset `n` of the role (1-based), and `$.execution.assetSn` is the asset the step runs on.

**Watching and stopping.** The run shows one row per asset with its state, progress and current step. **Abort all** (the run's return home) ends the run and sends every asset home. One schedule or event trigger starts the whole group; no trigger per drone is needed.

Example: a red-team swarm attack with three drones.

```json
{
  "id": "red-team-swarm-east",
  "name": "Red team swarm east",
  "assetRoles": [{ "id": "drones", "name": "Drones", "count": 3, "minCount": 2 }],
  "memberFailure": "MEMBER_FAILURE_RETURN_ALL",
  "skills": [{
    "id": "attack",
    "graph": {
      "startNodeId": "takeoff",
      "nodes": [
        { "id": "takeoff", "type": "EXECUTION_NODE_TYPE_COMMAND", "assetRole": "drones",
          "command": { "commandId": "flight.takeoff" } },
        { "id": "all-up", "type": "EXECUTION_NODE_TYPE_JOIN_GATEWAY",
          "gateway": { "joinMode": "EXECUTION_JOIN_MODE_ALL" } },
        { "id": "approach", "type": "EXECUTION_NODE_TYPE_COMMAND", "assetRole": "drones",
          "command": { "commandId": "navigation.go_to",
                       "parameterMapping": { "latitude": "$.input.latitude", "longitude": "$.input.longitude" } } },
        { "id": "all-there", "type": "EXECUTION_NODE_TYPE_JOIN_GATEWAY",
          "gateway": { "joinMode": "EXECUTION_JOIN_MODE_ALL" } },
        { "id": "turn-back", "type": "EXECUTION_NODE_TYPE_COMMAND", "assetRole": "drones",
          "command": { "commandId": "flight.return_to_home" } },
        { "id": "all-home", "type": "EXECUTION_NODE_TYPE_JOIN_GATEWAY",
          "gateway": { "joinMode": "EXECUTION_JOIN_MODE_ALL" } }
      ],
      "edges": [
        { "id": "e1", "sourceNodeId": "takeoff", "targetNodeId": "all-up", "type": "EXECUTION_EDGE_TYPE_SUCCESS" },
        { "id": "e2", "sourceNodeId": "all-up", "targetNodeId": "approach" },
        { "id": "e3", "sourceNodeId": "approach", "targetNodeId": "all-there", "type": "EXECUTION_EDGE_TYPE_SUCCESS" },
        { "id": "e4", "sourceNodeId": "all-there", "targetNodeId": "turn-back" },
        { "id": "e5", "sourceNodeId": "turn-back", "targetNodeId": "all-home", "type": "EXECUTION_EDGE_TYPE_SUCCESS" }
      ]
    }
  }]
}
```

The three drones take off, wait until all are up, fly to the target together and turn back once all have arrived. One schedule for `attack` runs the whole swarm. In the run, the steps appear per drone as `takeoff#1` to `takeoff#3`.

## Scheduled triggers

A **scheduled trigger** starts an Application's Skill at set times. Schedules are managed in the Admin Console (the Triggers tab of the Application or Skill editor, and the Operate → Scheduler calendar).

- **One-time or recurring.** A one-time trigger fires once at a date and time. A recurring trigger fires hourly, daily, on chosen weekdays, or on a day of the month, between a start and an end date, both inclusive. Times are in the trigger's own time zone. Trigger names are unique per Application.
- **Asset.** Pick an asset, or leave it to the platform: the run then follows [Which asset an execution runs on](#which-asset-an-execution-runs-on) at firing time. For an Application with [asset roles](#several-assets-in-one-run-asset-roles) one trigger starts the whole group; a picked asset becomes the first asset of the first role. A single raw command still needs an asset.
- **Organization.** A trigger belongs to an organization and only that organization sees it. An organization admin's trigger is always their own organization's; a system admin may choose one.
- **Inputs.** A trigger must supply every input its Skill needs. Saving one that does not is refused, naming the missing inputs.
- **Every firing is recorded** on the trigger: `STARTED` with the execution it created, `SKIPPED` (no asset could take the run, or the Application is paused) or `FAILED`, each with the reason. A firing missed while the platform was not running is recorded as skipped, and it is never run late.

## Event triggers

An **Event Trigger** starts an Application's Skill when something happens, without your own code calling the SDK. Triggers are managed in the Admin Console (the Triggers tab of the Application or Skill editor) and under `/api/admin-console/event-triggers`. Each trigger carries a target Application and Skill, optional execution parameters, an auto-start flag, and a cooldown in seconds between firings.

| Event type | Fires when |
| --- | --- |
| `DETECTION` | An asset reports a detection, optionally filtered by object type and minimum confidence. |
| `TELEMETRY_THRESHOLD` | A telemetry field (for example `batteryPercentage`) meets a comparison (`LESS_THAN`, `GREATER_THAN`, `EQUALS`, `NOT_EQUALS`). |
| `ASSET_STATUS` | A status field (for example `isOnline`, `operationalMode`) meets a comparison. |
| `WEBHOOK` | An external system POSTs to the trigger's webhook URL, `POST /api/admin-console/event-triggers/webhook/{token}`. The token is generated by the platform and is the only authentication. A JSON object body becomes the execution's parameters, layered over the trigger's own. |
| `INTEGRATION` | A message arrives on an [Integration Hub](../integrations/integration-hub.md#the-reverse-direction-a-source-triggering-a-skill) bridge (`bridgeId`), and the comparison holds over the bridge's mapped payload. |

Leave the asset blank on a trigger to watch any registered asset. A trigger does not need an asset to fire: with none, the execution follows [Which asset an execution runs on](#which-asset-an-execution-runs-on), so an alarm can start a Skill without naming a drone in advance.

**What a webhook answers (3.0).** The caller can tell from the status whether its alarm started something:

| Status | Meaning | Retry? |
| --- | --- | --- |
| `204` | A run was started, or nothing was started on purpose: the event is older than the trigger's maximum event age, or its position lies outside the trigger's site. | No |
| `400` | The body is not a JSON object. | After fixing the call |
| `404` | No switched-on trigger has this token. | No |
| `429` | The trigger is cooling down after its last firing (its cooldown, 300 s by default). | Later, if the event still matters |
| `422` | The trigger fired, but its Application could not be started: the platform refused the run (not permitted, the Application is missing, or its inputs are invalid). The answer does not say why; the alarm does. | Not until the cause is fixed |
| `503` | The trigger fired, but the platform could not be asked to start the run right now. | Yes, with a delay |

On `422` and `503` the organization also gets a **"no run started"** [alarm](alarms-3.0.md) naming the trigger and the reason, so an alarm that started nothing does not go unnoticed. Examples for each answer, in curl, Java, Python and Go, are in the [API reference](https://docs.zequent.com/reference/event-triggers).

**Who may change triggers (3.0).** Triggers and schedules are limited to the sites a person's rights cover: `triggers:read`, `triggers:edit` and `triggers:enable` held for a site cover the triggers of that site and of its assets; a trigger for every site, or a webhook without a site, needs the right organization-wide. Switching a trigger or schedule on or off needs only `triggers:enable`. See [Roles and site rights](../admin/roles-and-rights-3.0.md).

**Late alarms.** A trigger can have a **maximum event age** (in the console: "Ignore events older than"). An event that happened longer ago than that starts nothing, for example an alarm that was held back while a connection was down and arrives all at once afterwards. The platform notes the skip with its reason. The age is measured from when the event happened: for a detection or a telemetry reading the time the asset reported, for a webhook call or a bridge message an `occurredAt` field in ISO 8601 (for example `"occurredAt": "2026-11-01T14:05:00Z"`). A call or message without `occurredAt` counts as happening when it arrives. Without a maximum event age, every event starts a run as before.

## Running a Skill from your application

Once an Application is deployed, trigger one of its Skills against an asset from your own code using the Client SDK's Mission Autonomy client (Java, Python or Go). The 1.3 Mission/Task methods are gone: in Java they remain only as `@Deprecated` stubs that fail immediately (`createMission`, `createTask`, `startTask`, ...), Python raises `LegacyOperationRemovedError` for them, and the Go SDK no longer has them.

### Java

```java
import com.zqnt.sdk.client.missionautonomy.capabilities.SkillExecutionCommand;

// Run a single ad-hoc command through the execution engine (adds tracking/lifecycle
// on top of a plain RemoteControl call):
var adHoc = SkillExecutionCommand.simple(
        "YOUR_DEVICE_SN",
        "flight.takeoff",
        target,          // CapabilityTarget — which asset/sub-asset/payload this targets
        parameters,       // google.protobuf.Struct — command parameters
        null);            // idempotency key — auto-generated if null

// Run a named Skill from a deployed Application:
var skillRun = SkillExecutionCommand.packaged(
        "YOUR_DEVICE_SN",
        "perimeter-patrol-app",  // applicationId
        "patrol-and-report",     // skillId
        null,                    // applicationVersion — null runs the version promoted to Production (the newest if none is)
        parameters,
        null);

client.missionAutonomy().executeSkill(skillRun)
    .thenAccept(execution -> System.out.println("Execution: " + execution.getId()));
```

### Python

```python
# Run a named Skill from a deployed Application:
execution = await client.mission_autonomy.execute_application(
    asset_sn="YOUR_DEVICE_SN",
    application_id="perimeter-patrol-app",
    skill_id="patrol-and-report",
    parameters={"altitude": 60},
)

# Run a single ad-hoc command through the execution engine:
execution = await client.mission_autonomy.execute_simple(
    asset_sn="YOUR_DEVICE_SN",
    command_id="flight.takeoff",
    parameters={"altitude": 60},
)
```

### Go

```go
import (
    "github.com/Zequent/zqnt-client-sdk-go/v2/missionautonomy"
    "google.golang.org/protobuf/types/known/structpb"
)

ma := missionautonomy.New(conn)
params, _ := structpb.NewStruct(map[string]any{"altitude": 60})

// Run a named Skill from a deployed Application ("" as the version runs the version promoted to
// Production, or the newest if none is; "" as the idempotency key sends none):
execution, err := ma.ExecuteApplication(ctx, "YOUR_DEVICE_SN", "perimeter-patrol-app", "patrol-and-report", "", params, "")

// Run a single ad-hoc command through the execution engine:
execution, err = ma.ExecuteSimple(ctx, "YOUR_DEVICE_SN", "flight.takeoff", params, "")
```

All three SDKs can also create an execution without starting it. Only the Python SDK can read an
Application's environments and promote a version from code (`get_application_environments`,
`promote_application_version`); with Java and Go, promote in the Admin Console.

## Tracking and controlling an execution

Every execution has a lifecycle: created → running → (paused) → completed / failed / cancelled.

| Operation | Java | Python | Go |
| --- | --- | --- | --- |
| Get current status | `client.missionAutonomy().getSkillExecution(id)` | `client.mission_autonomy.get_skill_execution(id)` | `ma.GetSkillExecution(ctx, id)` |
| List executions | `client.missionAutonomy().listSkillExecutions(query)` | `client.mission_autonomy.list_skill_executions(...)` | `ma.ListSkillExecutions(ctx, query)` |
| Pause | `client.missionAutonomy().pauseSkillExecution(...)` | `client.mission_autonomy.pause_skill_execution(id)` | `ma.PauseSkillExecution(ctx, id)` |
| Resume | `client.missionAutonomy().resumeSkillExecution(...)` | `client.mission_autonomy.resume_skill_execution(id)` | `ma.ResumeSkillExecution(ctx, id)` |
| Cancel | `client.missionAutonomy().cancelSkillExecution(...)` | `client.mission_autonomy.cancel_skill_execution(id)` | `ma.CancelSkillExecution(ctx, id)` |
| Signal (advance an Event Wait / Human Approval node) | `client.missionAutonomy().signalSkillExecution(...)` | `client.mission_autonomy.signal_skill_execution(...)` | `ma.SignalSkillExecution(ctx, id, nodeID, eventType, data, approved)` |

Progress updates (node started/completed/failed, pause/resume, completion) are also streamed through the Live Data service, so a long-running Skill's progress can be shown live in your own UI the same way telemetry is.

### Watching executions in the Admin Console

The Admin Console receives every execution event as it happens over a WebSocket (`/ws/admin-console/executions`) instead of polling a list. Executions started by a schedule or an event trigger produce the same events as ones started by hand.

| Event | Notification |
| --- | --- |
| Execution failed, step failed, approval needed | Bell entry and a toast |
| Execution started, completed, cancelled | Bell entry |

Starting an execution from the console no longer navigates anywhere: a toast says it started and opens the execution in a new tab when clicked. Under **Alerting & Rules** you can switch toasts on or off separately from the bell, switch each event type, enable an alert sound (off by default), and mute an asset or an application.

On an execution's page, **Live View** shows the asset on a map and marks the steps as they start: takeoff and home, go-to, look-at, and the numbered points of a waypoint mission joined by a line. Finished steps stay, dimmed; a failed step is red. Takeoff and home are placed where the aircraft was when the takeoff was first seen, so they are missing if the page is opened long after takeoff.

### Approvals

A Human Approval node parks the execution. The status stays `RUNNING`, and the platform publishes a `BLOCKED` event.

**On 3.0** approvals are decided by a signed-in person only; a client credential, an automation account or the AI assistant on its own is refused. An approval that names **roles** (set in the [approval rules](approval-rules-3.0.md)) or an approval group is decided by holders of one of them, organization-wide or for the run's site; any other approval by a holder of `executions:approve` there or of a built-in role. A **decision** in an incident, an approval that offers choices, needs `executions:approve` or `alarms:handle` at the run's site. Where the requester may not approve, the person who started the run can only reject. See [Roles and site rights](../admin/roles-and-rights-3.0.md).

**On 2.0** who may decide depends on the node's **approval group**. Without a group, any signed-in user can approve or reject. With a group, only users who hold a role of that exact name, or a system admin, can decide; the platform refuses anyone else, and the console shows them **Waiting for approval by `<group>`** instead of the buttons. The group is matched against the platform roles (`org-admin`, `operator`, `approver`, `viewer`), exactly and without the usual role ladder: a group of `approver` lets approvers decide, not org-admins. Any other name means only a system admin can decide. Decide from the toast (it stays until someone decides), the header's "Approval needed" indicator, or the execution page; the toast closes everywhere once one person has decided. If the node has a timeout and nobody answers, it follows its `TIMEOUT` edges, or its failure edges when it has none. A failed node whose failure branch ran to completion no longer marks the whole execution failed.

## Simulating an Application (3.0 preview)

> **Preview.** Simulations are part of Zequent **3.0**, which is not released yet; they need a
> platform that runs 3.0.

A simulation runs an Application before it flies, with mock data instead of devices. It is not the
fleet simulator: no simulated device is started, and no adapter is involved.

- **Same engine.** The run goes through the platform's own execution engine: graph, mappings,
  branches, joins, approvals, FAILURE and TIMEOUT edges, asset selection, policies, sites and safety
  rules all behave as in a real run. Only the last step of dispatch differs: no command leaves the
  platform. Each command is answered from its published contract — an output generated from its
  output schema, completing on the reply or later, as the contract says — or from your scenario.
- **Nothing reaches a device.** A simulated run never holds, commands or changes a real asset, and
  never takes an asset over from another run.
- **Scenarios per node.** By default every command succeeds after 10 seconds of simulated time,
  and every approval is approved. For a node, or for every node sending one command, you can set
  instead: success, failure with an error code (for example `flight.not_airborne`, which takes the node's
  FAILURE edges), timeout (the command never answers, so the node takes its TIMEOUT edges), a delay,
  fixed output values that drive a branch (for example a battery of 18 %), and for a Human Approval
  approve, reject (a FAILURE) or no answer (a TIMEOUT). An Event Wait's scenario says when its event
  arrives and with which payload; an AI node answers from its scenario or from its output schema, and
  the AI assistant is never asked.
- **A virtual fleet.** The platform chooses the run's asset from the simulation's own fleet: assets
  you make up (type, published commands, position, battery, site, online), or copies of your
  organization's real assets as the platform last heard of them — nothing is sent to the original.
  Without a fleet, the simulation uses a copy of every aircraft and dock of the organization. Each
  virtual asset runs under a serial number of its own, `VIRTUAL-<run>-<sn>`. An Application pinned to
  a real asset runs on that asset's copy.
- **Fast-forward or real time.** By default waits, timeouts and command durations are skipped: a
  30-minute flight is simulated in moments, and the trace still shows the flight's own timings. A
  simulation can run in real time instead, and can be cancelled while it runs.
- **Marked as a simulation.** A simulated run is kept with the real ones and marked as a simulation
  in the history and the audit log (mode `SIMULATION`). It is left out of execution statistics and
  does not count against license limits. In the Admin Console API, the executions list filters by
  mode: `GET /api/admin-console/applications/executions?mode=SIMULATION` (or `LIVE`; without `mode`
  both).

**Permissions.** Starting and cancelling a simulation need `executions:simulate`, reading its trace
`executions:read`. A person needs them organization-wide or for the site of the run: the operator
and organization admin roles have both, viewers and approvers can read traces. A client credential
has both for its own organization. Every call acts only on your organization's Applications and
runs; another organization's Application or run is not found.

**Starting one.** From your own code through the Client SDK — see
[Simulating an Application](../client-sdk/SIMULATION-3.0.md) for Java, Python and Go. The Admin
Console API offers the same as `POST /api/admin-console/applications/executions/simulations`
(permission `executions:simulate`; a request without simulation settings uses the defaults above).

### Reading the trace

The trace is the path the run took through its graph, in the order its nodes started. Read it while
the run is going or once it has ended; for a simulation every timing in it is simulated time. For
each node it shows:

- its status and attempt, and the asset that performed it — or the asset it was dispatched to, and
  why;
- what went in (the command's parameters after mapping) and what came out, or the error;
- when it started, relative to the run's start, and how long it took;
- **why the run went on**: each edge taken, with its type (normal, success, failure, timeout,
  compensation) and a reason in words such as `condition true`, `failed: flight.not_airborne` or
  `timed out`;
- for a simulation, **what decided its outcome**: your scenario, or an output generated from the
  command's output schema.

Nodes that never ran — the branches not taken — are listed separately, and the trace also names the
asset the platform chose and the fleet under the serial numbers the run used. The Admin Console API
serves the trace of any run, live or simulated, as `GET
/api/admin-console/applications/executions/{id}/trace` (permission `executions:read`). The scenario,
clock and outcome details of a simulation are kept for seven days.

### Simulator first for the AI assistant

An organization can require that Application versions the AI assistant built prove themselves in a
simulation before they run on a real asset. An organization admin switches this on under **Manage →
AI Assistant → Simulator first** (permission `agent:configure`); it applies to the whole organization
and is off until someone switches it on. While it is on, a version the assistant saved or changed
runs on a real asset only after one run of that version succeeded as a simulation or on an asset of
the platform's fleet simulator. Until then:

- a start on a real asset is refused (`FAILED_PRECONDITION`) with a message naming the version and
  what to do;
- a schedule's firing is recorded as `SKIPPED` with that reason, and an event trigger does not start
  the run;
- simulations, and runs on the fleet simulator's assets, start as usual.

Versions people saved are not affected.

## Managing Applications

Applications themselves — creating, versioning, and promoting them between environments (`DEVELOPMENT` / `STAGING` / `PRODUCTION`) — are managed from the Admin Console, and are also available programmatically for CI/CD-style deployment pipelines:

```java
client.missionAutonomy().upsertApplication(applicationDefinition, expectedRevision);
client.missionAutonomy().listApplications(query);
client.missionAutonomy().getApplication(applicationId, version);
```

In the Admin Console, Applications and Skills can also be deleted, and the Executions list shows which Application each run belongs to and where it stopped. Selecting a node on an execution shows what it received and returned.

Deleting an Application without naming a version deletes its latest version.

Schedules and event triggers point at an Application, not at one version, so deleting some versions leaves them running on the newest remaining one. Deleting the **last** version switches them off. They are kept, not deleted: the console marks them **Application deleted** and offers **Delete**.

Most integrations only need the read/execute side (running Skills, checking their status) shown above — authoring and promoting Applications is normally a one-time or occasional workflow done visually in the Admin Console.

## See also

- [No-fly zones and safe returns](airspace-safety.md) — how every flight is checked against your
  no-fly zones, and the platform's low-battery return
- [Technical configuration and dispatch rules](configuration.md) — run settings per organization or
  site, and the rules that choose an asset for a run that names none
- [Java Client SDK Quickstart](../client-sdk/QUICKSTART.md)
- [Python Client SDK Quickstart](../client-sdk/QUICKSTART_PYTHON.md)
- [Go Client SDK Quickstart](../client-sdk/QUICKSTART_GO.md)
- [Client SDK — Mission Autonomy Reference (Java)](../api-reference/client-sdk-mission-autonomy.md)
- [Client SDK — Mission Autonomy Reference (Python)](../api-reference/client-sdk-mission-autonomy-python.md)
- [Simulating an Application](../client-sdk/SIMULATION-3.0.md) — simulations and traces from the
  Java, Python and Go Client SDKs (3.0 preview)
- [Edge SDK — Connector Reference (Java)](../api-reference/edge-sdk-connector-reference.md) — the
  Skill Registry self-reporting API (`observeSkillContract` and friends) an edge adapter uses to push its
  own command contracts, beyond what it already reports live via `getCapabilities`
- [Edge SDK — Connector Reference (Python)](../api-reference/edge-sdk-python-connector-reference.md)
