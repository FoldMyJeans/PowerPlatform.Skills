# The canvas authoring MCP and driving Studio

Two ways to change a live app without a pack: an agent editing the open Studio session through the MCP, and an agent clicking through Studio with a browser tool.

---

## The canvas authoring MCP, the other way in

Microsoft's canvas authoring MCP server (the `canvas-apps` plugin in the microsoft/power-platform-skills repo, generally available since September 2026) edits a live Studio session from an agent: `sync_canvas` pulls the open app into local pa.yaml, `compile_canvas` pushes edited pa.yaml back, and `describe_control` returns the real property names and versions for a control. Its docs list no premium licence, Managed Environment or Dataverse requirement. It needs the .NET 10 SDK, an app already saved once in Studio, coauthoring turned on (Studio, Settings, Updates), and the Studio tab kept open while it works. Without coauthoring the MCP has no session to work on.

Where it fits next to pack and ship:

- It edits the app in place in Studio, so the AppId never changes and there is no solution import, which also means no flow refresh. Flow changes still ship as a flows solution import, and that import still needs the flow refresh in Studio and a Publish, or the app's flow calls fail for everyone but the flow owner. Rollback is the app's Versions page (Restore), not a saved export. Publish in Studio afterwards, then pull into the repo as after any Studio edit. A Studio Publish on an app with no change does nothing, so if the compile already went out, change a property and change it back (typed, not Undo) before you publish again.
- `describe_control` replaces guessing property names and control versions from memory (the `AccessibleLabel` and modern rename traps in `references/source-workflow.md`).
- Searchable Classic pickers lose their search on a compile, as on a pack, and `sync_canvas` has been reported to drop the hidden data field children that give a Classic combo its Person layout. Move them to `ModernCombobox`, which the MCP compiles with no loss.
- A big rebuild, a restyle across every screen, or an app nobody can keep a Studio tab open for, still goes through pack and ship.

Traps it does not tell you about:

- `compile_canvas` reports "Validation FAILED" when there are only warnings. Read the error count. Zero errors means the change applied.
- A formula containing `: ` needs a `|-` block scalar here too. Inline, the compile fails with `YamlInvalidSyntax`.
- Swapping a control's type in a session (Classic combo to `ModernCombobox`, say) leaves every formula that names it bound to the old control, the control's own properties included. Pickers searched nothing and a card kept showing its empty state after a pick. A formula rebinds only when its text changes, and putting the old text back afterwards keeps the new binding. So wrap each of those formulas in `If(true, ...)`, compile, restore the original text, and compile again. With dozens of formulas, script the wrap and the restore over the synced pa.yaml. The fix does not hold through later compiles. A compile of an unrelated change brought the stale bindings back, and a picker card showed its empty dropdown again. After any compile on an app that had a swap, run the wrap and the restore again over every swapped control, not only the ones you just touched.
- A compiled change can vanish from the session. After a preview reload, a styling change that had compiled with zero errors was gone. Before you publish, run `sync_canvas` into a new empty folder and check the change is in that copy. Never sync into a folder that already has files, the result mixes old and new.
- The sync leaves out properties that hold their default value, so a comparison with your source shows them as removed. Ignore those and look at the rest.
- New controls can land in the wrong order on the first compile. Compile a second time, then check the layers.
- Batch the edits, look at them in preview, and publish once. Every publish is a saved version, and on one app users had to accept the data access prompt again after it.
- The `ModernCombobox` behaviours in `references/people-pickers.md` (hidden container resets the pick, `DisplayMode` read from elsewhere) show up here first, because the MCP is the quick way to make the swap.

## Moving other Classic controls to modern

`describe_control` gives the contract. What it does not say is which properties change meaning on the way over:

- `Classic/DropDown` to `ModernDropdown`. `Default` becomes a record, `={Value: "USD"}` for an `Items` of plain text, and `ItemDisplayText: =ThisItem.Value` names the column to show. Readers of `.Selected.Value` keep working. Drop the Classic `Items.Value` line.
- `Classic/CheckBox` to `ModernCheckbox`. `Text` becomes `Label`, and the output is `.Checked`, not `.Value`. Every formula that reads `chk_X.Value` must change in the same compile, which a regex over the synced pa.yaml does reliably.
- `Classic/DatePicker` to `ModernDatePicker`. `DefaultDate` stays, the hint text moves to `Placeholder`, and `Format: =DatePickerFormat.Short` gives the same short date. Readers of `.SelectedDate` keep working.
- Hidden leftover icons (a chevron set to `Visible: =false` that nothing reads) are deleted, not converted. Grep for the name first.
- Buttons, labels and text inputs stay Classic for now. `ModernButton` has no fill, hover, pressed or disabled colours, only an appearance and one base colour, so a styled button cannot be matched. `ModernText` has no `Role`, which labels use for headings. Converting them means a restyle, not a swap.

Script the conversion over the synced pa.yaml: keep a fixed set of properties per control, rename the ones above, add the modern styling, then run the rebind for every converted control.

## Driving Studio from a browser tool

An agent with a browser tool can run the Studio steps of a ship by itself, once a person has signed in. An agent never types the password. These are what the tool does not tell you.

- The Studio canvas and its panes sit in a cross origin frame. Accessibility trees, element search and page scripts see only the portal header around it, so work from screenshots and coordinates. Keep the browser's own desktop viewport. An emulated 1600 by 1000 viewport left Studio unresponsive. Take a new screenshot after anything that changes the layout.
- After Publish, the confirmation dialog can arrive late or never, and Studio then only saves. Read the app's Versions page in the maker portal. If the newest version is not the published one, use Publish this version there.
- The screen lags behind your input, and more so while flows are out of the app and formulas are in error. A menu or list can appear 10 to 20 seconds after the click, and a screenshot can show the state before it. Clicks queue up and land later. Only click a target that a screenshot already shows, and never chain a click on a search result in the same batch as the search.
- Studio opening read only with "you already have editing control elsewhere" is your own earlier session. Override takes it back. If the banner names someone else, stop and ask.
- In the Power Automate pane, Add flow lists every flow in the environment, other apps' flows included. Search the exact name and see the single result before you click it.
- Row menus hold Edit, Refresh and Remove from app close together, and a list that shrinks loses its scrollbar, so the menu button moves sideways. Check the open menu before you click an item. A stray Refresh is harmless but makes the list look stuck.
- When the pane's list is empty, a large Create new flow button sits where the search results were. Clicking it opens the flow designer. Close it, nothing is created until you pick a template.
- In App checker, Formulas lists an Errors group above Warnings. No Errors group means zero errors. Delegation warnings on existing formulas do not count.
- Studio cannot add a flow that is switched off. It says "Unable to add flow" and gives no reason. Turn the flow on first.
- A publish toast from an earlier session can still be on screen. Read the time on it.

- Do not press Escape in a Studio preview. It leaves preview and can drop the state you were testing. Use the preview's own close button.
- Read a button's `OnSelect` before you press anything that notifies, sends or emails. A "notify the team" button sent at once to everyone named on the record, a real finance lead included. Test sends only on records whose people are your own test accounts.

Test against real data without changing it. A blank new record form is safe for picker search: type a name, read the list, select nothing.
