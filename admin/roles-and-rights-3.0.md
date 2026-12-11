# Roles and site rights (3.0 preview)

What a person or an automation account may do on a 3.0 platform is a set of **permissions**, such
as `applications:run` or `triggers:enable`. A **role** bundles permissions, and a role is held
either **organization-wide** or **for one or more sites**. A right held for a site covers that site,
its sub-sites, and the assets, runs, alarms, triggers and schedules there.

This page describes a preview; details can change until 3.0 is released.

## Built-in roles

| Role | What it may do |
| --- | --- |
| `org-admin` | Everything within the organization, except loosening the [approval rules](../concepts/approval-rules-3.0.md) below the system default. |
| `operator` | Everything a viewer sees; commands and flies assets, watches live video, handles alarms, classifies detections, runs, pauses, resumes and cancels Applications, simulates them, uses the AI assistant. |
| `approver` | Everything a viewer sees; decides human approvals (`executions:approve`), uses the AI assistant. |
| `viewer` | Reads: assets, runs, alarms, Applications, triggers and schedules, sites, configuration, media. Not credentials, secrets or the audit log. |
| `automation` | For work no person started (schedules, event triggers): reads, runs Applications and commands. Never manual control, approvals or anything an administrator manages. |

A **system administrator** is outside the organizations and may do everything, in every one.

An organization administrator can also define **custom roles** from the same permissions (Console:
**Manage → Access & Integrations → Roles**) and assign any role organization-wide or per site.

## Triggers and schedules

Event triggers and schedules (in the Workbench: workflows) have three permissions of their own:

| Permission | Allows |
| --- | --- |
| `triggers:read` | Seeing triggers and schedules. |
| `triggers:edit` | Creating, changing and deleting them. Only this right shows a webhook trigger's token. |
| `triggers:enable` | Switching them on and off, and nothing else. |

Where a trigger "lies" decides which holders count:

1. A trigger limited to a **site** lies at that site.
2. Otherwise a trigger on an **asset** lies at the asset's site.
3. A trigger for every site of the organization, and every **webhook** trigger without a site, lies
   organization-wide: only organization-wide holders may see or change it.

A schedule lies at its asset's site, or organization-wide without an asset. Moving a trigger or a
schedule to another site needs `triggers:edit` at both the old and the new place. Switching one on
or off needs only `triggers:enable` there, so an operator on duty can pause a site's alarm workflow
without being able to change what it does.

## Runs and approvals

- **Starting** an Application needs `applications:run`, for the site when the run is limited to one.
  Pausing, resuming and cancelling a run needs the same at the run's site.
- **Deciding a human approval** is restricted to people: a client credential, an automation account
  or the AI assistant on its own can never decide one. An approval that names roles or an approval
  group is decided by their holders, organization-wide or for the run's site; any other approval by
  a holder of `executions:approve` there or of a built-in role. A **decision** in an incident (an approval that offers choices, such as
  what the drone does next) needs `executions:approve` or `alarms:handle` at the run's site. Where
  the rules say the requester may not approve, the person who started the run can only reject. Who
  must approve which commands is set in the [approval rules](../concepts/approval-rules-3.0.md).

## The automation account

When an organization is created from its licence it gets an **automation account** with the
`automation` role, so its schedules and event triggers can start Applications right away. Their runs
are started as this account, not as whoever set the workflow up.

## See also

- [The Workbench](../concepts/workbench-3.0.md): who lands where and what a workbench shows
- [Applications & Skills: event triggers](../concepts/applications-and-skills.md#event-triggers),
  including the answers of a webhook
- [Securing an installation](securing-an-installation.md): encrypting the traffic inside an
  installation
