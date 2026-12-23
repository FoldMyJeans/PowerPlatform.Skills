---
name: powerapps-approvals-and-flows
description: >-
  Build the approval engine, the permission model, and the Power Automate flows behind a
  canvas app: approval rows and cycles and returns, assigning approvers, the two layer access
  model (SharePoint permissions as real security, app gates as UX), per record permissions,
  record locking, flow JSON anatomy, the four proven flow shapes (create folders, upload a
  file, notify people, scheduled sweep), and repairing SharePoint data over REST without
  re-running a flow. Use whenever the user adds or debugs an approval step, sets or audits
  permissions, locks records, writes or edits a cloud flow, wires a flow to the app, or fixes
  what a failed flow left behind. Trigger on "add an approval", "approvers", "return the
  record", "permissions", "is this list secured", "lock the record", "write the flow",
  "notification flow", "folder flow", "flow JSON", "Create file overwrites", "repair the
  folder". Assumes
  SharePoint backed canvas apps on standard Microsoft 365 licensing, no Dataverse.
---

# Approvals, permissions, and flows

This skill owns the governance machinery: row by row approvals with full cycle history, the
two layer access model, and the Power Automate flows.

## When to use

Use this for approval logic, access control, and flow definitions. For the approval gallery
UI use `powerapps-architecture-and-ui`. For the .Run call formulas use `powerapps-powerfx`.
For creating flow skeletons and importing solutions (human clicks) use
`powerapps-build-playbook`.

## Workflow

1. Approvals follow the engine in `references/approvals-and-permissions.md`: the data shape,
   assigning, deciding, the return loop and cycles, and notifying.
2. Permissions are two layers. Layer 1 is SharePoint permissions, the real security. Layer 2
   is app gates, UX only. Never present a hidden button as security.
3. New flows use the skeleton first method in `references/flows.md`: the human creates a
   skeleton in the maker portal, exports it, and the JSON is then authored in the repo. Start
   every flow from one of the four proven shapes, do not invent a fifth.
4. Changing a flow's inputs means every app using it must remove and re-add it in the Power
   Automate pane. Plan input changes, do not iterate them.
5. After every import of the flow solution, refresh each app-called flow in Studio's Power
   Automate pane and publish the app, or the calls fail for every non-owner with no run
   record. Owners keep working, so test as a normal user (`references/flows.md`).

## Hard rules

- One writer per column. Flow written columns are read by the app, never written by it.
  Before adding any Patch or flow action, check who owns the column.
- Cycle scoped queries always filter on the current cycle.
- Admin visibility is not admin authority. Admins see everything and may do only what their
  role allows.
- Notifications deduplicate and debounce. Follow the suppression contract shared between
  flow and app.

- When a flow makes two writes that belong together, it undoes the first if the second fails,
  and tells the person (`references/messages-and-recovery.md`).

## References in this skill

- `references/approvals-and-permissions.md`: the approval engine end to end, and the two
  layer access model including checking what is really secured, per record permissions,
  the drop box flow, locking, and debugging permissions.
- `references/messages-and-recovery.md`: what a notification says, where its link lands,
  optional approval in Teams, undoing a half finished action, and testing without mailing
  real people.
- `references/flows.md`: trigger and action anatomy, the four proven flow shapes, the
  skeleton first method, editing live flows, solution registration, repairing data over
  REST, app wiring, and the activation and runtime traps.
