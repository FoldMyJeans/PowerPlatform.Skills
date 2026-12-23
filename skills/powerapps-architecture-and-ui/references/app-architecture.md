# App architecture. The single screen shell

The apps built with this playbook are single screen applications. The app never navigates between Studio screens. It stays on one screen and swaps which containers are visible using variables. This doc is the shell: view state, OnStart, OnVisible, theme, and naming.

---

## Why one screen

- Power Apps requires globally unique control names, so you cannot copy a shared panel onto four screens. One screen means shared panels (documents, approvals, stepper) exist once and are made route aware with `Switch`.
- Navigation state is one variable instead of `Navigate()` scattered everywhere.
- Everything that must react together (top bar, stepper, step containers) lives in one scope.

The cost is one large YAML file, careful `Visible` discipline, and hidden views that keep running their formulas until you gate them (see Hidden views still query SharePoint below). Worth it every time so far.

## The container tree

```
scr_Main  (the only screen)
└─ con_App                    master container, full screen
   ├─ con_TopBar              always visible: logo, route badge, Home button, stepper gallery
   ├─ con_Menu                the home directory of entry buttons      (varView = "MENU")
   ├─ con_Guide / con_Verdict guided routing questions and result      ("GUIDE", "VERDICT")
   ├─ con_RouteFull / ...     one container per route or per step
   │    └─ con_Step1..N       one container per step inside the route
   ├─ con_Docs                SHARED documents panel (all routes)
   ├─ con_Approvals           SHARED approval panel (all routes)
   ├─ con_FolderGate          SHARED "create the folder first" gate
   ├─ con_Tracker             dashboard: all records                    ("TRACKER")
   ├─ con_ApprovalsDash       dashboard: approval workload              ("APPROVAL_DASH")
   └─ tmr_Notify_Debounce     hidden timer, last child (see references/ui-patterns.md)
```

Containers are plain manual layout group containers positioned by X and Y. No auto layout.

## View state

One string variable decides what shows:

```
// App.OnStart
Set(varView, "MENU");

// every top level container
Visible: =varView = "FULL_FLOW"

// navigating
OnSelect: =Set(varView, "FULL_FLOW")
```

Step containers add the step condition. The standard visibility formula, including a dev override and the stepper browse state:

```
// container for step 2 of the full flow
Visible: =varView = "FULL_FLOW"
    && !IsBlank(varDeal)
    && If(varViewStep > 0, varViewStep, varDeal.Current_Step) = 2
```

The `varViewStep` part is the clickable stepper pattern (browse a step without moving the record), detailed in references/ui-patterns.md. A useful addition is `varDevStep` (0 is normal, 1 to 8 force shows a step for debugging) and a SubStep condition for A and B phases.

## Hidden views still query SharePoint

A container with `Visible` false hides its children. It does not stop their formulas. Delayed load (`delaycontrolrendering` in the app's flags) defers whole screens until they open, and in a single screen app every view sits on the one screen that is already open, so it does not help here.

Measured with Live monitor on a production single screen app, delayed load on: labels, button colours, gallery `Items` and combo `DefaultSelectedItems` on hidden views all queried SharePoint at launch, again on every change of a variable they read, and again after every `Refresh` of their list. Launch with only the home view showing cost 123 requests. How to take that measurement is in the `powerapps-troubleshooting` skill.

The fix is to gate every data bound property that is not a behaviour property (behaviour properties like `OnSelect` only run when fired) on the view's own container:

```
// label on the approvals panel
Text: =If(con_Approvals.Visible,
    CountRows(Filter(Approvals, Deal.Id = varDeal.ID
        && Review_Cycle = varDeal.Review_Cycle
        && Decision.Value = "Pending")) & " pending",
    "")

// gallery on the tracker: no else branch, a hidden gallery gets an empty table
Items: =If(con_Tracker.Visible, Sort(Deals, Last_Updated_On, SortOrder.Descending))
```

| Property | Neutral value while hidden |
|---|---|
| Text | `""` |
| A colour (`Fill`, `Color`, `BorderColor`) | `RGBA(0,0,0,0)` |
| `DisplayMode` | `DisplayMode.Disabled` |
| A true or false property | `false` |
| Gallery `Items` | no else branch |

On that app the gate took launch from 123 to 60 requests, and idle with a record selected from about 108 to 15 requests per 40 seconds. Gate on the container whose own `Visible` formula carries the view condition, not on an inner container that is always true.

Leave these ungated:

- Anything another control reads as a gate where blank means "allowed". A picker's `DefaultSelectedItems` that a Save button writes back, where a blank picker means "remove the reviewer": gated, a save while that view is hidden clears the person. A "missing items" label that a Next button checks with `IsBlank`: gated to `""`, it reports nothing missing and the button opens. To gate these safely, the reader first needs its own "the view has loaded" condition.
- A form's `DataSource` and `Item`.
- A Classic people picker's `Items` and `SearchItems`. The picker search fix in the `powerapps-source-workflow` skill expects a plain `Choices()` in `Items`.
- A `ModernCombobox` people picker that may hold an unsaved pick. Hidden, it resets to its `DefaultSelectedItems` and the pick is gone before Save. Inside a view this only matters if the view can close before Save, but a frame around the picker that hides once a person is picked loses the pick every time. Fold such a frame to height 0 instead of hiding it.

Before you gate a control, search the source for every reference to its outputs (`lbl_X.Text`, `cmb_X.SelectedItems`). Anything outside the view that reads one gets the neutral value whenever the view is hidden.

### A repeating timer that refreshes a list

`Refresh(List)` re-runs every formula on the screen that reads that list, hidden views included. A repeating timer that refreshes a list (to pick up rows a flow wrote) therefore re-runs all of them on every tick. On the app above, a 10 second file index refresh was about half of all idle traffic. Refresh only while the view that shows that data is on screen:

```
// tmr_FilesAutoRefresh: Repeat true, Duration 10000
OnTimerEnd: =If(con_Docs.Visible, Refresh(Deal_Files))
```

Any button that leads into such a view and needs fresh rows refreshes the list itself, because the timer no longer does it in the background.

### Load the lists together at launch

Lists read one after another add up. Reads that do not need each other's result go in one `Concurrent`. On one app the last list was requested 1.41 seconds after launch, and about 0.1 seconds after the change:

```
Concurrent(
    ClearCollect(colRoles, Role_Config),
    ClearCollect(colDeals, Deals),
    ClearCollect(colApprovals, Approvals)
)
```

A collection stops at the app's data row limit (500 by default, 2,000 at most), so this is for lists that stay well under it. Open a record from the row already in memory, then read it again in the background, and the page appears at once. Do not reload every list after a small save. Read back the one row that changed.

### Notice changes made by someone else

An open page goes stale when another person, or a decision in Teams, moves the record. One row read every 30 seconds is enough:

```
// tmr_Watch: AutoStart true, Repeat true, Duration 30000
OnTimerEnd: =If(!IsBlank(varDeal) && !varBusy,
    Refresh(Deals);
    With({ live: LookUp(Deals, ID = varDeal.ID), old: varDeal },
        If(!IsBlank(live) && live.Modified <> old.Modified,
            Set(varDeal, live);
            If(live.Current_Step <> old.Current_Step,
                Notify("Someone else moved this deal. The page now shows the latest.",
                       NotificationType.Information)))))
```

`varBusy` is true while a save runs, so the timer never swaps the record in the middle of one. The `Refresh` re-runs every formula bound to that list, so gate those first.

## When one screen becomes several

A very large app can be split, for example steps 1 to 3 on one screen and 4 to 6 on another. Three things then need care. The header, stage bar and side column must sit at the same position on both, or the page jumps. `Navigate` is refused in `OnVisible`, so a one shot timer sends a record to the screen that owns its step. Every timer checks `App.ActiveScreen`, or it keeps running for a page nobody is on.

## App.OnStart: the numbered sections

Structure OnStart as commented, numbered sections. This is the proven order:

```
// 1) DEV OVERRIDE
Set(varDevStep, 0);

// 2) CORE CONTEXT
Set(varDeal, Blank());
Set(varView, "MENU");

// 3) DEEP LINK HANDLER (see below)

// 4) PER FEATURE STATE DEFAULTS
Set(varViewStep, 0);
Set(varStep5_SubStep, "A");
// ... every step flag, counter, and sort default

// 5) SEND NOTIFICATION GATE
Set(varSendNotification_Ready, true);
Set(varSendNotification_TimerStart, false);

// 6) TYPED DEFAULTS (patch safety, see the `powerapps-powerfx` skill)
Set(varApprovalDefault, Defaults(Approvals));

// 7) THEME (see below)

// 8) USER CACHE
Set(varUserEmailLower, Lower(User().Email));

// 9) ROLE MAPPING (from the roles list)
Set(varCOO, LookUp(Role_Config, Role_Name.Value = "COO").Assigned_To);

// 10) GLOBAL ROLE CHECK
Set(varIsAdminOrGlobalRole,
    !IsBlank(LookUp(Role_Config,
        Role_Name.Value = "Admin" && Lower(Assigned_To.Email) = varUserEmailLower))
    || varUserEmailLower = Lower(Coalesce(varCOO.Email, ""))
    /* || the other global roles */ );
```

Two operational facts about OnStart:

- In Studio, OnStart does not run by itself while editing. After any OnStart change, right click App in the tree view and Run OnStart, otherwise every variable is blank and themed controls render black.
- OnStart runs once per app load. Anything that must survive a refresh or reflect live data belongs in OnVisible, not here.

## Deep links

Every notification email links to the app with `&dealId=<id>` appended (and optionally `&view=<step>`). OnStart section 3 handles it:

```
If(
    !IsBlank(Param("dealId")),
    Set(varDeal, LookUp(Deals, ID = Value(Param("dealId"))));
    If(
        IsBlank(varDeal) || Coalesce(varDeal.Is_Locked, false),
        Set(varDeal, Blank()); Set(varView, "MENU"),
        Set(varView, "PROCESS")   // or compute the record's route view
    )
);
```

The `view` parameter refinement: each email carries the step it is about, so an old email opens that step even after the record has moved on. Set the viewed step, `Set(varViewStep, Value(Param("view")))`, and only when that step has been reached. `varDeal` stays as SharePoint has it, because the move buttons compare its step with the live one. The page then says which step is being viewed and where the record really is. Locked records skip everything and land on Home.

The app play URL that emails point at comes from the maker portal (Apps, Details, Web link). It is environment specific, and it carries the environment id (`/play/e/<environmentId>/a/<appId>`). Keep it whole: from May 2026 the Power Apps mobile app opens a canvas deep link only if it includes the environment id. Buttons that pass it to flows must carry the real URL, a placeholder here is the classic dead email link bug.

## scr.OnVisible: the data sync point

OnVisible runs on load and whenever the screen becomes visible again. It is the only place local mirrors get rehydrated from SharePoint. The proven step order:

```
// 1  Refresh every data source
Refresh(Deals); Refresh(Deal_Files);
Refresh(Approvals); Refresh(Role_Config);

// 2  Safe record reload (never trust the stale local copy)
If(!IsBlank(varDeal),
    Set(varDeal, LookUp(Deals, ID = varDeal.ID)),
    Set(varView, "MENU"));

// 3  Auto clear stale dev override when the record changed

// 4  Mirror sync: local UI mirrors re-read from SharePoint
Set(varStep5_SubStep, Coalesce(varDeal.SubStep.Value, "A"));

// 5  Re-cache the user email

// 6  Recompute the numeric step for the progress bar

// 7  Reset per step state when the loaded record CHANGED
//    (compare varPrevDealID against varDeal.ID)

// 8+ Evidence checks (file counts), permission flags (varStepN_CanEdit),
//    approval counts and flags, all recomputed fresh

// 13.5 Rehydrate persisted UI state, for example a saved confirmation
//    flag that drives a green button state, from its SharePoint columns

// 15 Track state for next time
Set(varPrevDealID, If(IsBlank(varDeal), Blank(), varDeal.ID));

// 16 Build display collections
ClearCollect(colProcessSteps,
    { StepNum: 1, StepName: "Request", Status: If(1 < varStepNum, "Completed",
        If(1 = varStepNum, "In Progress", "Locked")) },
    /* ... one row per step ... */ );
```

The principle behind every step: SharePoint is the source of truth, local variables are mirrors. Any state that drives UI and survives navigation must be re-derivable from SharePoint here, or it will be wrong after a refresh. The named bug this prevents: a "saved" green state that vanishes on reload because it only ever lived in a variable.

## The theme

One record in OnStart, referenced by every control:

```
Set(varTheme, {
    Primary:   ColorValue("#667eea"),
    Secondary: ColorValue("#764ba2"),
    Success:   ColorValue("#22c55e"),
    Warning:   ColorValue("#f59e0b"),
    Danger:    ColorValue("#ef4444"),
    Info:      ColorValue("#3b82f6"),
    Light:     ColorValue("#f9fafb"),
    Dark:      ColorValue("#1f2937"),
    Border:    ColorValue("#e5e7eb"),
    White:     ColorValue("#ffffff")
});
```

Rule: `Fill: =varTheme.Primary`, never `Fill: =RGBA(102,126,234,1)`. Two allowed exceptions: inline CSS inside HtmlViewer controls (they cannot read app variables) and intentional gradient headers. Hardcoded colors were the one shortcut that got regretted in production. Do it right from the start: even a route colored top bar switches `con_TopBar.Fill` from theme colors, and controls that must match it reference `con_TopBar.Fill`.

## Naming conventions

Any new control or variable follows them:

Controls, by prefix: `btn_` button, `lbl_` label, `lblHdr_` and `lblCol_` gallery header and column labels, `txt_` text input, `cmb_` combo box, `chk_` checkbox, `tgl_` toggle, `dp_` date picker, `frm_` form, `dc_` data card, `att_` attachment control, `gal_` gallery, `con_` or `cnt_` container, `htm_` HTML viewer, `ico_` icon, `rec_` rectangle, `tmr_` timer, `cmp_` component, `scr_` screen.

Scope in the middle: `btn_Step7_Approve`, `lbl_S1_SalesVal`, `cmb_Step5_Network_SME`. The scope token matches the container or step the control lives in.

Variables: everything starts with `var`. `var<Concept>` for app wide (`varTheme`, `varDeal`, `varUserEmailLower`), `varStep<N>_<Concept>` for step scoped (`varStep7_AllApproved`), `varStep<N><Sub>_<Concept>` for substep scoped (`varStep5A_FormDirty`). Collections start with `col`.

Rename debt is real. One production build needed a dedicated cleanup pass with a rename map (old name to new name) because auto generated names (`Rectangle1`, `DataCardValue1`) and inconsistent prefixes made every conversation about the app ambiguous. Name things correctly at creation and you never pay that tax. If you do rename later: bulk find and replace in the YAML in VS Code is safe for mechanical renames, then test in Studio, and keep a rename map doc for old commits and screenshots.

## Copy rules for on screen text

Professional register for a senior audience. Spell out acronyms on first use, never show bare codes (write "Change request review (form CR2)", not "CR2"). Use the % sign instead of the word percent. No em or en dashes, no semicolons in labels. Buttons that move the record are named for where it goes ("Move to: Financial analysis"), not generic "Next".
