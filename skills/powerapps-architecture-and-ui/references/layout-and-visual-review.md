# Layout, visual consistency, and the visual review

How to size and colour controls so they hold up on every screen, how to add a phone layout without touching the desktop one, and the review that finds what is left. Everything here was a visible bug on a production app first.

---

## Settle the display setting before judging any size

Settings, Display decides what every size in the app means. With Scale to fit on, the app is drawn at one fixed size and zoomed, so on a wide screen every font and button came out about 1.4 times too big. Making the font values smaller did not help, because the zoom was the cause. For a layout that adapts, turn Scale to fit off and build positions from `App.Width`. Check this setting first whenever someone says the app looks huge or tiny.

## One set of sizes, two units

Classic controls take `Size` in points. Modern controls take it in pixels. The same number in both makes one of them 25 percent off. Keep both values in `App.Formulas` and never type a size into a control:

```
tBody  = 9;     // 12 px body text, Classic controls (points = pixels x 0.75)
pxBody = 12;    // the same text on modern controls
hBtn   = 32;    // every button
hInput = 32;    // every text box, picker and dropdown
lyW    = Min(App.Width - 64, 1200);                  // content width
lyLeft = RoundDown((App.Width - lyW) / 2, 0);        // shared left edge
```

The top bar, the page title and the cards all start at `lyLeft`. When one of them has its own number, it drifts the first time someone changes the others.

## A button fits its text

A fixed width is right until someone rewrites the label. Then the text wraps to two lines or sits off centre against its border. Derive the width from the text, and set `Align: =Align.Center`:

```
// App.Formulas: estimated width in pixels of text at 14 px, Segoe UI
fnTextW(t: Text): Number = Sum(ForAll(Split(t, ""), With({ c: ThisRecord.Value },
    If(c exactin "iljI|.,:;'!", 3.4, c exactin "tfr", 4.7, c = " ", 3.8,
       c exactin "mM", 11.8, c exactin "wW", 10.6, 7.6))), Value);

// button
Width: =fnTextW(Self.Text) + 2 * 16
```

At 12 px the estimate runs a little wide, which is the safe side. When one button wraps, check every button in every dialog. The same fixed width was copied everywhere.

## Colour has one job each

Write the roles down before styling, then give each colour one of them:

| Role | Example treatment |
|---|---|
| The one main step on the page | Solid brand colour, white text |
| Does something (open, record, upload) | Soft tint of the brand colour, dark text |
| Steps back or manages (cancel, close, move back) | Soft grey, dark text |
| Needs attention (view the changes) | Soft amber |
| Done | Green, and nothing else is green |

- A button with no fill on a page of the same colour is invisible as a button. Around 45 buttons on one app had that problem.
- A selected tab with the same tint as a button reads as a button. Mark the selected tab with an underline and bold text.
- Green for "done" and green for a waiting status are two meanings in one colour. So is the link colour used as a warning dot.

Before restyling, show two or three options as a mockup and let the owner choose. A written description of a colour gets a yes that turns into a no on screen.

## A stage bar people can read

A row of tinted tiles hides which stage is open when the tint is close to the page colour. A step line works better: circles on a line, a green tick for done, a filled number for the current stage, and a thick ring around the stage being viewed. Under it, one panel names the viewed stage and says whether it is finished and read only, with a button back to the current stage. The click behaviour is the clickable stepper in `references/ui-patterns.md`.

## Locked values must look locked

Modern text inputs ignored `Fill` when disabled or in view mode, so a locked field looked the same as an open one. Show a locked value in a disabled `Classic/TextInput` with a grey fill, or as plain text. An empty locked field says "Not set" and never shows the hint for typing.

## Layers and edges

- An earlier sibling in the YAML is drawn underneath a later one. A transparent "click outside to close" catcher goes before the menu it closes. Placed after it, the catcher swallowed every menu click on a live app. After adding one, click a real menu item in preview.
- A control that fills its container covers the container's right and bottom border. Leave it one pixel short on both.
- A modern button laid over an Attachments control takes the click. Style the Attachments control itself as the button.
- Modern controls in a gallery that wraps to a second row drew as grey boxes on a phone width. Use a Classic button there.

## A phone layout inside the same app

One switch, and every phone value wraps the desktop value unchanged:

```
// App.Formulas
lyPhone = App.Width <= 600;

// any property
X: =If(lyPhone, 16, <the desktop formula, unchanged>)
// a control that exists only on phones
Visible: =lyPhone && <its own condition>
```

- Tables become cards, the top tabs become a bottom bar, and side by side fields stack.
- Phones have overlay scrollbars. Padding that makes room for a desktop scrollbar leaves an uneven margin.
- To open a long page at the top, `SetFocus` a Classic label with `TabIndex: =If(lyPhone, 0, -1)`. `SetFocus` on a modern button does not compile.
- A uniform height gallery cuts long rows. One HtmlViewer with `AutoHeight` on fits its text.
- Compare the source before and after with a script. Any changed property that is not `If(lyPhone, new, old)` is a desktop change you did not mean.
- Preview with Studio's Play mode and its device picker. Resizing the browser pane does not resize Studio's preview. Then check the published app at the same width.

## The visual review

Run it before calling a UI change done. A review of one screen finds one bug. These steps find the rest.

1. **Read the source with a script.** List every control of one kind with its `X`, `Y`, `Width`, `Height`, `Size` and `Fill`, and look for the odd one out: a typed number among shared ones, a point size on a modern control, a button without a fill.
2. **Compare pages that should look like one page.** When a record is split over two screens, the back link, title, stage bar and side column need the same position on both. Click across the split and watch for a jump.
3. **Look at the published app at 1920, 1366, 768 and 390 pixels wide.** Studio's preview drew black boxes and half drawn cards that were not in the published app, and it hides real ones.
4. **Open every dialog, menu and side panel**, at the smallest width too. That is where text wraps and boxes do not fit.
5. **Use bad data.** The longest name, an empty field, no rows, a locked record, a record that was returned.
6. **Read every label with the sentence next to it.** "Waiting on others. Waiting on Finance" says it twice. The label carries the status, the sentence starts with the facts.
7. **Say what you did not see.** A stage no record has reached yet, or an upload box you did not open, goes in the report as not checked.
