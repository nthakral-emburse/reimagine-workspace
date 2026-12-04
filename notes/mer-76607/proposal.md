Status: Draft

# Proposal: let people itemize an expense, one item at a time or by night

Ticket [MER-76607](https://emburse.atlassian.net/browse/MER-76607). Written on 2026-12-03 against enterprise-web `main` at `85d6894a`.

## Glossary

| Word | Meaning |
| --- | --- |
| **Itemize** | Split one expense into smaller ones. A hotel bill becomes room nights, parking and meals |
| **Parent** | The expense that is split, for example the hotel bill |
| **Child** | One of the smaller expenses under a parent |
| **Itemization list** | The list of expense types a parent's type allows as children. In the data it is the field `itemizationMosaic`. A type with no list cannot be itemized |
| **Remaining** | The parent amount minus the sum of its children |
| **HC01** | The violation "Amount of expense needs to be fully itemized." The server puts it on a parent whose children do not add up to it |
| **Aggregator** | The backend that enterprise-web calls. It passes saves on to the old backend |
| **Contract** | The written description of the aggregator's requests and answers. Both sides are built from it |
| **Customer setting** | A switch an administrator sets for the whole company |
| **Screen context** | What a page tells the AI chat widget about itself: what is on screen and what the user can do |

Paths are shortened: `F/` is `src/features/expenses/`, `T/` is `F/pages/ExpenseReportDetail/components/LineItemsTable/`, and `D/` is `F/pages/LineItemDetail/`.

## Acceptance criteria

### From the ticket

From the description, word for word:

- **AC-1** As a user, I can manually itemize a hotel bill
- **AC-2** As a user, I want to itemize recurring expenses so I only have to enter it once
- **AC-3** As a user, if my company has made itemization optional then I will not be required to itemize my hotel expense.
- **AC-4** As a user, I can add itemization to folio created itemization if needed.
- **AC-5** Consider ACES and non-ACES paths along with path of hotel receipt addition from within report or from unused expenses.
- **AC-6** Accessibility: accessibility should be built in any UI component developed and brought to production
- **AC-7** Internationalization: the content users see should always be in their language set up in their Emburse account settings
- **AC-8** White label mode: all of our UI components should be able to adapt to white label theme/dark mode
- **AC-9** None of the current functionalities on the expense form & line item level are broken

From the ticket's comment of 2026-12-03, word for word:

- **AC-10** Itemize appears in the row menu and on the line item page only when the report is Draft or Returned and the expense type can be itemized.
- **AC-11** Itemize, or Add item, opens "New item" with the child types for that parent. "Save item" is disabled until a type is chosen and the form is valid.
- **AC-12** Saving a child returns to the report with the parent expanded and the new child in the list.
- **AC-13** The panel shows the number of items, the parent total, the itemized total and the remaining amount. They are correct after every add, edit and delete without reloading the page.
- **AC-14** A parent with no children shows the panel with zero items and Add item.
- **AC-15** A child row opens the child. I can change and save it, and delete it from the row menu after confirming.
- **AC-16** A new child starts with the parent's currency, exchange rate, business purpose, tax location and allocation. Currency and exchange rate cannot be changed on a child.
- **AC-17** Changing the parent's currency, exchange rate, tax location or allocation changes its children too.
- **AC-18** Nightly charges: I enter check-in, check-out, a room rate with its taxes and any nightly extras. One child is created per night for the room and for each extra that is not zero, dated from check-in.
- **AC-19** A stay of less than one night shows "Please enter valid dates for a stay of at least one night." and creates nothing.
- **AC-20** An expense can be saved with a remaining amount. The parent then shows HC01 and the report cannot be submitted until the amounts match.
- **AC-21** When some children of a group save are not created, a message says how many, and the panel shows the ones that were.
- **AC-22** While children load, and when a save fails, the panel says so and offers a retry.
- **AC-23** Saving a parent never removes its children.
- **AC-24** Deleting the parent removes its children from the table.

### enterprise-web

Lines marked (derived) are not in the ticket. They come from the code and from the two architecture documents in the repo.

**Permissions and customer settings**

- **AC-PERM-1** No permission key gates itemization. `PERMISSION_KEYS` has two entries today, for viewing the Pay Me amount and for recalling a report, and neither applies. This ticket adds none, because nothing here differs between users of the same company.
- **AC-PERM-2** Itemize, Add item, and Edit and Delete on a child are shown only when the report is Draft or Returned. Itemize and Add item also need the parent's expense type to have an itemization list. When a condition fails the action is hidden, not disabled.
- **AC-PERM-3** (derived) While the report, the expense types or the itemization lists are still loading, Itemize and Add item are not shown. If that request fails they stay hidden, and Edit, Duplicate and Delete in the same menu keep working.
- **AC-PERM-4** (derived) The setting `usingConditionalHotelItemization` is read through a hook that answers on, off or not known. It is not known while it loads and when the request fails. When it is not known, a line is saved without changing whether it is a parent, so a failed settings request can never put HC01 on an expense by mistake.
- **AC-PERM-5** (derived) The setting decides when a line is saved as a parent, as in classic. Off: a line whose type has an itemization list is saved as a parent from the start, so the server shows HC01 until it is fully itemized. On: a line becomes a parent with its first child and stops being one when its last child is deleted.
- **AC-PERM-6** (derived) The server has the last word. When the aggregator refuses a save because the person does not own the report (403) or the report is no longer editable (409 or 410), the page shows a message and reloads the report. The page does not treat its own hiding of buttons as protection.

**Accessibility**

- **AC-A11Y-1** Each child type tile on "New item" is a button with the type's name. It can be reached with Tab, chosen with Enter or Space, and shows a visible focus ring.
- **AC-A11Y-2** (derived) The button that expands a parent row says whether the row is open, using the expanded state that screen readers read. Today its label changes but it has no such state.
- **AC-A11Y-3** The number of items and the three amounts are announced when they change. A remaining amount that is not zero is marked with words, not only with red.
- **AC-A11Y-4** Each child's row menu button has a name that includes the child, for example "More options for Hotel Room Rate, 24 August". Today every row's button is named "more options".
- **AC-A11Y-5** Loading, a failed save, a partly saved group and a successful save are announced through the shared announcer the app already uses.
- **AC-A11Y-6** Tab order on "New item" follows the screen: type tiles, the form, Cancel, Save item.
- **AC-A11Y-7** (derived) When "New item" opens, focus goes to its heading. After a save or Cancel, focus returns to the parent row on the report, and to the new child when one was created.
- **AC-A11Y-8** (derived) Deleting a child uses the existing confirmation dialog, which keeps focus inside it. After the delete, focus goes to the panel's Add item button.
- **AC-A11Y-9** (derived) The nightly form labels every field, and the "stay of at least one night" message is tied to the date fields and announced.

**Screen context (AI widget)**

- **AC-CTX-1** On the report page, a parent in the line item list also carries its total, itemized total, remaining amount and number of children.
- **AC-CTX-2** New actions on the report page: itemize a line item, add a child to a parent, open a child, delete a child. Each is offered only when the user could do it by hand: the report is Draft or Returned, and for the first two the type has an itemization list.
- **AC-CTX-3** (derived) The existing action that opens a line item for review already accepts a child's id and leads to "Line item not found." After this ticket it opens the child.
- **AC-CTX-4** "New item" registers its own context: the parent with its amounts, the child types offered, and, once a type is chosen, the form with its required fields and field types, as the line item page sends today. Actions: choose a type, save, cancel.
- **AC-CTX-5** On the line item page, a child also sends its parent's id, and a parent sends a short list of its children.
- **AC-CTX-6** (derived) Nothing is registered for an action the page hides. On a report that is not Draft or Returned, no itemize, add or delete action is offered.
- **AC-CTX-7** (derived) The "Registered Pages Reference" table in `docs/architecture/page-awareness.md` gets a row for "New item", the new entries for the report and line item pages, and a correction: it describes nested children as "merged items", and the code nests itemized children.

## Plain summary

Today a person can see that a hotel bill was split into smaller expenses, but cannot split one, open one of the pieces, or change them, so they go back to the old website. This work lets them add the pieces one at a time, or enter a nightly rate once and get one piece per night. The report then shows the pieces under the bill, with how much of the bill is still not accounted for. The pieces start with the bill's currency, purpose and cost assignment, and follow the bill when those change. Afterwards a support person can expect hotel expenses to be finished in the new website, and a bill that is not fully split to carry the same warning it carries in the old one.

## Ticket

- **Key:** MER-76607, "Re-Imagined Experience - Forms & line item parity - Hotel Manual Itemization"
- **Ask:** let people itemize an expense by adding children one at a time or by night, and see and manage the children on the report.
- **Epic:** MER-90525. Blocked by MER-91638 (design and contract) and, for two of its three parts, by MER-74765 (backend).

## Existing designs

- **The Epic's design**, `notes/mer-90525-itemization/refine.md`, story T3. It is still in review. This proposal follows it and differs in three places, listed under "Shared decisions".
- **The contract**, [api-contracts pull request 46](https://github.com/Chrome-River/api-contracts/pull/46), a draft. It holds the two new calls this ticket uses.
- **The backend proposal**, `notes/mer-74765/proposal.md`.
- **Confluence, [Hotel Folio Itemization](https://emburse.atlassian.net/wiki/spaces/PR/pages/4467032117/Hotel+Folio+Itemization)** (version 5, 2026-06-09). It describes the old website and is not the specification.
- **Figma, [T&E Front-End Epic, page "Itemization"](https://www.figma.com/design/O2eRGOwGZkI1cJprkyShOl/T-E---Front-End-Epic?node-id=4952-9122&p=f&m=dev).** The newer section, "Itemization - Needs review", is not signed off.

Where they disagree, and what this proposal does:

| The other design says | This proposal says | Why |
| --- | --- | --- |
| Confluence: Done is disabled until Remaining is 0 | Saving with an amount remaining is allowed, and the parent shows HC01 (AC-20) | The old website's code allows the save and the server raises HC01. Product should confirm (open question 1) |
| Confluence: an itemization shelf slides in beside the form | A "New item" page and a panel under the parent row | The Figma design replaces the shelf. MER-90666 exists because the shelf confuses people |
| Confluence: Add item is enabled only while an amount remains | Add item is always offered on a report that can be edited | The server accepts children that add up to more than the parent and flags it with HC01. Product should confirm (open question 6) |
| Confluence: the parent amount cannot change after itemizing. The page lists this as uncertain | The parent amount stays editable. A difference shows as Remaining and HC01 | No rule that locks it was found in the old code |
| Refine: all of "children follow the parent" is the third pull request | A new child's starting values and the locked currency are in the first pull request | They need no new backend call, and without them a child could be saved in the wrong currency |
| Figma: no nightly form, no empty panel, no loading or failed state, no view of a report that cannot be edited | Those states are specified here in words only | The design has to add them (open question 3) |

## Kind

**Both.** The rules are parity with the old website: which types can be itemized, what a child takes from its parent, nightly charges, HC01. The screens are standard-setting: they follow the new design.

## Scope

**Covered:** enterprise-web only.

It ships as three pull requests:

1. **One child at a time, with the panel.** Needs only calls that exist today.
2. **Nightly charges.** Needs the group create from MER-74765, and the nightly form from design.
3. **Parent changes reach the children.** Needs the group update from MER-74765.

**Not covered:**

- The Compare dialog, Duplicate on a child, and the highlight on a new child. They are MER-90666.
- Folio itemization, MER-75607. Children made from a folio appear in the same panel, and this ticket lets people add to them (AC-4).
- "Apply to all" for warning explanations, MER-89780.
- The currency rounding fix, MER-95750.
- Any backend change. The two new calls are MER-74765.
- Moving the existing line item calls from the hand-written client to the generated one.
- Hiding Edit, Duplicate and Delete on top-level rows of a report that cannot be edited. Today no row action checks the report status. It is a gap, and it is wider than itemization (open question 8).

## Shared decisions

This ticket adds and changes no endpoint, so it has no Contract section. The requests and answers it uses are in the contract pull request and in `notes/mer-74765/proposal.md`.

| What it uses | From | Needed by |
| --- | --- | --- |
| Create one line item with a parent id | Exists today | Pull request 1 |
| Read one line item, including a child | Exists today. Reading a child has not been tried (open question 5) | Pull request 1 |
| Delete line items | Exists today | Pull request 1 |
| Whether hotel itemization is optional, on customer preferences | MER-74765 | The parent flag rule (item 9 below) |
| Create several children in one call | MER-74765 | Pull request 2 |
| Update several children in one call | MER-74765 | Pull request 3 |

1. **After a group save, reload the parent once.** The answer to a group save holds one result per child and no expense data. The parent's amounts, its violations and every child's update date change, and one read returns all of it.
2. **A child whose result is not a success counts as not saved.** The page shows how many were not saved and lists the ones that were. It does not retry by itself.
3. **The three amounts are worked out in the browser** from the report data: the parent amount, the sum of the children, and the difference. The line item page does this today. No call returns them.
4. **Words a person reads belong to enterprise-web,** in `locales/messages.jsonc`. The aggregator's error titles are for logs. Violation text such as HC01 comes from the server unchanged.
5. **New calls use the client generated from the contract.** The existing line item calls stay on the hand-written client in this ticket.
6. **Differs from the refine: starting values come first.** A new child takes the parent's currency, exchange rate, business purpose, tax location and allocation in pull request 1.
7. **Differs from the refine: the parent flag is part of this ticket.** The refine lists "a hook for the setting". The code shows what the hook is for: enterprise-web never marks a line as a parent today, so a company that requires itemization gets no HC01 on a hotel bill created in the new website (AC-PERM-5).
8. **Differs from the refine: a child opens in the existing line item page.** No second page is built for children.

## enterprise-web

### Today

Nothing for itemizing is built. The report can show children that were made elsewhere, and nothing more.

**The report's table**

- The table is `T/LineItemsTable.tsx`. The page mounts it without the report's status (`F/pages/ExpenseReportDetail/ExpenseReportDetail.tsx:350-357`).
- A row with children gets an expand button (`T/LineItemsTable.tsx:289,332-358`). Its label changes between expand and collapse, and it has no expanded state for screen readers.
- Expanded children are grouped by day (`T/LineItemsTable.tsx:420-433`). A child row has a checkbox, the type, and two amounts, then one empty cell (`:434-480`). It cannot be clicked and has no status badge and no menu.
- The row menu offers Edit, Itemize, Duplicate and Delete on every row, whatever the report's status or the expense type. Itemize only closes the menu (`T/components/LineItemRowActions/LineItemRowActions.tsx:73,123-132`).
- Total and Remaining are not shown on the report.

**The line item page**

- Routes: a new line item, a new line item from a transaction, and an existing line item (`src/app/App.tsx:166-189`).
- The header shows Total, Remaining and an Itemize button only when the line already has a child. The button has no action, and Remaining is always red (`D/components/LineItemHeader/LineItemHeader.tsx:298-305,317-332`).
- A child cannot be opened. The page looks for the line among the report's top-level lines only and shows "Line item not found" for a child (`D/LineItemDetail.tsx:148-149,326-328`).
- Editing is switched on whenever the page is not showing tracking. The report's status is not checked (`D/components/LineItemDetailFormsPathShell/LineItemDetailFormsPathShell.tsx:419`).

**Creating and saving**

- Creating a line shows the type picker, then the form, then returns to the report (`F/pages/CreateLineItem/CreateLineItem.tsx:81-83,178-200`). The picker step takes any list of types (`F/pages/CreateLineItem/components/CreateLineItemMosaicStep/CreateLineItemMosaicStep.tsx:12-15`).
- The create request type already has a parent id, a parent flag and a number of days (`src/shared/api/v1/generated/line-items/line-items.ts:179-181`). Nothing sets the parent id, and the create flow takes no parent (`F/hooks/useLineItemCreateController.ts:92`).
- The parent flag is passed through only when a form field supplies it (`F/utils/mapCreateLineItemPayload.ts:38`). An update repeats it only when the loaded line has it (`D/utils/buildLineItemUpdateRequest.ts:523-525`).
- A save that is refused because someone else changed the line is retried once with the new update date (`F/hooks/useSaveLineItem.ts:32-74`).
- After a save or a delete, the report and line item data are fetched again (`src/shared/query/invalidation.ts:272-279,319-354`).
- The line item calls use a hand-written client marked "Stub" (`src/shared/api/v1/generated/line-items/line-items.ts:1-6`). A generated client exists beside it, built from contract 2.12.0 (`package.json:80,141`). Only the customer preference hooks and the guest upload use it.

**Itemization lists**

- Each tile in the type picker's data can carry `itemizationMosaic` (`src/shared/api/v1/mosaicLayouts.ts:14-20`). No code reads it.
- A list is looked up by its key in the same map that holds every list (`D/utils/resolveActiveMosaic.ts:34-49`).

**Customer settings**

- There is one small hook per setting, each reading one field of customer preferences: `src/shared/hooks/useShowSubmitConfirmation.ts:20-33`, `F/hooks/useEmburseAssuranceEnabled.ts:29-42`, `src/shared/hooks/useMaxLineItemsPerReport.ts:27-43`.
- The Assurance hook answers "off" while loading and on failure (`F/hooks/useEmburseAssuranceEnabled.ts:10-24`).
- The preferences answer has no itemization setting yet.

**Currency**

- The spent currency is part of the amount field (`F/components/FormRenderer/utils/v4ToFieldDef.ts:18-23`).
- There is no exchange rate field and no call that looks a rate up. Creating a line sets all three rates to 1 when the form gives none (`F/utils/applyCreateLineItemAmountDefaults.ts:31-33`).
- Nothing can lock a field on a line item today. A way to override a field's state exists and only the "create report" form uses it (`F/utils/fieldStates.ts:15-41`).

**Permissions, screen context, accessibility, text**

- `PERMISSION_KEYS` has two entries (`src/shared/contexts/PermissionContext.tsx:32-37`). The permissions document says a missing key means no access and a failed request means no access (`docs/architecture/permissions.md:153-156`).
- The report's line items register with the AI widget and nest children under their parent (`F/components/ExpenseReportRegistrars/ExpenseReportLineItemsViewContextRegistrar.tsx:63-70`). The action that opens a line accepts a child's id (`:171,186-188`), which leads to "not found".
- The line item page registers the line and its form. It sends nothing about a parent or children (`F/components/LineItemDetailPageShell/LineItemDetailPageShell.tsx:360-380`).
- The table of registered pages is at `docs/architecture/page-awareness.md:531-544`.
- Announcements go through one shared announcer (`packages/enterprise-ui/src/a11y/A11yAnnouncer/A11yAnnouncer.tsx:30-71`). Delete uses one confirmation dialog for the table and the line item page (`T/components/LineItemsDeleteDialog/LineItemsDeleteDialog.tsx`).
- Text is in `locales/messages.jsonc`. "Itemize", "Remaining" and "Total" already have entries (`:583,603,615`).

Read from the code and not run: every statement above.

### Proposal

**Pull request 1: one child at a time, with the panel**

1. **Itemize works, and only shows when it can.** The row menu's Itemize and the line item page's Itemize open "New item" for that line. Both show only when the report is Draft or Returned and the line's type has an itemization list. For a person: Itemize stops appearing on expenses that cannot be split.
2. **The table learns the report's status and each type's itemization list.** The page passes the status down, and a small helper answers "can this line be itemized?" from the type picker's data.
3. **A "New item" page, at its own address under the parent.** It shows the parent's Total and Remaining, then the child types from the parent's itemization list, using the picker step that "new expense" uses. After a type is chosen it shows the same form as "new expense". Save item creates the child with the parent's id. Cancel returns to the report.
4. **A new child starts with the parent's values.** The form opens with the parent's currency, exchange rate, business purpose, tax location and allocation filled in. Currency and exchange rate are shown and cannot be changed.
5. **Remaining updates while the amount is typed** on "New item", as the design shows.
6. **An "Itemized expenses" panel under an expanded parent row.** It replaces today's bare child rows. It shows the number of items, the parent total, the itemized total and the remaining amount, an Add item button, and the children grouped by day. Each child row opens the child, and has a status badge and a menu with Edit and Delete. A parent that can be itemized and has no children shows the panel with "0 items" and Add item.
7. **A child opens in the line item page.** The page finds the line among children as well as top-level lines. Back returns to the report with the parent expanded. Previous and next move between the children of the same parent.
8. **After a child is saved or deleted, the report is fetched again,** so the panel and the three amounts are right without a page reload. Delete uses the existing confirmation.
9. **The parent flag follows the customer setting** (AC-PERM-5). A new hook reads `usingConditionalHotelItemization`. Saving a line whose type has an itemization list sends the parent flag by that rule. This item is switched on only once the aggregator returns the setting (MER-74765). Before that the page cannot tell which companies made itemization optional. Where this rule should live is open question 12.
10. **Saving a parent never clears the parent flag while it has children.** The server deletes the children of a line saved with the flag off. A test pins this.
11. **Refused saves show a message.** 403, 409 and 410 from the aggregator each get their own text, and the report is fetched again.
12. **Screen context, accessibility and text** as listed under "Acceptance criteria".

**Pull request 2: nightly charges**

13. **A nightly form on "New item".** In the old website the "Recurring" tile in the itemization list opens it. The form has check-in, check-out, a room rate, up to three taxes, and the extra nightly charges the customer's form defines, such as parking. Check-in and check-out start from the parent's dates when it has them.
14. **The page works out the children.** Nights are check-out minus check-in. Lodging for one night is the rate plus its taxes, as one child. Every extra that is not zero is one child per night. Each child is dated check-in plus the night number. Less than one night shows the message in AC-19 and saves nothing.
15. **One group create saves them,** in batches of at most 100. Then the parent is read again. If some were not created, the page says how many and shows the ones that were.

**Pull request 3: parent changes reach the children**

16. **Saving a parent whose currency, exchange rate, tax location or allocation changed also updates its children,** with one group update after the parent's own save, then one read of the parent. If some children were not updated, the page says how many.

### Risks

1. **Foreign currency is the weakest part.** enterprise-web has no exchange rate field and looks no rate up. It sends a rate of 1 when the form has none. AC-16 and AC-17 mention the exchange rate, and how a foreign currency line gets its rate today is not known (open question 4).
2. **Wiping children by accident.** A parent saved with the parent flag off loses its children on the server. Item 10 guards it, and item 9 changes when the flag is sent, so both need tests on real data.
3. **The parent flag rule changes what people see.** After item 9, a company that requires itemization starts seeing HC01 on hotel bills created in the new website. That is parity, and it will look like a new error to people who have been using the new website without it.
4. **Two clients for line items.** New calls on the generated client and old ones on the hand-written one can drift apart in how they handle errors.
5. **Update dates.** After a group save every child's update date changes. A child page left open then saves with an old date. The existing single retry covers one such refusal.
6. **The nightly form is not designed.** Pull request 2 cannot start until it is.
7. **Selection.** Checking a parent selects its children today, and delete works on the selection. The panel must keep that, or a bulk delete will behave differently.
8. **The line limit.** A long stay can pass the customer's limit of lines per report. The app already counts children toward it (`src/shared/utils/lineItemLimit.ts:8-26`). The nightly form has to check before it saves.

## Alternatives considered

| Alternative | Why not |
| --- | --- |
| Rebuild the old website's shelf beside the form | The new design replaces it, and the shelf is the top complaint in the survey behind MER-90666 |
| A dialog for "New item" | The design shows a page. The child form is as long as a normal expense form |
| A separate page for viewing and editing a child | A child is a line item. The existing page already has the form, the warnings and the receipt |
| Save nightly children one at a time with the existing create | A ten-night stay with three charges is thirty calls, each recalculating the parent, and a failure in the middle is hard to explain |
| Ask the server for Total, Itemized and Remaining | No call returns them, and the report data already has the amounts |
| Move every line item call to the generated client first | Worth doing, and larger than this ticket |
| Leave the parent flag alone | A company that requires itemization would keep getting hotel bills with no HC01 from the new website |
| Have the aggregator set the parent flag when a line is created | It may be the better home, because the AI widget and other callers of the API would get the rule too. It is a backend change that no ticket holds, so it is open question 12 and not assumed here |

## Open questions

| # | Question | For | Surface | Blocking |
| --- | --- | --- | --- | --- |
| 1 | Keep the old rule that an expense can be saved with an amount remaining? The Confluence page says the save is blocked | Product | enterprise-web | AC-20 only |
| 2 | Is itemizing expense types other than hotel in scope? The old website allows any type with an itemization list, and the design shows car rental | Product | enterprise-web | No |
| 3 | The design lacks the nightly form, the empty panel, loading and failed states, and a report that cannot be edited | Design | enterprise-web | Pull request 2. The rest can be built from the words here |
| 4 | How does a line in a foreign currency get its exchange rates today, and which rates does the read return, so a child can copy them? | Engineering | enterprise-web, aggregator | The exchange rate part of AC-16 and AC-17 |
| 5 | Does reading one line item work for a child's id? No test covers it | Engineering | aggregator | Pull request 1. A quick check answers it |
| 6 | Should Add item be offered when nothing remains? The Confluence page says no | Product | enterprise-web | No |
| 7 | Do the values of `itemizationMosaic` at run time match the keys of the type lists? The code suggests yes and it has not been run | Engineering | enterprise-web, aggregator | Pull request 1. A quick check answers it |
| 8 | Should Edit, Duplicate and Delete on top-level rows also be hidden on a report that cannot be edited? Today no row action checks the status | Product and engineering | enterprise-web | No. It is wider than this ticket |
| 9 | The cover page also treats the status "Open" as editable. Does itemization? | Product | enterprise-web | No. This proposal says Draft and Returned |
| 10 | Can delegates acting for the owner itemize, and approvers not? | Product | enterprise-web | No |
| 11 | Which tile opens the nightly form in the new website? In the old one it is the tile named "Recurring" | Design and engineering | enterprise-web | Pull request 2 |
| 12 | Who marks a line as a parent when a company requires itemization: enterprise-web, as the old website's browser code does, or the aggregator, so that every caller of the API gets the rule? | Engineering | enterprise-web, aggregator | Item 9 only |

## Definition of done

All for enterprise-web.

- AC-1 to AC-24 pass. AC-4 is checked with children that were made from a folio in the old website.
- AC-PERM-1 to AC-PERM-6, AC-A11Y-1 to AC-A11Y-9 and AC-CTX-1 to AC-CTX-7 pass.
- On a report that is not Draft or Returned, no Itemize, Add item, or child Edit and Delete appears, and the AI widget is offered none of them.
- With the setting off, a new hotel expense shows HC01 until its children add up to it. With the setting on, it shows none until it has a child.
- A parent saved after its children exist still has them.
- A nightly stay that would pass the line limit is refused before anything is saved.
- A group save in which some children fail shows the count, shows the saved children, and leaves the page usable.
- Every new string is in `locales/messages.jsonc`, and every new component has a test id and an accessibility check, as `AGENTS.md` requires.
- New components use design tokens only, so they follow the white label theme and dark mode.
- `docs/architecture/page-awareness.md` is updated.
- Nothing that works today on the report table or the line item page is broken: open, edit, duplicate, delete, select, bulk delete.

## Suggested sequencing

1. **Pull request 1** can start when the contract is merged. It uses calls that exist today. Open questions 5 and 7 should be checked first, because each takes minutes and either can change the plan.
   - Item 9, the parent flag rule, is the exception. It waits for MER-74765 to return the setting and for the answer to open question 12. Shipped earlier, it would mark every expense that can be itemized as a parent, including for companies that made itemization optional.
2. **Pull request 2** waits for MER-74765 and for the nightly form in the design.
3. **Pull request 3** waits for MER-74765 and for the answer to open question 4.

MER-90666, MER-89780 and MER-75607 all build on pull request 1.
