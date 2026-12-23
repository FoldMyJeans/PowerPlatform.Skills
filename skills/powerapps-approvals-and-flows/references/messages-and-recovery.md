# Messages people act on, and flows that undo a half finished action

What a notification has to say, where its link lands, how an approval in Teams fits next to the app, and what a flow does when its second write fails.

---

## What each message says

The reader is switching between ten things. Each email or Teams message answers four questions, in this order, and stops:

1. Who did what, by name in the real message. "The finance lead returned the deal for changes."
2. Where the record is now. "It is back at the draft step."
3. What the reader does next, with the button named exactly as it appears in the app. "Press **Move to: Approval**."
4. What happens after that, if it affects someone else. "Every approver then decides again."

- Words that only the builder understands go. "Owner" and "a new snapshot is taken" both got a "what does this mean" reply on a real build. Use the role title the reader knows.
- Someone who holds two roles on a record gets one email, not one per role. Collect the addresses and remove duplicates before sending.
- A comment typed on several lines has to be escaped first and its line breaks turned into `<br>` afterwards. The other order prints a literal `<br>`.
- Read a new wording as a sent email, not in the flow designer. Send it to yourself.

## Where the link lands

Each email opens the step it is about, not whatever step the record has reached since. Add the step to the deep link (`&dealId=<id>&view=<step>`) in the flow that sends it. The app opens that step for viewing only, and the record does not move. An email sent before the parameter existed keeps opening the current step. The app side is Deep links in the `powerapps-architecture-and-ui` skill.

Test with an old link: move a test record forward, then click the email from an earlier step. The step from the email opens, and the record's real step in SharePoint is unchanged.

## Approving from Teams is optional

A Teams card is quick, but the approver decides without seeing what changed. If the app shows changes, comments or files that matter, let the sender choose with a checkbox on the step that asks for approval.

- Say on screen what the off state means. With the card off and no email in its place, the approver hears nothing.
- The flow reads the row again after the click. If somebody already decided in the app, or the record moved on, it writes nothing and tells the person.
- The card and the app write the same columns with the same values, plus one that records where the decision was made.

## Undo the first write when the second one fails

Many flows make two changes that belong together: save the decision, then move the record. Move the file, then update its index row. If only the first one lands, the data contradicts itself and nobody is told, because the app saw a green first step.

```
Record_decision        PATCH the approval row
  Move_record          PATCH the deal, runAfter Record_decision [Succeeded]
  Reread_deal          GET the deal, runAfter Move_record [Failed, TimedOut, Skipped]
    If_not_moved       the deal is still at the old step
      Undo_decision    PATCH the approval row back to Pending, clear the date and the comment
      Tell_person      "Your decision was not saved. Please decide in the app."
```

- **Read before you undo.** A step that timed out may still have saved. Undo only when the record really did not move.
- **Include `Skipped` in `runAfter`.** When a step between the two fails, the second write is skipped, not failed.
- **Only undo for the change that matters.** If the record moved and just the chat message failed, the decision stands.
- **Always answer the app.** Every branch, the undo included, ends in a Response with a result the app shows. A file flow returns "moved", "put back" or "could not move".
- **Report the send on its own.** If the email went out and a later step failed, the answer is still "sent". Otherwise the user sends it twice.
- A file keeps its library item id when it moves, so an index check that matches on id sees nothing wrong with a row that points at the old folder.

Failures like these are hard to cause on purpose. Run the normal path from start to finish, run each undo call alone against a test record, and say in the handover that the whole undo path has not been seen live.

## Test without mailing real people

Before each test, read who the flow would write to, for that record, at that step. A test record needs test people in every role, not only the first. On a record that keeps real approvers for a demo, write down which buttons message them (remind, the last approval, asking again) and do not press them. Check scheduled flows too: a daily reminder can pick the test record up overnight.
