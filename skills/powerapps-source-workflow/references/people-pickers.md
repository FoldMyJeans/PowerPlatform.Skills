# People pickers in source

A people picker that survives a source ship, an MCP compile and a Studio publish, and the Classic picker for apps that still have one. Why the Classic picker loses its search is under "What pack can and cannot do" in `references/source-workflow.md`.

---

## The modern people picker

Add the Office 365 Users connector as a data source once. Then each picker:

```yaml
            - cmb_S1_SalesOwner:
                Control: ModernCombobox@1.1.2
                Properties:
                  Items: |-
                    =ForAll(
                        If(Len(Trim(Self.SearchText)) < 2, Blank(),
                            Office365Users.SearchUserV2({searchTerm: Trim(Self.SearchText), top: 25}).value) As u,
                        {Claims: "i:0#.f|membership|" & Lower(u.Mail), DisplayName: u.DisplayName,
                         Email: Lower(u.Mail), Department: "", JobTitle: "", Picture: ""})
                  ItemDisplayText: =ThisItem.DisplayName
                  SelectMultiple: =false
                  DelayOutput: =true
                  DefaultSelectedItems: |-
                    =If(IsBlank(varDeal.Sales_Owner.Email), [],
                        Table({Claims: "i:0#.f|membership|" & Lower(varDeal.Sales_Owner.Email),
                               DisplayName: varDeal.Sales_Owner.DisplayName, Email: Lower(varDeal.Sales_Owner.Email),
                               Department: "", JobTitle: "", Picture: ""}))
                  Appearance: =Appearance.Outline
                  BorderStyle: =BorderStyle.Solid
                  X: =24
                  Y: =60
                  Width: =300
```

Why each line is there:

- `Items` returns records shaped like a SharePoint person. Every formula that already reads `cmb_X.Selected.Email`, `.Selected.DisplayName` or `SelectedItems` keeps working, so moving a Classic picker over touches only the picker and its writers.
- `Items` must be typed. `If(cond, [], Office365Users.SearchUserV2(...).value)` makes an untyped table, because `[]` has no columns (the `powerapps-powerfx` skill, Rule 11). Put the condition inside the `ForAll` source with `Blank()`, as above.
- `SelectMultiple` defaults to true on the modern control. Set it to false on every single person picker.
- `DefaultSelectedItems` builds the same shape from the saved person.
- `Appearance` and `BorderStyle` are the styling handles. The default appearance, `FilledDarker`, renders a grey box that matches nothing else on a classic styled form. Check the enum names with the MCP's `describe_control` before you write them.

The Save writes a full SharePoint person record built from the pick, because the pick is not a SharePoint record:

```
// WRONG: the pick is an Office 365 Users shaped record, not a SharePoint person
Patch(Deals, LookUp(Deals, ID = varDeal.ID), { Sales_Owner: cmb_S1_SalesOwner.Selected })

// RIGHT
Patch(Deals, LookUp(Deals, ID = varDeal.ID), {
    Sales_Owner: If(IsBlank(cmb_S1_SalesOwner.Selected.Email), Blank(),
        {'@odata.type': "#Microsoft.Azure.Connectors.SharePoint.SPListExpandedUser",
         Claims: "i:0#.f|membership|" & Lower(cmb_S1_SalesOwner.Selected.Email),
         DisplayName: cmb_S1_SalesOwner.Selected.DisplayName,
         Email: Lower(cmb_S1_SalesOwner.Selected.Email),
         Department: "", JobTitle: "", Picture: ""})
})
```

Find every writer before the swap. A grep for `cmb_X.Selected` and `First(cmb_X.SelectedItems)` inside `Patch` calls finds them, and the one nobody remembers is usually in a side panel such as a send email form.

Two behaviours differ from the Classic combo:

- A `ModernCombobox` inside a hidden container resets to its `DefaultSelectedItems`. A frame that hid the picker once a person was picked lost the new pick before Save, and Save would have written an empty person. Keep the container visible and fold it to `Height: =0` instead of setting `Visible` to false.
- Reading the picker's `DisplayMode` from another control was unreliable. A link gated on `cmb_X.DisplayMode = DisplayMode.Edit` never showed. Copy the picker's own `DisplayMode` formula into that control instead.

## A fixed list picker

A picker that offers only the people in a roles list (the Finance users, say) needs no search at all, so it moves to `ModernCombobox` with the same `Items` it had as a Classic combo:

```yaml
            - cmb_S1_Finance:
                Control: ModernCombobox@1.1.2
                Properties:
                  Items: =ForAll(Filter(Role_Config, Role_Name.Value = "Finance"), Assigned_To)
                  ItemDisplayText: =ThisItem.DisplayName
                  IsSearchable: =false
                  SelectMultiple: =false
                  DefaultSelectedItems: =If(IsBlank(varFinancePick.Email), [], Table(varFinancePick))
```

`Items` already returns SharePoint person records, so `.Selected` can still be patched straight into a Person column and the writers do not change. Keep `AccessibleLabel`, `DisplayMode`, `OnChange`, the position and the size from the Classic control, drop the Classic styling properties, and set `ItemDisplayText`, which the Classic combo took from `DisplayFields`. The rebind trap in `references/canvas-mcp-and-studio.md` applies here as much as to a search picker.

## A Classic people picker

For an app that still has them. No `SearchItems` line, ever:

```yaml
            - cmb_S1_SalesOwner:
                Control: Classic/ComboBox@2.4.0
                Properties:
                  Items: =Choices(Deals.Sales_Owner)
                  DisplayFields: =["DisplayName"]
                  SearchFields: =["DisplayName"]
                  SelectMultiple: =false
                  DefaultSelectedItems: |-
                    =If(IsBlank(varDeal.Sales_Owner), [], Table(varDeal.Sales_Owner))
                  X: =24
                  Y: =60
                  Width: =300
```

Keep `Items` a plain `Choices(<List>.<PersonColumn>)`. The fix script (Shipping from source in `references/source-workflow.md`) derives search from it, and any other shape is left for a human. Without search text, `Choices` on a Person column returns only the first few dozen people of the directory, so the open list is a sample, not everyone (the `powerapps-powerfx` skill, Rule 24).

The same picker without the patch, a non searchable combo fed by a text input:

```yaml
            - txt_S1_OwnerSearch:
                Control: Classic/TextInput@2.3.2
                Properties:
                  HintText: ="Type a name"
                  X: =24
                  Y: =60
            - cmb_S1_SalesOwner:
                Control: Classic/ComboBox@2.4.0
                Properties:
                  Items: =Choices(Deals.Sales_Owner, txt_S1_OwnerSearch.Text)
                  IsSearchable: =false
                  DisplayFields: =["DisplayName"]
                  SelectMultiple: =false
                  X: =24
                  Y: =100
```

The fix script skips a combo whose `IsSearchable` is false, so this picker never needs the second import. The Save button writes the person with `Sales_Owner: cmb_S1_SalesOwner.Selected`, and a picker that pre-fills from an approvals row carries the cycle filter in its `DefaultSelectedItems` LookUp (the `powerapps-powerfx` skill, Rule 8). Write one picker, then copy its YAML and change the name and the column.
