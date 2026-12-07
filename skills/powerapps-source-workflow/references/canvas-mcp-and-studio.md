# The canvas authoring MCP and driving Studio

Two ways to change a live app without a pack: an agent editing the open Studio session through the MCP, and an agent clicking through Studio with a browser tool.

---

## The canvas authoring MCP, the other way in

Microsoft's canvas authoring MCP server (the `canvas-apps` plugin in the microsoft/power-platform-skills repo, generally available since September 2026) edits a live Studio session from an agent: `sync_canvas` pulls the open app into local pa.yaml, `compile_canvas` pushes edited pa.yaml back, and `describe_control` returns the real property names and versions for a control. Its docs list no premium licence, Managed Environment or Dataverse requirement. It needs the .NET 10 SDK, an app already saved once in Studio, coauthoring turned on (Studio, Settings, Updates), and the Studio tab kept open while it works. Without coauthoring the MCP has no session to work on.

Where it fits next to pack and ship:

- It edits the app in place in Studio, so the AppId never changes and there is no solution import, which also means no flow refresh. Publish in Studio afterwards, then pull into the repo as after any Studio edit. A Studio Publish on an app with no change does nothing, so if the compile already went out, change a property and change it back (typed, not Undo) before you publish again.
- `describe_control` replaces guessing property names and control versions from memory (the `AccessibleLabel` and modern rename traps in `references/source-workflow.md`).
- Searchable Classic pickers lose their search on a compile, as on a pack, and `sync_canvas` has been reported to drop the hidden data field children that give a Classic combo its Person layout. Move them to `ModernCombobox`, which the MCP compiles with no loss.
- A big rebuild, a restyle across every screen, or an app nobody can keep a Studio tab open for, still goes through pack and ship.

Traps it does not tell you about:

- `compile_canvas` reports "Validation FAILED" when there are only warnings. Read the error count. Zero errors means the change applied.
- A formula containing `: ` needs a `|-` block scalar here too. Inline, the compile fails with `YamlInvalidSyntax`.
- Swapping a control's type in a session (Classic combo to `ModernCombobox`, say) leaves every formula that names it bound to the old control, the control's own properties included. Pickers searched nothing and a card kept showing its empty state after a pick. A formula rebinds only when its text changes, and putting the old text back afterwards keeps the new binding. So wrap each of those formulas in `If(true, ...)`, compile, restore the original text, and compile again. With dozens of formulas, script the wrap and the restore over the synced pa.yaml.
- The `ModernCombobox` behaviours in `references/people-pickers.md` (hidden container resets the pick, `DisplayMode` read from elsewhere) show up here first, because the MCP is the quick way to make the swap.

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
- A publish toast from an earlier session can still be on screen. Read the time on it.

Test against real data without changing it. A blank new record form is safe for picker search: type a name, read the list, select nothing.
