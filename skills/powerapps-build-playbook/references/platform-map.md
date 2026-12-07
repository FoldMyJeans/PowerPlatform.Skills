# Platform map. What we build on and where the line between code and clicks sits

This doc is the orientation. Read it first. It explains the stack, why it looks the way it does, what kind of app it produces, and the single most important planning fact: which parts of a Power Platform app can be built as code and which parts are always manual clicks.

---

## The stack

Every app built with this playbook uses the same five pieces:

| Layer | Technology | Role |
|---|---|---|
| Front end | Power Apps canvas app | The entire UI. One screen, many containers. |
| Database | SharePoint Online lists | The system of record. One site per app. |
| File storage | SharePoint document library | One folder set per record, created by a flow. |
| Automation | Power Automate cloud flows | Folder creation, file uploads, email notifications. |
| Identity | Microsoft Entra ID | Who the user is. `User().Email` drives every permission check. |

Email goes out through the Office 365 Outlook connector (Send an email V2), as whichever identity the flow's Outlook connection is set to: the flow's own connection by default, or the person who clicked when the connection is set to invoker (the `powerapps-approvals-and-flows` skill). Microsoft Approvals in Teams is an optional upgrade for executive sign off.

```mermaid
flowchart TD
    APP["Power Apps canvas app<br/>one screen"]
    PA["Power Automate flows"]
    subgraph SP["SharePoint site (one per app)"]
      L1[Main record list]
      L2[File index list]
      L3[Approvals list]
      L4[People and roles list]
      DOC[("Document library<br/>per-record folders")]
    end
    ID["Microsoft Entra ID"] -. identity .-> APP
    APP -->|read and patch rows| L1
    APP -->|calls| PA
    PA --> DOC
    PA -->|write rows| L2
    PA -->|email| MAIL["Outlook"]
    APP -->|read roles| L4
    APP -->|read and patch| L3
```

## Why SharePoint and not Dataverse

Dataverse is the licensed premium database. SharePoint lists are included in standard Microsoft 365 licensing. Backing the app with SharePoint keeps it free of premium per-user licensing, which is usually the difference between the app existing and not existing.

The trade offs you accept:

- No Power Platform Git Integration, no pipelines, no environment routing. All three need Managed Environments, a premium governance feature, on every environment involved. The app's data source does not matter, a SharePoint backed app in a solution would qualify on a managed environment. Without them, source control is the pac CLI workflow (or the canvas authoring MCP) described in the `powerapps-source-workflow` skill, and shipping is solution export and import from the command line.
- No developer environments to build in. Unmanaged developer environments can no longer be created from 2026-11-15 and are suspended from 2026-12-15, and running apps or flows in the managed kind needs premium. Build in the default environment or a production or sandbox environment, and keep a test copy next to production (the `powerapps-source-workflow` skill).
- Delegation limits. SharePoint queries in Power Fx are only partly delegable. Person column filters are non delegable. Keep hot lists small (approvals, roles) and design dashboards so the non delegable parts run over small filtered sets.
- No Business Process Flows. Multi step processes with branching are hand built with containers and a step number column. That is exactly what the patterns in this playbook do.

If a process outgrows this (thousands of records, complex relational data, offline), the grown up option is a model driven app on Dataverse. Note it, do not start there.

## What this playbook builds

Everything in these docs shipped in production. The proven shape is a governed multi step business process:

- A record (a deal, a request, a case) moves through numbered steps: intake, analysis, review, approval, record and lock.
- One app can hold several routes through those steps (a full route and lighter variants) that share one record list, one folder scheme, and shared UI panels.
- Each step has required fields or required evidence (files) before the record can move. Evidence gates count rows in a file index list, not user ticked checkboxes.
- Approvers sign off row by row, in parallel or behind sequential gates, with every decision one auditable row. Rejections send the record back and start a new numbered cycle with full history kept.
- Every record gets its own document folder with standard subfolders, created automatically, with template documents dropped in.
- Email notifications fire at hand offs, deduplicated, with deep links that land the recipient on the exact record.
- Dashboards show record status and personal workload. Finished records are locked read only.
- Who approves and who administers is data in a roles list, not hardcoded names.

Concretely, that covers apps like a deal review and approval portal, a statement of work governance pipeline, an intake and triage desk, or any process where work must pass gates, collect documents, and get signed off.

## The line between code and clicks

This is the most important planning table in the repo. Everything you build falls into one of five buckets. Plan every feature against this table before you start.

### Bucket 1: canvas app source (pa.yaml). Codeable

All of this can be written as YAML source, packed, and shipped (see the `powerapps-source-workflow` skill):

- Screens, group containers, labels, classic buttons, classic text inputs, checkboxes, date pickers, galleries (vertical and horizontal), HTML viewers, icons, rectangles, timers.
- People pickers (`ModernCombobox` searching Office 365 Users) and the attachment upload stack (`Form` plus `TypedDataCard` ClassicAttachmentsEdit plus `Attachments`). A Classic people picker (`Classic/ComboBox`) also packs, but its `SearchItems` cannot live in source and has to be restored in the published msapp by a script in that skill after each ship.
- Every Power Fx formula: App.OnStart, OnVisible, OnSelect, Visible, DisplayMode, Items, Fill, and the rest.
- The theme record, all variables, all navigation logic, all gating logic.

### Bucket 2: canvas app, Studio clicks

These happen only in Power Apps Studio:

- Adding a Power Automate flow to the app (the Power Automate pane) so `.Run()` resolves.
- Running App.OnStart inside Studio, connecting data sources on first open.
- Opening the app for edit and publishing it after a ship, so the picker search fix has a published msapp to work on. Only needed for searchable Classic people pickers.
- Refreshing the app-called flows in the Power Automate pane and publishing, after every import of the flows.

### Bucket 3: Power Automate flow definitions. Codeable after a skeleton exists

Flow logic is JSON and can be authored and edited as code, with one caveat: the trigger, connection references and auth boilerplate are error prone to hand author from nothing. The proven method is skeleton first: a human creates the trigger and connection in the designer, exports the solution, then the JSON logic is written as code. Details in the `powerapps-approvals-and-flows` skill.

### Bucket 4: maker portal clicks. Always manual

- Creating the flow skeletons and connections.
- Importing the first packed .msapp and creating the app-only solution around it. Every ship after that is command line.
- Sharing the app with users, publishing versions.
- Getting the app play URL for deep links.

Solution export and import are not in this bucket. Both are command line, `pac solution export` and `pac solution import --async`, as is `pac canvas download`. See the `powerapps-source-workflow` skill.

### Bucket 5: SharePoint clicks. Always manual (scriptable at best)

- Creating the site, the lists, every column with its exact type and choice values.
- Creating the document library, top level folders, and a templates library.
- Setting permissions on lists and on the confidential folders.
- Seeding the people and roles list.

Columns can be scripted with PnP PowerShell if you want, but plan for by hand building against a written spec. Either way the app code cannot create its own backend. Phase order in references/build-playbook.md is backend first for exactly this reason.

## Design principles (non negotiable)

These are the physics every pattern in this repo assumes:

1. Governance over convenience. Data integrity wins over user shortcuts.
2. Files are truth. When a step needs evidence, gate on rows in the file index list, never on a checkbox.
3. Single source of truth. Workflow state lives in SharePoint. The UI mirrors it. Never the reverse.
4. One writer per column. Every SharePoint column is written by the app or by one flow, never both. The other side only reads it.
5. Cycle awareness. Approval processes that can loop always carry a cycle number, and every approval query filters on the current cycle.
6. Audit fields are mandatory. Every change stamps who and when (`Last_Updated_On` on every patch).
7. Elevated visibility is not elevated authority. Admins see everything, they do not bypass gates.
8. Roles are data. A roles list maps role to person. No hardcoded emails anywhere.

## Where to go next

| You want to | Read |
|---|---|
| Set up the tools | the `powerapps-source-workflow` skill |
| Understand pa.yaml and shipping from source | the `powerapps-source-workflow` skill |
| Design the lists | the `powerapps-sharepoint-data` skill |
| Understand the app shell | the `powerapps-architecture-and-ui` skill |
| Write correct Power Fx | the `powerapps-powerfx` skill |
| Build steppers, gates, panels | the `powerapps-architecture-and-ui` skill |
| Build approvals and permissions | the `powerapps-approvals-and-flows` skill |
| Build the flows | the `powerapps-approvals-and-flows` skill |
| Know every manual click | references/manual-steps.md |
| Build a whole new app start to finish | references/build-playbook.md |
| Wire an AI assistant into the build | references/working-with-ai.md |
| Fix an error | the `powerapps-troubleshooting` skill |
