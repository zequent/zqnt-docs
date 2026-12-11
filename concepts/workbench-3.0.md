# The Workbench (3.0 preview)

The **Workbench** is where an organization's people work with Zequent day to day: their sites and
assets at a glance, the alarms to react to, the work that is running, and the workflows that start
it. The **Console** stays the place where an installation is set up and run: organizations, assets,
Applications and Skills, adapters, configuration.

This page describes a preview; details can change until 3.0 is released.

## Who lands where

After signing in, a person lands where their role works:

| Role | Lands in |
| --- | --- |
| System administrator (Zequent staff, or whoever runs the installation) | the Console |
| Organization administrator, operator, approver, viewer, and anyone with only custom roles | the Workbench |

A system administrator opens the Workbench from the Console's **Workbench** link. What a person may
do follows their roles, not the place they work in.

## Workbenches and who sees them

An organization can have several workbenches, for example one per site or one per team. Each has:

- a **name** and a **home**: the start page made for the work, such as security (alarms first),
  operations or machine monitoring;
- the **sites** it covers (none named: every site of the organization) and any **extra assets**
  outside them; a site includes its sub-sites;
- the **people** assigned to it;
- a **language** (German, English or Turkish); without one, each person's own.

A person sees **only the workbenches assigned to them**, and opens the one they used last. Within a
workbench the home, the alarms, the running work and the asset lists are limited to its sites and
assets. A workbench limits what is shown, not what a person may do: their rights come from their
roles and the sites those roles apply to, see [Roles and site rights](../admin/roles-and-rights-3.0.md).

Workbenches are set up in the Console under **Manage → Fleet Setup → Workbenches**: home, sites,
extra assets, language and people. This needs `workbenches:edit`, which system and organization
administrators hold.

## The home

The home shows, live and for the workbench's sites and assets:

- the **sites** with their state, and the **assets** online and offline;
- the **open alarms**, most urgent first, with the approvals and decisions waiting for a person;
- the **running work**: the runs in progress and what each is doing now.

It updates as events and telemetry arrive; nothing needs reloading.

## Workflows, agents and catalog

- **Workflows** start work without anyone pressing a button: an **event** (an alarm, a detection, a
  value over a limit, an asset's status, a call from another system) or a **schedule** starts an
  Application from the catalog, with fixed inputs or values taken from the event. Every input the
  Application needs is checked before a workflow is saved; a workflow whose Application or input is
  gone is switched off and says why it needs attention. People create, change, switch and delete
  workflows for the sites their rights cover. Workflows are the Console's
  [event triggers and schedules](applications-and-skills.md#event-triggers).
- **Agents** and the **Catalog** show the Applications and Skills built for the organization, and
  what each is made of. They are read-only in the Workbench; they are built in the Console.
