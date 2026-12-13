# AI assistant (3.0 preview)

How an organization admin sets up the AI assistant in 3.0: **files in the chat**, **assistant
profiles**, **one approval per drone move**, the **fleet recall**, the **rules** the assistant keeps,
and for operators the **limits on model calls**. This page describes a preview; details can change
until 3.0 is released.

## Files in the chat

People can attach files and photos to a conversation, for example a manual, a spreadsheet of
inspection points or a KML of a site, and ask the assistant about them. Every file is checked by
its content and scanned for viruses before anything reads it. The assistant reads files in an
isolated sandbox without network access.

### Switching it on

Files are off until an organization admin switches them on. In the console:

1. **Manage → AI Assistant → Models & budget → What the model may see:** switch on **Content of
   files people attach to a chat**. The text of a file goes to the model provider with the question,
   so without this switch nobody can attach a file.
2. **Files in chat** (same tab): switch on **People may attach files**, and choose:
   - the **file types**: PDF, Word, Excel, CSV, KML, GeoJSON, Text, PNG and JPEG (none ticked means
     all of them),
   - **Largest file** (MB), **Files per conversation** and **Storage for the organization** (MB).
     0 means the platform's limit; a higher value than the platform allows is capped to it.
3. **Roles** tab: switch on **May attach files to a chat** for the roles that may use it.

The platform's own limits are 25 MB per file, 20 files per conversation and 1 GB of storage per
organization, unless the operator set others.

### Good to know

- **Photos** (PNG, JPEG) are only offered while a model the person may use can see images. They are
  re-encoded before a model sees them, so their metadata, including GPS positions, never reaches a
  model.
- A file that the scan flags is refused and kept in quarantine; the assistant never reads it.
- Files are deleted with their conversation.

### For operators (Helm chart)

Uploads need the virus scanner. Without it, or while it is down, every upload is refused.

| Value | What to set |
| --- | --- |
| `fileScanner.enabled` | `true`. Runs ClamAV (about 1.5 GB of memory, 2 Gi of storage for its signatures). It downloads its signatures from `database.clamav.net` (port 443) and keeps them current; uploads are refused until the first download is done, which takes a few minutes |
| `objectStorage.filesBucket`, `objectStorage.quarantineBucket` | the buckets for clean and flagged files (default `zqnt-files` and `zqnt-quarantine`), created by the chart's storage job on install or upgrade |
| `agentService.resources.limits.memory` | `2Gi` or more: reading a large spreadsheet or PDF can take up to 1 GB, two at a time |

The console's ingress accepts uploads up to 30 MB. The Docker Compose setup has no virus scanner
yet, so files cannot be attached there.

## Assistant profiles

A profile tells the assistant how to work for your organization or a site: a role, house rules,
which Skills and tools it may use, which model it uses. Open **Manage → Agent Profiles** and create
one:

| Field | Meaning |
| --- | --- |
| **Enabled** | only enabled profiles are used |
| **Default for its scope** | a conversation that asks for no particular profile gets the default of its site, else the organization's default |
| **Applies to** | the organization, or one site |
| **Instructions** | role and instructions on top of the platform's own, up to 20,000 characters. Good for knowledge the assistant cannot look up: which drone answers which alarm, the names of your plant's signals, how your demo is set up |
| **Skills it may use**, **Assistant tools** | narrow what the assistant may do. Left empty means no restriction |
| **What it knows about** | sites or assets the profile is meant for; the assistant looks them up when a question is about them |
| **Model**, **Thinking** | optional; empty uses the organization's settings |

Instructions can narrow what the assistant does and add context. They never give it more rights
than the person it works for has, and they do not switch off approvals. Start a new conversation
after changing a profile to be sure the change applies.

## One approval per drone move

When the assistant moves a drone for a person (a fly-to, a follow, a patrol, a Skill or an
Application that moves something), it first shows an **approval card** and waits for that person.
The run it then starts may carry an approval of its own, put in front of it by the
[approval rules](../concepts/approval-rules-3.0.md). With
`ai.assistant.approval_answers_run_approval` on, approving the card also answers that approval, as
the person who approved the card: one decision instead of two.

| Key | Default | Scopes | Where |
| --- | --- | --- | --- |
| `ai.assistant.approval_answers_run_approval` | `true` | organization, site (the site's value wins) | **Manage → Follow & Relief Settings**, group *AI models*, "An approved assistant card starts the run" |

The card answers only an approval that one person settles and that waits before anything of the run
went out:

- one approver, no roles and no approval group named, and the requester may approve;
- the run's own launch approval or the one the approval rules put in front of the run;
- the person who approved the card must be allowed to approve that run at its site, exactly as if
  they had pressed **Approve** on the run's page. If they may not, the approval keeps waiting.

These always wait for their own answer:

- an approval in front of a **critical** command (a jammer, an effector, anything rated or re-rated
  `CRITICAL`, see [Risk levels](../concepts/approval-rules-3.0.md#risk-levels)) or in front of a
  composed Skill;
- an approval that needs a **second person**, names roles or an approval group;
- approvals **later in the run's graph**, after a first step has gone out.

The run's page and the audit log show the approval as given by that person, with the comment
"Approved by this person via the assistant (approval card …)" and the tool and arguments the card
showed. Switch the setting off for an organization or a site where every run must be approved on its
own page.

**Example.** An operator who holds `executions:approve` asks "fly drone Nord 1 to the gate". The card
names the drone and the target and adds "A drone that is on the ground takes off first." They approve
it; the run starts, its rule approval is answered with their approval, the drone takes off
from the dock and flies. An operator without `executions:approve` approves the card the same way, but
the run then waits on its page for someone who may approve it.

The take-off from the dock is not the assistant's: it applies to every run, see
[Take-off from the dock](../concepts/configuration.md#take-off-from-the-dock-30).

## Bringing all drones home

"Bring all drones home" (also "hol alle Drohnen zurück") brings every drone of a site, or of every
site, home in one step: runs that fly a drone are stopped, every drone still in the air is sent home.
When the organization has a Skill for this, the assistant uses that Skill; otherwise it uses its own
**fleet recall**.

- **Which sites.** The site the message names (a site includes the sites inside it), else every site
  the person may recall. Name one site per request; with two the assistant asks.
- **Rights.** The person needs `executions:cancel` and `assets:command` at each site. Naming a site
  where they lack either refuses the whole recall; without a site, only the sites where they hold both
  are recalled. The person's role also needs the tool category *Act on device*.
- **Approval.** The recall is an action on devices: an approval card that names the site and the
  drones comes first, and nothing is sent before the person approves it. This is never configurable.
- **The answer** lists every drone of those sites: returning home, run stopped (with the run),
  already on the ground, not reachable (offline or no report in the last 30 seconds), left as it is
  (already returning or landing, flown by hand, or without a return home), or failed with the reason.
- **Audit.** The reason the person gave and "recalled through the assistant for *person*" go into the
  audit log and the stopped runs' timelines.

## Rules the assistant keeps

What a person says must not happen ("don't fly Alpha today", "Patrouillen sind ausgesetzt") and the
rules in a file whose text reached the conversation ("UAV Alpha must not fly", "tracks only with
cameras") become the conversation's rules. The file counts when the assistant read it or when it was
attached to a message. The rules are found by their wording, in German or English, and kept with the
conversation, so they still hold after a long chat was summarised.

A rule only restricts; it never permits more than the person's role. Before the assistant proposes or
makes a call:

- a call that clearly breaks a rule is not made, and the answer names the rule and the file it came
  from;
- a call a rule may touch but that cannot be checked by its wording alone (a time, a condition, a
  place or asset the request does not name) is decided by the model, with the rules in front of it;
- status questions and calls no rule touches are not affected. Stopping something is never held up by
  a rule.

**Example.** A person attaches `site-orders.pdf`, which says "UAV Alpha must not fly". Later they
ask "send Alpha to the north gate". The assistant answers that this breaks the rule "UAV Alpha must
not fly" from `site-orders.pdf`, and nothing is sent.

## Attaching a track or an alarm to the chat

An alarm or a track can be attached to the open chat: **Attach to chat** on its card in the
assistant's workspace, on a track in the live picture, or through **Add context** under the chat's
input. The chat is then about it: what it is, where it was last seen, which site it belongs to.
Attaching gives the assistant no permission to act.

With a track or an alarm attached (or in the chat of an incident), a request that only points at it is
understood: "follow this", "verfolge das", "folge dem" starts a follow of that track, "keep the camera
on it" or "Kamera darauf halten" a camera follow. A negation, a question or a request of several
steps is not taken as such a start. A move still waits for its approval card.

## For operators: limits on model calls

Two settings of the agent service decide how it behaves when a model provider is slow, busy or
limits calls.

| Variable | Default | What it does |
| --- | --- | --- |
| `AGENT_MODEL_PARALLEL` | unset (no limit) | How many calls one agent service replica sends to a model at once, as JSON: catalog model id → number, `"*"` for every other model, e.g. `{"glm-5.3": 2, "*": 4}`. Further calls wait for a free slot instead of being refused by the provider. Set it to the provider's limit divided by the number of replicas |
| `AGENT_TURN_PATIENCE_SECONDS` | `30` | How long one answer waits, in all, on models that fail: retries, back-offs, a full queue, a model that has not started answering. Then the next allowed model answers (another provider first), or the person sees why there is no answer |

With the Helm chart, set `agentService.modelParallel` (a map, written as JSON into
`AGENT_MODEL_PARALLEL`):

```yaml
agentService:
  modelParallel:
    glm-5.3: 2
    "*": 4
```

`AGENT_TURN_PATIENCE_SECONDS` is an environment variable of the agent service; the chart has no value
for it yet.

What a person sees when the limits are reached:

| Message | Meaning |
| --- | --- |
| *The AI models are busy right now* | every model the person may use was rate-limited or at its `AGENT_MODEL_PARALLEL` limit; wait a minute |
| *The AI model did not answer in time* | no model started answering within `AGENT_TURN_PATIENCE_SECONDS`, or an answer broke off |
| *Answered by the fallback model …* | the model that was asked did not answer; another one did, and the notice says why |
