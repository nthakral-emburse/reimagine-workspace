# Itemization

Refine of Epic [MER-90525](https://emburse.atlassian.net/browse/MER-90525), written 2026-11-26 with the `/refine` skill.

**Status: not approved yet.** Nothing has been created or changed in Jira and no contract pull request has been opened.

Read for this document: the Epic and its eight child tickets, the Confluence page, the Figma file, and the code at these commits.

| Repo | Commit read |
| --- | --- |
| `repos/reimagine/api-contracts` | `main` at `3d3c0b0`, release v2.8.0. The aggregator pins 2.7.1 |
| `repos/reimagine/enterprise-web-aggregator` | `main` at `1e4e34b` (1.133.0) |
| `repos/reimagine/enterprise-web` | `main` at `96344268` (1.102.0) |
| `repos/classic/apollo` (read only) | `master` at `3fd046a`, read through a subagent |
| mercury and the expense service (read only) | `master` as of 2026-11-12, findings carried over from `epic.md` section 2c |

**Re-checked on 2026-12-01, before the contract.** Only what the contract depends on was read again. Of classic, only the customer service was read, for open question 8.

| Repo | Commit re-checked | What changed since the first read |
| --- | --- | --- |
| `repos/reimagine/api-contracts` | `main` at `4f4c9e4`, release v2.11.0 | One line item can now be updated with a JSON Patch, and path parameters are shared. See "Each repo today" |
| `repos/reimagine/enterprise-web-aggregator` | `main` at `57c8089` (1.137.0) | It now pins contract 2.11.0. Nothing was added for itemization |
| `repos/reimagine/enterprise-web` | `main` at `9d090b4d` (1.104.0) | It still pins contract 2.6.0. Nothing was added for itemization |
| `customer` (the customer service, read only) | `master` at `4a33455`, read through a subagent from a clone outside `repos/` | First read. It answers open question 8 |

## Glossary

| Word | Meaning |
| --- | --- |
| **classic** | The current product UI (mercury). |
| **reimagine** | The new UI (enterprise-web). |
| **aggregator** | enterprise-web-aggregator, the backend that reimagine talks to. |
| **Apollo** | Classic's backend. The aggregator calls it. This Epic does not change it. |
| **expense service** | The service behind Apollo that stores line items and runs the policy rules. |
| **parent / child** | An itemized expense is one parent line item plus child line items. There is never more than one level. |
| **itemize** | Split a parent into children. |
| **nightly charges** | One rate entered once creates one child per night. Classic calls this "Recurring". |
| **folio** | The hotel's own itemized bill. "Folio lines" are its rows as they arrive on a card or receipt transaction. |
| **group save** | One call that creates or updates several children of one parent. |
| **warning / violation** | Two levels of policy result. A warning can be answered with an explanation. A violation cannot. |
| **HC01** | The violation "Amount of expense needs to be fully itemized." |
| **apply to all** | Use one warning explanation for every sibling child that has the same warning. |

## Plain summary

Today, in reimagine, people can see an expense that has been split into smaller items, but they cannot split one or change the items. This work lets them split an expense such as a hotel bill into room nights, taxes and extras: by adding items one at a time, by entering a nightly rate once, or by using the items that arrive with the hotel bill. The report shows the items under the expense, with the total, the amount already split and the amount left, and each item can be opened, changed or removed. When the same warning appears on several items, one explanation can be applied to all of them. Afterwards nobody has to go back to classic to finish a hotel expense.

## Epic

- **Key:** [MER-90525](https://emburse.atlassian.net/browse/MER-90525), under MER-86460
- **Title:** Re-Imagined Experience Expense In Motion - Post Phase 0 - Itemization
- **Goal:** people can itemize an expense in reimagine, manually, by night or from a folio, without returning to classic.

## Existing designs

### Confluence

[Hotel Folio Itemization](https://emburse.atlassian.net/wiki/spaces/PR/pages/4467032117/Hotel+Folio+Itemization). It describes classic and is not the spec. Its "API Dependencies" table names the three Apollo calls this work wraps: `POST` and `PUT /apollo/expenseReports/:id/lineItemGroup?skipAddInfo=true&parentLineItemId=:itemId`, and `DELETE /apollo/expenseReports/:id/lineItems/:childId`.

Where the code disagrees with the page:

| The page says | The code says |
| --- | --- |
| DONE is disabled until Remaining is 0, and an unbalanced save is blocked | Classic saves with a remainder and the expense service raises HC01 (`mercury/js/apps/expense/sections/report/mediators/expense_add_lineitem_shelf_mediator.js:85-98`; `expense/expense-persistence/.../ExpenseReportServiceImpl.java:2712-2721`) |
| AI folio is gated by the flag `mer_71808_emburse_sparkle_folio_itemization_1` | Classic's feature management has a customer setting `EnableGenAiFolio` (`mercury/js/products/admin/configuration/feature_management/feature_management_config.js:2512-2533`) |
| Tiles are LODGING, TAX, MEALS, PARKING, PERSONAL, RECURRING | The page itself notes these are examples. The tiles come from the parent type's `itemizationMosaic` (`mercury/js/common/mosaics/mosaics_api.js:400-401`) |

### Figma

[T&E Front-End Epic, page "Itemization"](https://www.figma.com/design/O2eRGOwGZkI1cJprkyShOl/T-E---Front-End-Epic?node-id=4952-9122&p=f&m=dev). The page has two sections: an older one named "Itemization" and a newer one named "🟡 Itemization - Needs review". **The newer section is not signed off.**

Screens in the newer section:

| Screen | What it shows |
| --- | --- |
| Report page, parent row expanded ("Itemization-Completed") | An "Itemized expenses" panel under the parent row: "Add item" and "Compare" buttons, "5 items", Hotel total, Itemized total, Remaining (red when not zero), child rows grouped by day, a checkbox and a row menu on each child |
| Report page, folio variant ("Itemization-Folio data") | The same panel with the merchant and stay dates, and a read-only "Folio data" list (name, category, amount) |
| New item, step 1 ("Itemization-In-page") | A page titled "New item" with Total and Remaining, a grid of child expense types, Cancel and a disabled "Save item" |
| New item, step 2 ("Itemization-In-page") | The child form: the type in the title with a switcher, Date, Spent with currency, read-only Pay Me, type fields, Business Purpose, Description, Cancel and "Save item". Remaining updates as the amount is typed |
| Compare ("Compare") | A dialog "Compare items – {merchant}": the receipt on the left (language, View original, Scan ID, rotate, zoom), the child list on the right with an "Itemize" button, totals on top, and a row menu with Edit, Duplicate and Delete |
| Processing ("Itemization-Progress-folio") | A banner "Receipt is being analyzed" and the parent row shimmering |

The older section also shows a "Receipt itemized" notice with a "Review expense" link, and a line item page with Save and Itemize side by side. MER-90666 asks for that pair of competing actions to go.

States the design does **not** show. Each one is an open question for design (see Open questions):

- The nightly charges form. Nothing in either section shows it.
- An empty panel (a parent with no children yet), loading, and a failed save.
- A warning on a child with the "apply to all" choice.
- A report that is not Draft or Returned.
- The button label is "Add item" on the report panel and "Itemize" in the Compare dialog for the same action.

The tiles in the design are car rental types, so the design does not treat itemization as hotel-only.

## Tickets already open

The Epic has eight children. All are status New except MER-91638.

| Ticket | Title | What it covers |
| --- | --- | --- |
| [MER-91638](https://emburse.atlassian.net/browse/MER-91638) | Technical Design for Itemization | In Development. Contracts, backend and frontend tickets updated with technical details, permissions and screen context. This document is its output. Blocks five of the others |
| [MER-74765](https://emburse.atlassian.net/browse/MER-74765) | Implement Itemized Line Item Creation | Backend. A new aggregator API that covers Apollo's `lineItemGroup` |
| [MER-76905](https://emburse.atlassian.net/browse/MER-76905) | Add POST /expenseReports/{headerID}/lineItemGroup API for EWA | Backend. The same endpoint as MER-74765. Cloned from MER-76796, has no links |
| [MER-89815](https://emburse.atlassian.net/browse/MER-89815) | [BE] Sibling child LineItem update | Backend. "Implement Update LineItemGroup endpoint in EWA", so one explanation can update sibling children. Has an assignee. Not linked to MER-91638 |
| [MER-76607](https://emburse.atlassian.net/browse/MER-76607) | Hotel Manual Itemization | Frontend. Itemize manually, nightly charges, optional hotel itemization, adding to folio-made children |
| [MER-75607](https://emburse.atlassian.net/browse/MER-75607) | Hotel Folio Itemization | Children made from folio lines; edit and delete them |
| [MER-89780](https://emburse.atlassian.net/browse/MER-89780) | Apply warning explanations in bulk to itemized hotel lines | Frontend. Eight acceptance criteria for "apply to all" |
| [MER-90666](https://emburse.atlassian.net/browse/MER-90666) | Hotel itemization UX improvements | Design-led. Clear actions and status, the overview with receipt, add a missing item, duplicate |

Related tickets outside the Epic:

- MER-76904 (PATCH `lineItemGroup` for the aggregator): Closed, and built. It is today's bulk edit.
- MER-76906 (PUT `lineItemGroup` for the aggregator): Closed, but the endpoint is not on aggregator `main`.
- MER-76795, MER-76796, MER-76797: the same three endpoints under MER-76758, the Apollo replacement Epic. That is Phase 2 and not part of this Epic.
- MER-75651 (compliance warnings on save): Deployment Blocked. MER-89780 builds on it.
- Open bugs on Apollo's group save: MER-66553 (error when adding a bulk compliance response) and MER-63829 (failures when saving many items). See Risks.
- MER-83688 asks for `parentId` on the line item read. It is an old test ticket and was never built. The contract below includes that field.

## Classic architecture

How itemization worked before enterprise-web and the aggregator existed: the mercury browser app, Apollo, and the services behind Apollo. Classic customers still run on this. The aggregator is a layer in front of it, so everything here still happens underneath reimagine.

This section carries no file citations. Each statement is backed by a cited line under "Classic" in "Each repo today" below, or in `epic.md` section 2c for the rules in mercury. All of it was read through a subagent.

### 1. The systems and how they connect

```
mercury (browser app)
   |    Served by Apollo. The page arrives with the customer settings inside it.
   |    Every call it makes goes to /apollo/...
   v
Apollo
   |    Takes one of two save paths for each call. A setting picks the path.
   |
   +--> expense service         the newer path: one REST call per line item
   |        |
   |        +--> rules regulator    runs the customer's policy rules
   |        +--> database           one row per line item; a child row holds its parent's id
   |
   +--> Blaze                   the older path. Its code is not in the workspace
   |
   +--> transaction service     card and receipt transactions, with folio lines
```

| System | What it is | What it does for itemization |
| --- | --- | --- |
| **mercury** | The classic browser app | Draws the itemize shelf and the forms. Builds every child in the browser and decides what it takes from the parent. Holds most of the itemization rules (part 4). |
| **Apollo** | Classic's backend. It serves mercury and answers every `/apollo/...` call | Receives every save. On a group create it checks the report owner, the report status and the line limit. It splits a group save into one call per child, then updates the parent. It attaches folio lines to a hotel transaction. |
| **expense service** | The service that owns reports and line items. Apollo also carries its data and storage code as libraries | Stores each line. Checks the report status and a stale update date on each child. Recalculates the parent when a child is saved. Raises HC01. Deletes children with their parent. Runs the submit checks. |
| **rules regulator** | The policy engine the expense service calls | Returns the warnings and violations for a line on every save. |
| **Blaze** | An older backend that Apollo can save through instead of the expense service | The same saves, by the older path. Not read. |
| **transaction service** | Holds card and receipt transactions | Returns the hotel transaction. Its folio lines reach mercury as the transaction's `children`. |

### 2. What happens on each action

The steps describe the newer path, where Apollo calls the expense service. Where the older path differs, it says so.

**Add one child**

1. The user opens a line whose expense type can be itemized and chooses Itemize. mercury opens the itemize shelf with the child types that the type's itemization list allows.
2. The user picks a child type. mercury builds the child in the browser and fills it from the parent: business purpose, currency, exchange rates, date, tax location, allocations, receipt flag and more. Merchant is not copied.
3. On save, mercury sends that one child: `POST /apollo/expenseReports/{id}/lineItems?parentLineItemId=`. An existing child is saved with `PUT /apollo/expenseReports/{id}/lineItems/{lineItemId}`.
4. Apollo passes it to the expense service. The expense service stores the child, marks the parent as a parent, recalculates the parent's reimbursable amounts from its children, and runs HC01 on the parent.
5. mercury shows the remaining amount. While something remains, the shelf opens again for the next child.

**Nightly charges ("Recurring")**

1. The "Recurring" tile on the shelf opens the nightly form: check-in, check-out, a room rate, up to three taxes, and the extras the customer's form defines, such as parking or internet.
2. mercury counts the nights as check-out minus check-in. Less than one night is refused with a message.
3. mercury builds one child per night for lodging (the rate plus its taxes), and one child per night for each extra that is not zero. Each is dated check-in plus the night number. Amounts are entered per night and never split from a total.
4. mercury saves the children together. The exact call the nightly form makes was not read, and a flag changes this save flow. The group create below is the call classic has for this.

**What Apollo does with a group create** (`POST /apollo/expenseReports/{id}/lineItemGroup?parentLineItemId=`)

1. Checks that the acting person owns the report (401 if not), that the report is not deleted (410) or submitted (409), and that the customer's line limit is not passed (400).
2. Numbers the children under the parent.
3. Sends each child to the expense service as its own create, up to ten at a time. It never calls the expense service's own group endpoint.
4. Saves the policy results for each child.
5. Updates the parent: its policy results, its amounts, and an integrity check on the parent and on each child.
6. Answers 200 with the children. The answer has no new update date for the parent.

On the older path the children are saved through Blaze, and a child that fails is skipped without a word.

**Folio**

1. A hotel transaction arrives from a card feed, from an emailed or photographed receipt, or as a card charge merged with a folio.
2. When a flag is on, Apollo attaches the folio lines to the transaction as `children` and fills in each line's expense type name. A line with no mapped expense type gets no type name.
3. The user adds the transaction to a report as a hotel expense.
4. On the parent's first save, mercury builds one child per folio line in the browser and saves them with one group create. Each child keeps its own expense type, transaction and vendor.
5. After that the user edits, deletes or adds children as in the flows above.

**Change the parent**

1. The user changes the parent's currency, exchange rate, allocations, tax location, receipt or a similar field.
2. mercury copies the change onto every child in the browser. If the converted child amounts no longer add up to the converted parent amount, the largest child absorbs the difference.
3. mercury saves the children with the group update, `PUT /apollo/expenseReports/{id}/lineItemGroup?parentLineItemId=`.
4. Apollo sends each child to the expense service as its own full update, up to fifteen at a time. Each child is replaced whole: its allocations, UDAs and policy results are deleted and written again, and the policy rules run again.
5. A child sent with a stale update date is refused with 409. mercury keeps its update dates in step after every save to avoid that.

**Explain a warning and apply it to all**

1. The user answers a warning on one child.
2. If the customer setting `enableBulkRespondChildCompliance` is on, mercury offers to use the same answer on the sibling children that are Draft or Returned and have a warning from the same policy. The user confirms in a dialog.
3. After the current line saves, mercury sends every such sibling in full with the group update.
4. The policy rules run again on each sibling, and the explanation is stored with the policy result.

**Delete**

- mercury calls `DELETE /apollo/expenseReports/{id}/lineItems/{lineItemId}`. It is allowed only while the report is Draft or Returned.
- Deleting a child recalculates the parent and returns the parent's new update date.
- Deleting a parent deletes all of its children.

**Submit**

- Apollo passes the submit to the expense service.
- It refuses when a top-level line is in Violation or not validated, or when the parent and child totals differ by more than 0.01.
- HC01 is not checked by name. An unbalanced parent is stopped because it is in Violation and because the totals differ.
- The answer is still HTTP 200. The reason is in the policy results inside it.

### 3. How an itemized expense is stored

- Every line item is one row. A child row holds its parent's id. There is never more than one level.
- The parent is flagged as a parent. The expense service sets the flag when the first child is saved.
- Apollo gives each child its line number and its position under the parent.
- The parent's reimbursable amounts are the sum of its children. The expense service recalculates them when a child is saved or deleted.
- HC01 is stored as a violation on the parent.
- Every line has an update date, and an update with an older date is refused. Recalculating the parent's amounts does not change the parent's update date.
- A receipt uploaded on a child is attached to the parent.
- Saving a line with the parent flag off deletes its children.

### 4. Where each rule runs

| Rule | Runs in |
| --- | --- |
| Which types can be itemized, and which child types are offered | Browser |
| A child starts with the parent's values | Browser |
| Currency and exchange rate are locked on a child | Browser |
| Parent changes are pushed to the children | Browser |
| Nightly charges: one child per night for each charge | Browser |
| Children are made from folio lines on the parent's first save | Browser |
| Currency rounding fix: the largest child absorbs the difference | Browser |
| Remaining is the parent amount minus the children | Browser |
| When Itemize is offered (report status, never on a child) | Browser |
| "Apply to all" and its setting | Browser only |
| Hotel itemization is optional for the customer | Browser and expense service |
| The acting person owns the report | Apollo, on the group create only |
| The report is not deleted or submitted | Apollo on the group create, expense service on each child |
| The customer's line limit | Apollo, on the group create |
| A stale update date is refused | Expense service, on each child update |
| HC01: a parent must be fully itemized | Expense service, on every save |
| Parent amounts recalculated from the children | Expense service |
| Deleting a parent deletes its children. Delete only in Draft or Returned | Expense service |
| Submit refused when parent and children do not balance | Expense service |
| The parent's type can be itemized | Nobody on the server |
| The child amounts add up before saving | Nobody. HC01 reports it afterwards |

### 5. Settings and flags

| Name | Kind | Checked in | Effect |
| --- | --- | --- | --- |
| `usingConditionalHotelItemization` | Customer setting | Browser and server | Hotel itemization becomes optional. A hotel line is a parent only once it has a child. |
| `enableBulkRespondChildCompliance` | Customer setting | Browser only | Shows "apply to all" for warning explanations. |
| `EnableGenAiFolio`, `EnableHotelFolioConsolidation` | Customer settings | Admin screen only, as far as was read | AI folio. No server code for it was found in Apollo or the expense service. |
| `MercuryCallingExpenseToSaveLine`, and one each for delete and submit | Apollo setting | Apollo | Picks the newer path (expense service) or the older path (Blaze). Off by default. |
| `hg.expense.mer-19746-add-children-to-transaction` | Feature flag | Apollo | Attaches folio lines to a transaction. |
| `assignExpenseTypes.readHotelFolio`, `editHotelFolio` | Admin permissions | Admin screen | Who can map folio categories to expense types. |

mercury does not fetch the customer settings. Apollo writes them into the page it serves.

### 6. Weak points of this design

- **Most rules live in the browser.** Any client other than mercury has to rebuild them, and reimagine is such a client.
- **A group save is not all-or-nothing.** Nothing is rolled back. Depending on a flag, a failed child is dropped and the call still answers 200, or the whole call fails with earlier children already saved.
- **There are two save paths** and they differ in limits and in how errors surface.
- **Some errors answer HTTP 200** with the messages inside, so a caller cannot trust the status alone.
- **A group save returns no update date for the parent,** so the caller has to keep parent and child update dates in step by itself.
- **The group update has no owner check in Apollo,** and an empty list makes it hang for 60 seconds.

**Could not determine**

- Which of the two save paths production customers run.
- What the older path (Blaze) checks. Its code is not in the workspace.
- The exact call the nightly form makes.
- Where folio categories are turned into expense types, and where AI folio itemization runs.

What reimagine has of this today is in the next section. What this Epic adds on top is under "The contract".

## Reimagine architecture today

What enterprise-web and the aggregator do for itemization today, before this Epic changes anything. This section carries no file citations. Each statement is backed by a cited line in "Each repo today" below.

### 1. The systems and how they connect

```
enterprise-web (browser)
   |    For reports and line items it calls only the aggregator,
   |    under /dispatch/v1/ent-web-api
   v
aggregator
   |
   +--> Apollo                report read, and create, read and delete of a line,
   |                          bulk edit, submit
   |
   +--> expense service       update of one line
   |
   +--> customer-service      customer settings
   |
   +--> transaction service   card and receipt transactions
```

| System | What it does for itemization today |
| --- | --- |
| **enterprise-web** | Shows children under their parent, and Total and Remaining on the parent. Its two Itemize buttons do nothing, a child cannot be opened, and there is no itemize page. |
| **aggregator** | Passes a single create, read and delete to Apollo, and a single update straight to the expense service. It has no call for several children, returns no itemization setting, and drops folio lines. It has no itemization rule of its own. |
| **api-contracts** | The agreed shape of every aggregator call. It has the parent fields on single saves, and nothing for several children, itemization settings or folio lines. |
| **Apollo and the services** | Unchanged from "Classic architecture". The aggregator is one more caller. |

### 2. The path of each action today

| Action | enterprise-web calls | The aggregator calls | Status |
| --- | --- | --- | --- |
| Open a report and see parents with their children | `GET /v1/expense-reports/{headerId}` | Apollo `GET /apollo/expenseReports/{headerId}` | **Works.** Children come back nested in the parent |
| Add one child | `POST /v1/expense-reports/{headerId}/line-items` with `parentId` | Apollo `POST /apollo/expenseReports/{headerId}/lineItems` | **The API works, no screen uses it.** Nothing in enterprise-web sets `parentId` |
| Update one child | `PUT /v1/expense-reports/{headerId}/line-items/{lineItemId}` | Expense service `PUT /v1/expense-report-line-items/{lineItemId}`, not Apollo | **The API works, no screen uses it.** A child row cannot be opened |
| Nightly charges | Nothing | Nothing | **Not built** |
| Children from folio lines | Nothing | The transaction lookup reads only merge children | **Not built.** Folio lines are dropped |
| Change the parent and carry it to the children | The single `PUT` for the parent only | Expense service | **Not built** for the children. Bulk edit sets shared fields on chosen lines and cannot carry a value per child |
| Explain a warning | The single `PUT`, with the whole line | Expense service | **Works** for one line. "Apply to all" is **not built** |
| Delete a line | `DELETE …/line-items/{lineItemId}`, or the bulk delete | Apollo `DELETE`, once per line | **Works** |
| Read the customer settings | `GET /v1/customers/preferences` | customer-service | **Works**, but none of its eleven fields is about itemization |
| Submit the report | The report submit | Apollo `POST /apollo/expenseReports/{headerId}/submit` | **Works.** Expected to refuse an unbalanced parent as in classic |

Not tested: deleting a child row, and submit with an unbalanced parent. Both are read from the code.

### 3. Which classic rules reimagine has today

| Rule from "Classic architecture", part 4 | Reimagine today |
| --- | --- |
| Which types can be itemized, and which child types are offered | Not built. The data is loaded with the mosaics and nothing uses it |
| A child starts with the parent's values | Not built |
| Currency and exchange rate are locked on a child | Not built |
| Parent changes are pushed to the children | Not built |
| Nightly charges: one child per night for each charge | Not built |
| Children are made from folio lines on the parent's first save | Not built |
| Currency rounding fix | Not built |
| Remaining is the parent amount minus the children | Built in enterprise-web, on the line item page |
| When Itemize is offered (report status, never on a child) | Not built. Report status is not checked before any line item action |
| "Apply to all" and its setting | Not built |
| Hotel itemization is optional for the customer | The server part applies already. The browser part is not built |
| The acting person owns the report, the report status, the line limit (group create) | Nothing calls the group create yet |
| A stale update date is refused | Applies already, on the single update |
| HC01: a parent must be fully itemized | Applies already |
| Parent amounts recalculated from the children | Applies already |
| Deleting a parent deletes its children. Delete only in Draft or Returned | Applies already |
| Submit refused when parent and children do not balance | Applies already |

"Applies already" means the rule runs on a server the aggregator calls. It is read from the code and not tested in a deployed environment.

### 4. What is missing

- **A call that creates several children and one that updates several children.** Contract changes 1 and 2, story T2.
- **The itemization settings, and `parentId` on the read.** Contract changes 3 and 4, story T2.
- **Every itemize screen:** choosing a child type, the child form, nightly charges, the child list with totals, opening a child. Stories T3 and T6.
- **The browser rules from part 3.** Stories T3 and T5. Where the currency rounding fix runs is open question 7.
- **Folio lines through the aggregator.** Story T4, which waits on open question 1.

## Each repo today

### `api-contracts`

Paths are under `repos/reimagine/api-contracts/`.

- **Single saves already carry the parent fields.** Create and update take `isParent`, `parentId` and `numberOfDays` (`contracts/web-aggregator/expense-reports.yaml:3220-3231`; update request at `:4006`).
- **Reads return children one level deep** as `childLineItems` (`expense-reports.yaml:3066-3070`). The read has `isParent` but no `parentId`.
- **A save reports policy results for the parent and the children** as `parentComplianceItems` and `childComplianceItems` (`expense-reports.yaml:4229-4273`).
- **Explanations travel only on the single update**, as `complianceItems: [{policyId, response}]` (`expense-reports.yaml:4348-4360`).
- **Two bulk shapes exist.** Bulk edit returns `{updatedLineItemIds, failedLineItemIds}` (`expense-reports.yaml:1418-1514`, `:3429-3448`). Bulk delete returns 204, or 207 with `{data.results[], meta}` (`:1103-1185`, `:4274-4293`).
- **Customer preferences** returns eleven fields, none about itemization (`contracts/web-aggregator/customers.yaml:20-112`).
- **A mosaic tile has `itemizationMosaic`**, a string with no description (`contracts/web-aggregator/forms.yaml:730-731`).
- **An eWallet transaction has no folio lines**, only `subTransactions` for merges (`contracts/web-aggregator/ewallet.yaml:1062-1133`).
- **Every operation declares `x-permissions` and `x-product-flags`** (`CONTRIBUTING.md:10-48`). Line item operations use `[]` and `{allOf: [useExpense]}` (`expense-reports.yaml:1001-1003`).
- **Re-checked at v2.11.0 on 2026-12-01.** The line numbers above are from v2.8.0. `expense-reports.yaml` has grown by about 650 lines since, so they have moved. The parent fields are now at `:3491-3495` (create request), `:4371-4375` (update request) and `:3299,3337` (read).
- **One line item can now be updated with a JSON Patch.** `PATCH /v1/expense-reports/{headerId}/line-items/{lineItemId}`, operation `patchLineItem`, was added in v2.10.0 (`expense-reports.yaml:1738`). The aggregator loads the line, applies the operations and saves it through the same save as the PUT. It rejects a change to `isParent`, `childLineItems` or `complianceItems` (`:1785`), and it does not cover explanations for warnings (`:1786`). The PUT is still there and is not marked deprecated (`:1603`).
- **Path parameters are now shared.** `HeaderId` and `LineItemId` are defined once (`expense-reports.yaml:3115,3126`) and the newest operations point to them. Older operations still write them out.
- **Unchanged since v2.8.0:** `customers.yaml` and `forms.yaml`. No operation creates or updates children.
- **Missing:** a way to create or update several children in one call, itemization settings, folio lines.

### `enterprise-web-aggregator` (aggregator)

Paths are under `repos/reimagine/enterprise-web-aggregator/src/main/java/com/emburse/enterprise/ewa/` unless they start with `docs/`, `gradle/` or `src/`.

- **A report, a single line, a delete and a submit all go to Apollo.** `GET /v1/expense-reports/{headerId}` reads Apollo's report (`expense/controller/ExpenseReportController.java:371`; `expense/ApolloExpenseClient.java:950-959`). The single read, the single delete and submit call Apollo too (`expense/ApolloExpenseClient.java:526-533,847-856,651-658`).
- **Create passes the parent fields to Apollo** after a pattern check. Nothing checks that the parent exists (`expense/controller/ExpenseReportController.java:1880,1938-1945`; `expense/LineItemCreateMapper.java:154-155`; `expense/ApolloExpenseClient.java:486-488`).
- **Update goes straight to the expense service**, after an owner check and a form check that can answer 422 (`expense/LineItemUpdateService.java:80-88,114-133`; `expense/client/ExpenseLineItemClient.java:56,65,132-134`). It fills in simple fields the request left out from the stored line (`expense/LineItemUpdateMapper.java:225-252`).
- **Bulk edit is the only call to Apollo's `lineItemGroup`.** It is a PATCH with ids and shared fields, has no item limit and no service class, and always answers 200 (`expense/controller/LineItemBulkEditController.java:113-148`; `expense/ApolloExpenseClient.java:196-219,970-985`).
- **Bulk delete defines the 207 body** and accepts 1 to 100 ids (`expense/LineItemBulkDeleteResponse.java:15-51`; `expense/controller/ExpenseReportController.java:2047-2064`).
- **Apollo can answer 2xx with an error inside.** The aggregator already handles that for deletes (`expense/ApolloExpenseClient.java:137-154,883-930`).
- **Preferences are served from generated code** (`expense/controller/CustomerPreferencesController.java:21-35`; `expense/service/CustomerPreferencesService.java:28-39`). `usingConditionalHotelItemization` is read from customer-service and never used (`expense/dto/CustomerExpensePreferences.java:23`). `enableBulkRespondChildCompliance` and `EnableGenAiFolio` appear nowhere.
- **Folio lines are dropped.** The transaction lookup reads only merge children (`transactionservice/dto/ExpenseTransactionLookup.java:19-26`), although the recorded answer from the transaction service has `children`, `parent` and `updateFolioParent` (`src/test/resources/fixtures/expense-transaction-lookup.json:50,72,93`).
- **Explanations are saved only by saving the whole line.** The expense service rebuilds every policy result on each save and copies the explanation across by `policyId` (`expense/LineItemUpdateRequest.java:263-268`).
- **The acting person** is the delegate target if there is one, otherwise the user. It goes to Apollo as `person-id` (`apollo/ApolloClientSupport.java:102-120`).
- **Line item controllers ask for no permission key**, only the Expense product (`expense/controller/ExpenseReportController.java:98`).
- **`itemizationMosaic` points at another mosaic.** The aggregator rewrites it to the same keys as the mosaic map, so it can be looked up there (`expense/service/MosaicKeyNormalizer.java:22-24,110-118`).
- **Standards:** generated code first, collections return `{data, meta}`, owner check before acting, controllers go through services (`docs/standards/api-design.md:77-78,126-128,147-149,160-162`). There is no rule for partial success.
- **Contract pin:** 2.11.0 at 1.137.0 (`gradle/libs.versions.toml:20`). It was 2.7.1 at the first read.
- **Re-checked at `57c8089` on 2026-12-01.** `patchLineItem` is in the contract but is not built yet: the only JSON Patch route is the one for a report (`expense/controller/ExpenseReportController.java:692-696`). Nothing was added for children or for the two settings. Of the files cited above, only `ExpenseReportController.java` changed (12 lines, for the report status), so its line numbers may be off by a few.

### `enterprise-web` (reimagine)

Paths are under `repos/reimagine/enterprise-web/`. `F/` stands for `src/features/expenses/`.

- **Report and line item calls go to the aggregator**, under the prefix `/dispatch/v1/ent-web-api`, which the dispatcher maps to the aggregator's `/v1` (`src/shared/utils/routes.ts:298-304,501,639,660`).
- **The report table shows children but does nothing with them.** Parent rows expand and children are grouped by day. A child row has a checkbox, no click and no menu (`F/pages/ExpenseReportDetail/components/LineItemsTable/LineItemsTable.tsx:313-339,396-459`). A child has no page of its own (`F/pages/ExpenseReportDetail/components/LineItemsTable/hooks/useLineItemNavigation.ts:22-23`).
- **"Itemize" in the row menu is a placeholder** (`F/pages/ExpenseReportDetail/components/LineItemsTable/components/LineItemRowActions/LineItemRowActions.tsx:60,103-112`).
- **The line item page shows Total, Remaining and an Itemize button that does nothing** (`F/pages/LineItemDetail/components/LineItemHeader/LineItemHeader.tsx:286-293`). The totals are worked out in `F/pages/LineItemDetail/utils/apiToLineItem.ts:131-143`.
- **There is no itemize route** (`src/app/App.tsx:161-187`).
- **The type picker can show any mosaic.** It takes a mosaic id (`F/pages/CreateLineItem/components/CreateLineItemMosaicStep/CreateLineItemMosaicStep.tsx:12-15`) and looks it up in the mosaics already loaded (`F/hooks/useActiveMosaicTree.ts:27-51`). So the child type list needs no new API.
- **Line item saves use a hand-written client** (`src/shared/api/v1/generated/line-items/line-items.ts:157-243,267-333`). The client generated from the contract is in `src/shared/api/v1/generated/contract/` and is not used for line items yet. The contract pin is 2.6.0 (`package.json:141`).
- **A customer setting is read through one small hook per setting** (`src/shared/hooks/useShowSubmitConfirmation.ts:9-33`).
- **Explanations:** the explanation box has a slot for an extra control (`F/components/Compliance/ComplianceWarningResponse/ComplianceWarningResponse.tsx:33,45-46`). The explanation is saved inside the full line save (`F/pages/LineItemDetail/utils/buildLineItemUpdateRequest.ts:334-344,489`).
- **Receipt viewer:** `ReceiptBinder` already sits beside a form, with zoom, rotate and Scan ID (`F/components/ReceiptBinder/ReceiptBinder.tsx:28-37`). Language and "View original" are a separate component (`F/components/ReceiptTranslateControls/ReceiptTranslateControls.tsx:19-28`). The viewer has never been placed in a dialog.
- **No Duplicate action** exists for a line item, in the app or in the API.
- **Report status is not checked** before line item actions. The table has no status input, and Edit is offered whatever the status (`F/pages/LineItemDetail/components/LineItemDetailFormsPathShell/LineItemDetailFormsPathShell.tsx:418`).
- **Work that finishes later:** there is no polling. A websocket client has two listeners (`src/shared/services/eventApp/eventAppClient.ts:4-10,140`; `src/shared/hooks/useAutomergeNotifications.ts:34-44`), and a hook highlights a row (`F/pages/ExpenseReportDetail/components/LineItemsTable/hooks/useReportLineItemHighlight.ts:37-61`). No event exists for itemization.
- **AI widget:** the report table already sends children nested under their parent (`F/components/ExpenseReportRegistrars/ExpenseReportLineItemsViewContextRegistrar.tsx:63-70,89-94`). The line item page sends no child data (`F/components/ExpenseReportRegistrars/LineItemDetailContextRegistrar.tsx:257-264`).
- **Permissions:** two keys are registered (`src/shared/contexts/PermissionContext.tsx:32-37`). Keys are positive only (`docs/architecture/permissions.md:123`). There is no feature flag system (`docs/maintenance/tech-debt.md:291`).
- **Re-checked at `9d090b4d` (1.104.0) on 2026-12-01.** The contract pin is still 2.6.0 (`package.json:141`). None of the files cited above changed, apart from one line in `src/shared/api/v1/generated/line-items/line-items.zod.ts`.

### Classic: Apollo, mercury and the expense service (read only)

Read through a subagent. `ERC` stands for `repos/classic/apollo/cr-apollo/src/main/java/com/chromeriver/apollo/controller/ExpenseReportController.java`. `expense/` paths are in the expense service checkout. The browser rules (what children inherit, pushing parent changes down, the currency rounding fix, nightly charges) are in `epic.md` section 2c with their citations.

**How the pieces connect**

`A/` stands for `repos/classic/apollo/cr-apollo/src/main/java/com/chromeriver/apollo/`.

- **Apollo carries the expense service's client, data and storage code as libraries** (`repos/classic/apollo/gradle.properties:42-43`; `repos/classic/apollo/cr-apollo/build.gradle:774,778,828`). Whether the local expense checkout matches the version Apollo pins was not confirmed.
- **Two save paths.** The setting `MercuryCallingExpenseToSaveLine`, off by default, picks the path that calls the expense service or the older one (`ERC:3677-3686`). The older one saves through `blazeService.callBlaze(input, "/apollo/expense/expenseLineItem/save")` (`A/service/ExpenseReportLineItemManager.java:302`). Delete and submit have their own settings, `MercuryCallingExpenseToDeleteLineItem` and `MercuryCallingExpenseToSubmitHeader` (`ERC:1258-1313,2288-2336`).
- **A group create is one expense service call per child:** `POST /v1/expense-report-line-items/`, up to ten at a time, then `saveCompliance` for each child, then the parent's policy results, amounts and integrity checks (`ERC:3781-3867`; `expense/expense-client/src/main/java/com/chromeriver/expense/client/ExpenseClient.java:1131-1148`). Apollo sets each child's `lineNumber` and `lineNumber2` (`ERC:4179-4208`). The expense service has a group endpoint of its own and no Apollo code calls it (`ExpenseClient.java:1064-1078`).
- **A group update is one `PUT /v1/expense-report-line-items/{id}` per child,** up to fifteen at a time (`ERC:4272-4279`; `ExpenseClient.java:1217-1233`).
- **The older path skips a failed child without a word** (`ERC:4017-4039`).
- **Policy rules run through the rules regulator** on each save (`expense/expense-persistence/src/main/java/com/chromeriver/common/expense/service/implementation/ExpenseReportLineItemServiceImpl.java:1539-1546,2866-2875`).
- **A first child marks the parent** and recalculates its reimbursable amounts (`expense/expense-persistence/src/main/java/com/chromeriver/common/expense/ExpenseReportServiceImpl.java:10243-10249,3894-3944`). That update does not set the parent's update date (`expense/expense-persistence/src/main/java/com/chromeriver/common/expense/ExpenseReportDAOImpl.java:2695-2703`).
- **Deleting a child returns the parent's new update date** (`ExpenseReportLineItemServiceImpl.java:2001-2010`).
- **HC01 is stored as a violation on the parent** (`ExpenseReportServiceImpl.java:3069-3070,3157-3172`).
- **Submit goes to the expense service** at `/v1/expense-report-headers/{id}/submit`. It answers 200 with the policy results even when it refuses, and it does not look for HC01 by name (`ERC:2288-2336`; `expense/expense-rest/src/main/java/com/chromeriver/expense/rest/ExpenseReportHeaderController.java:336-397`).
- **Validation errors answer HTTP 200** with a message envelope (`A/controller/ApolloAbstractController.java:67-77`; `A/controller/GlobalController.java:93-110`).
- **Customer settings reach mercury inside the page.** Apollo writes `customerExpensePreferences` into the index page (`repos/classic/apollo/cr-mercury/src/main/java/com/chromeriver/mercury/controller/TemplateController.java:171-189,235`; `mercury/js/templates/spring/view/index.html:102`).
- **Folio lines are attached only when the flag `hg.expense.mer-19746-add-children-to-transaction` is on** (`A/controller/ExpenseTransactionController.java:406-417,467-471`). `folioChildren` is set only in the browser (`mercury/js/apps/expense/sections/report/add_expense/transactions/helpers/add_expense_transaction_lineitem_helper.js:199-221`).

**Group create** (`POST /expenseReports/{headerID}/lineItemGroup`, `ERC:3667-3689`)

- The acting person must own the report, otherwise 401 "Authentication failed." (`ERC:3667`; `repos/classic/apollo/cr-apollo/src/main/java/com/chromeriver/apollo/authorization/aspect/ExpenseAuthorizationAspect.java:53-56,96-127`).
- A deleted report answers 410 and a submitted one 409 (`ERC:3731-3735`). Over the customer's line limit answers 400 (`ERC:3753-3756`).
- **It is not all-or-nothing and never rolls back.** Depending on a flag, a child that fails is dropped without a word and the call still answers 200, or the whole call fails with earlier children already saved (`ERC:3793-3802,3921-3929`).
- Apollo does not check that the parent can be itemized or that the amounts add up. A mismatch comes back afterwards as HC01 on the parent.
- It answers 200 with the children. It returns no new update date for the parent (`ERC:3920,4504-4505`).
- There are two code paths behind the setting `MercuryCallingExpenseToSaveLine`, off by default (`ERC:3677-3686`). They differ in limits and in how errors surface.

**Group update** (`PUT`, `ERC:4221-4225`)

- No owner check and no report status check in Apollo. The expense service checks each child (`expense/expense-rest/src/main/java/com/chromeriver/expense/rest/ExpenseReportLineItemV1Controller.java:1793-1856`).
- It updates only the children listed, and replaces each one fully: allocations, UDAs and policy results are deleted and written again (`expense/expense-persistence/src/main/java/com/chromeriver/common/expense/service/implementation/ExpenseReportLineItemServiceImpl.java:2416-2460`).
- A stale `updateDate` answers 409 with the stored date (`ExpenseReportLineItemV1Controller.java:1842-1851`).
- An empty list makes the request hang for 60 seconds (`ERC:4260-4337,383`).

**Other rules**

- Saving a line with `isParent` false deletes its children (`ExpenseReportLineItemServiceImpl.java:1570,2185-2194`).
- Saving one child recalculates the parent and runs HC01 again (`expense/expense-persistence/src/main/java/com/chromeriver/common/expense/ExpenseReportServiceImpl.java:10243-10249,10307-10311`).
- Deleting a parent deletes its children. Delete is allowed only in Draft or Returned (`ExpenseReportLineItemServiceImpl.java:2037-2049,2102-2119`).
- **An unbalanced parent can be saved but not submitted.** Submit stops on violation SC04 when parent and child totals differ by more than 0.01, and on any line in Violation (`expense/expense-persistence/src/main/java/com/chromeriver/common/expense/service/implementation/IntegrityCheckServiceImpl.java:114-121`; `.../submit/ExpenseSubmitServiceImpl.java:259-297,368-381`).
- **"Apply to all" in classic is a group update** that sends every sibling in full. The policy rules run again on each one (`mercury/js/apps/expense/sections/report/lineitem/form/expense_lineitem_form_save_controller.js:1033-1054`; `ExpenseReportLineItemServiceImpl.java:1539-1546,2440-2443`).
- `enableBulkRespondChildCompliance` is checked only in the browser (`mercury/js/common/views/ComplianceView.js:1497`). `usingConditionalHotelItemization` is also enforced on the server (`ERC:836-839`; `ExpenseSubmitServiceImpl.java:247-254`).
- **Folio:** Apollo adds `children` to a transaction on `GET /expenseTransactions/{id}` when a flag is on (`repos/classic/apollo/cr-apollo/src/main/java/com/chromeriver/apollo/controller/ExpenseTransactionController.java:406-417,467-471`). A folio line with no mapped expense type gets no type name. No server code for AI folio was found in Apollo or the expense service.

**Customer service** (read on 2026-12-01)

Paths are in the `customer` repo, cited as the subagent reported them.

- **The expense preferences call returns the customer's whole settings row.** `GET /v1/customers/{customerId}/expense/preferences` returns the `CustomerExpensePreferences` record, which is one row of `tbl_CustomerExpenseData` (`customer-service/.../controller/CustomerController.java:253-273`; `CustomerDAOImpl.java:100-102`; `customer-domain/.../CustomerExpensePreferences.java:22-28`). This is the call the aggregator already makes.
- **`enableBulkRespondChildCompliance` is in that response.** It is a true or false value that can also be empty (`CustomerExpensePreferences.java:53`). An empty value is left out of the JSON, because the service drops nulls (`CustomerConfigWeb.java:33`; `CustomerObjectMapper.java:25,42`). So a customer who never set it gets no such key.
- **`usingConditionalHotelItemization` is always present**, as true or false (`CustomerExpensePreferences.java:34-35`).
- **The two AI folio settings are in the same response:** `enableGenAiFolio` (`CustomerExpensePreferences.java:90-91`) and `enableHotelFolioConsolidation` (`:96-97`).
- **Nothing else decides the value.** There is no feature flag, permission check or cache on this call (`CustomerController.java:253-273`; `CustomerServiceImpl.java:149-167`).
- **A customer with no settings row gets an error, not an empty answer.** The service throws, and the call answers 500 (`CustomerServiceImpl.java:157-158`; `CustomerGlobalController.java:60-67`).

**Could not determine**

- Which of Apollo's two save paths production customers run.
- The database column behind `enableBulkRespondChildCompliance`, and how many production customers have it empty. The `customer` repo has no table definitions. A database check would settle both.
- What a folio line looks like as the transaction service returns it, and where AI folio itemization runs.
- Whether a delegate's session makes the report owner the acting person. Only code comments say so.

## Parity or standard-setting

**Both.** The rules are parity: which types can be itemized, what children take from the parent, nightly charges, HC01, apply to all. The layout is standard-setting: MER-90666 exists because classic's itemize shelf confuses people, so the screens follow the new design and not classic.

## The contract

**Non-breaking.** Two new operations and three new optional response fields. Nothing existing changes shape.

| # | File in `contracts/web-aggregator/` | Change |
| --- | --- | --- |
| 1 | `expense-reports.yaml` | New `POST /v1/expense-reports/{headerId}/line-items/{lineItemId}/children`, operation `createChildLineItems` |
| 2 | `expense-reports.yaml` | New `PUT` on the same path, operation `updateChildLineItems` |
| 3 | `expense-reports.yaml` | New field `parentId` on `LineItemDetailResponse` |
| 4 | `customers.yaml` | New fields `usingConditionalHotelItemization` and `enableBulkRespondChildCompliance` on `CustomerPreferencesResponse` |
| 5 | `forms.yaml` | A description for `itemizationMosaic` (text only) |
| - | Folio | **Not written.** It waits on open question 1 |

In both new operations `{lineItemId}` is the parent. Both declare `x-permissions: []` and `x-product-flags: {allOf: [useExpense]}`, and take the same four headers as the other line item operations. Both use the shared `HeaderId` and `LineItemId` path parameters, as `patchLineItem` does.

One child at a time needs nothing new: the existing create with `parentId` already works.

### Permissions

`enterprise-web/docs/architecture/permissions.md` on `main` does not contain the test that sorts a rule into permission, customer setting, identity or feature flag. That text is only on the unmerged branch `chore/add-cursor-skills`. I applied it as written there: a permission key is for something that differs per user by role, and a customer setting is for something that differs per customer.

| New thing | Kind | Gate | Without it |
| --- | --- | --- | --- |
| Itemize, Add item, open, edit and delete a child (screens and actions) | No permission key | The report is Draft or Returned, and the parent's expense type has `itemizationMosaic` | The actions are hidden |
| `createChildLineItems`, `updateChildLineItems` (endpoints) | No permission key | The Expense product. The acting person owns the report. The report is Draft or Returned | 403 when not the owner, 409 when submitted, 410 when deleted |
| Hotel itemization is optional | Customer setting | `usingConditionalHotelItemization` on `GET /v1/customers/preferences`. The server enforces it too | When off, a hotel expense that is not fully itemized shows HC01 |
| Apply to all | Customer setting | `enableBulkRespondChildCompliance` on `GET /v1/customers/preferences`. Only the browser checks it in classic | The "apply to all" control is hidden |
| AI folio itemization | Not decided | Open question 1 | Not decided |

- **No new permission key.** Nothing here differs per user by role, and no key gates line item saves today.
- **No inverted flags.** Neither setting starts with `disable` or `hide`.
- **Delegates:** a delegate acting for the owner is the acting person, so they itemize like the owner. An approver is not the owner, so Apollo refuses the group create. Classic does not let approvers itemize either. Product should confirm (open question 10).
- **The backend checks for itself.** Hiding a button is not security. The aggregator checks ownership before acting, as the single update does today, and turns Apollo's 401 for "not the owner" into 403. A 401 from the aggregator means the sign-in is invalid and must not be used for this.

### A. Examples

**Create children: request**

```
POST /v1/expense-reports/002d6d4c-c531-474a-ba2d-aacc85812aeb/line-items/a5f3c1e0-9d42-4b77-8c10-2e6f9b0d3a51/children
```

```json
{
  "children": [
    {
      "expenseTypeName": "Hotel Room Rate",
      "transactionDate": "2026-08-24",
      "amountSpent": 150.00,
      "currencyCodeSpent": "USD",
      "businessPurpose": "Client workshop in Seattle",
      "isHavingReceipt": true,
      "allocations": [{ "allocationId": 48213, "percent": 100 }]
    },
    {
      "expenseTypeName": "Hotel Room Rate",
      "transactionDate": "2026-08-25",
      "amountSpent": 150.00,
      "currencyCodeSpent": "USD",
      "businessPurpose": "Client workshop in Seattle",
      "isHavingReceipt": true,
      "allocations": [{ "allocationId": 48213, "percent": 100 }]
    },
    {
      "expenseTypeName": "Hotel Parking",
      "transactionDate": "2026-08-24",
      "amountSpent": 25.00,
      "currencyCodeSpent": "USD",
      "businessPurpose": "Client workshop in Seattle",
      "isHavingReceipt": true,
      "allocations": [{ "allocationId": 48213, "percent": 100 }]
    }
  ]
}
```

**Create children: every child created (201)**

```json
{
  "data": {
    "results": [
      { "index": 0, "status": 201, "lineItemId": "7c1d2f0a-3b5e-4a61-9d27-5e8f1c4b6a90" },
      { "index": 1, "status": 201, "lineItemId": "1e9a4c7d-62f3-4b08-8a15-0d3c7f2e9b44" },
      { "index": 2, "status": 201, "lineItemId": "b84e6d12-9f0c-47a3-b6e1-3a2d5c8f7e10" }
    ]
  },
  "meta": { "requested": 3, "succeeded": 3, "failed": 0 }
}
```

**Create children: some were not created (207)**

```json
{
  "data": {
    "results": [
      { "index": 0, "status": 201, "lineItemId": "7c1d2f0a-3b5e-4a61-9d27-5e8f1c4b6a90" },
      { "index": 1, "status": 201, "lineItemId": "1e9a4c7d-62f3-4b08-8a15-0d3c7f2e9b44" },
      { "index": 2, "status": 502, "title": "Child line item was not created" }
    ]
  },
  "meta": { "requested": 3, "succeeded": 2, "failed": 1 }
}
```

**Update children: request.** This one applies an explanation to two siblings.

```
PUT /v1/expense-reports/002d6d4c-c531-474a-ba2d-aacc85812aeb/line-items/a5f3c1e0-9d42-4b77-8c10-2e6f9b0d3a51/children
```

```json
{
  "children": [
    {
      "lineItemId": "7c1d2f0a-3b5e-4a61-9d27-5e8f1c4b6a90",
      "updateDate": "2026-08-27 10:15:02:000",
      "lineNumber": 4,
      "lineNumber2": 1,
      "expenseTypeName": "Hotel Room Rate",
      "transactionDate": "2026-08-24",
      "amountSpent": 150.00,
      "currencyCodeSpent": "USD",
      "isHavingReceipt": true,
      "allocations": [{ "allocationId": 48213, "percent": 100 }],
      "complianceItems": [{ "policyId": "POL-4471", "response": "Conference hotel, rate approved by my manager" }]
    },
    {
      "lineItemId": "1e9a4c7d-62f3-4b08-8a15-0d3c7f2e9b44",
      "updateDate": "2026-08-27 10:15:02:000",
      "lineNumber": 4,
      "lineNumber2": 2,
      "expenseTypeName": "Hotel Room Rate",
      "transactionDate": "2026-08-25",
      "amountSpent": 150.00,
      "currencyCodeSpent": "USD",
      "isHavingReceipt": true,
      "allocations": [{ "allocationId": 48213, "percent": 100 }],
      "complianceItems": [{ "policyId": "POL-4471", "response": "Conference hotel, rate approved by my manager" }]
    }
  ]
}
```

**Update children: every child updated (200)**

```json
{
  "data": {
    "results": [
      { "index": 0, "status": 200, "lineItemId": "7c1d2f0a-3b5e-4a61-9d27-5e8f1c4b6a90" },
      { "index": 1, "status": 200, "lineItemId": "1e9a4c7d-62f3-4b08-8a15-0d3c7f2e9b44" }
    ]
  },
  "meta": { "requested": 2, "succeeded": 2, "failed": 0 }
}
```

**Update children: one child was changed by someone else (207)**

```json
{
  "data": {
    "results": [
      { "index": 0, "status": 200, "lineItemId": "7c1d2f0a-3b5e-4a61-9d27-5e8f1c4b6a90" },
      {
        "index": 1,
        "status": 409,
        "lineItemId": "1e9a4c7d-62f3-4b08-8a15-0d3c7f2e9b44",
        "title": "Conflict",
        "detail": "The line item changed since it was loaded.",
        "updateDate": "2026-08-27 10:19:11:000"
      }
    ]
  },
  "meta": { "requested": 2, "succeeded": 1, "failed": 1 }
}
```

**Empty result:** there is none. An empty `children` list is rejected with 400.

**Errors for the whole call**, the same for both operations. Each is a `ProblemDetail`; `instance` is the request path.

```json
{ "type": "about:blank", "title": "Bad Request", "status": 400, "detail": "children must contain between 1 and 100 items." }
```

```json
{ "type": "about:blank", "title": "Bad Request", "status": 400, "detail": "The report has reached its maximum number of line items.", "properties": { "code": "MAX_REPORT_LINE_ITEMS_REACHED" } }
```

```json
{ "type": "about:blank", "title": "Unauthorized", "status": 401, "detail": "Missing or invalid bearer token." }
```

```json
{ "type": "about:blank", "title": "Forbidden", "status": 403, "detail": "You are not permitted to change line items on this expense report." }
```

```json
{ "type": "about:blank", "title": "Not Found", "status": 404, "detail": "Expense report or parent line item not found." }
```

```json
{ "type": "about:blank", "title": "Conflict", "status": 409, "detail": "The expense report is submitted and cannot be changed." }
```

```json
{ "type": "about:blank", "title": "Gone", "status": 410, "detail": "The expense report has been deleted." }
```

```json
{ "type": "about:blank", "title": "Bad Gateway", "status": 502, "detail": "The upstream service returned an error or was unreachable." }
```

**Read a child: the new field**

```json
{
  "lineItemId": "7c1d2f0a-3b5e-4a61-9d27-5e8f1c4b6a90",
  "expenseTypeName": "Hotel Room Rate",
  "isParent": false,
  "parentId": "a5f3c1e0-9d42-4b77-8c10-2e6f9b0d3a51"
}
```

**Customer preferences: the new fields**

```json
{
  "showSubmitConfirmation": true,
  "enableEmburseAssurance": false,
  "usingConditionalHotelItemization": false,
  "enableBulkRespondChildCompliance": true
}
```

### B. Field tables

**Create request**

| Field | Type | Nullable | Description |
| --- | --- | --- | --- |
| `children` | array of `LineItemCreateRequest` | No | 1 to 100 children. Each is a full line item with the same fields and rules as the single create |
| `children[].isParent`, `children[].parentId` | - | - | Ignored. The parent comes from the path |

**Update request**

| Field | Type | Nullable | Description |
| --- | --- | --- | --- |
| `children` | array | No | 1 to 100 children |
| `children[].lineItemId` | string | No | The child to update. It must be a child of the parent in the path |
| the other fields of `children[]` | as `LineItemUpdateRequest` | as today | Same fields and rules as the single update, including `updateDate` and `complianceItems` |

**Response of both operations** (`ChildLineItemsResponse`)

| Field | Type | Nullable | Description |
| --- | --- | --- | --- |
| `data.results` | array | No | One entry per child sent, in the order sent |
| `data.results[].index` | integer | No | Position of the child in the request, starting at 0 |
| `data.results[].status` | integer | No | HTTP status for this child. **Extensible** |
| `data.results[].lineItemId` | string | Yes | The child's id. Null only when a create failed |
| `data.results[].title` | string | Yes | Short reason. Only on a failure |
| `data.results[].detail` | string | Yes | Longer reason. Only on a failure |
| `data.results[].updateDate` | string | Yes | Only on a 409: the stored update date |
| `meta.requested` | integer | No | Children sent |
| `meta.succeeded` | integer | No | Children saved |
| `meta.failed` | integer | No | Children not saved |

**New fields on existing responses**

| Field | Type | Nullable | Description |
| --- | --- | --- | --- |
| `LineItemDetailResponse.parentId` | string | Yes | On a child, the parent's id. Null on a parent and on a line with no parent |
| `CustomerPreferencesResponse.usingConditionalHotelItemization` | boolean | No | True when hotel itemization is optional for the customer. False when off or unset |
| `CustomerPreferencesResponse.enableBulkRespondChildCompliance` | boolean | No | True when one warning explanation may be applied to sibling children. False when off or unset |

### C. Decisions

1. **The aggregator calls Apollo's group save. It does not build its own.** MER-74765 asks for this, and Apollo recalculates the parent once after all the children.
2. **The path sits under the parent** (`/line-items/{lineItemId}/children`). One call can then never carry children for two parents.
3. **A child in the request is a complete line item.** The aggregator does not copy values from the parent. The frontend applies "children follow the parent", as classic does, because which fields follow depends on the customer's forms.
4. **Passing items appear in the response.** Every child sent gets one result, in order, so the client can match by `index`.
5. **One failure does not stop the others.** Apollo saves children one by one and never rolls back, so the response reports each child. All saved answers 201 (create) or 200 (update). Any failure answers 207.
6. **After an error for the whole call, the client reloads the parent.** Some children may already be saved.
7. **Results carry no line item data.** After a group save the client reloads the parent once. The parent's totals, status and the children's update dates all change, and one read returns all of it.
8. **1 to 100 children per call**, the same limit as bulk delete. The client sends a longer stay in parts. An empty list is 400, because Apollo hangs on one for 60 seconds.
9. **`children` is always a list**, even for one child.
10. **`status` is an HTTP status code and is extensible.** The client treats anything outside 200 to 299 as "not saved" and shows `title`.
11. **Update replaces each child in full**, with the same body as the single update. Apollo deletes and rewrites a child's allocations, UDAs and policy results on every save. The aggregator fills in simple fields the request left out, as the single update does. **Re-checked on 2026-12-01** against the JSON Patch update added in v2.10.0, and kept: a patch cannot change `isParent` or `complianceItems`, so it cannot carry "apply to all" (decision 12), and the aggregator has not built it yet. The cost is two update styles for the client: a patch for one line, a full body for a group of children. Open question 12 asks for agreement.
12. **"Apply to all" uses the group update.** The explanation travels as `complianceItems` on each sibling. There is no separate endpoint. The cost: the policy rules run again on every sibling saved (open question 4).
13. **No new permission key.** Not the owner is 403, a submitted report is 409, a deleted report is 410.
14. **The settings go on the existing preferences response**, not a new endpoint.
15. **The currency rounding fix is not in the contract.** Where it runs is open question 7.

**Who serves it:** the aggregator. **Who consumes it:** reimagine. **Who owns the words a user sees:** reimagine, in `locales/messages.jsonc`. The aggregator's `title` and `detail` are for logs and support, and reimagine maps a status to its own text. Policy messages such as HC01 come from the expense service unchanged.

### Where the contract goes

- A pull request in `Chrome-River/api-contracts` under MER-91638, started with `/contract mer-90525-itemization`.
- It edits three existing domain files (`expense-reports.yaml`, `customers.yaml`, `forms.yaml`) and adds no file.
- It reuses `schemas/ProblemDetail.yaml` and the existing `LineItemCreateRequest` and `LineItemUpdateRequest`.
- The description says **Non-breaking.** That makes a minor release. The aggregator (pinned to 2.11.0) and reimagine (pinned to 2.6.0) both move to that release.
- `npm ci && npm run lint` passes before it opens.
- **The clone is ready.** `repos/reimagine/api-contracts` points at `Chrome-River/api-contracts`, and the workspace manifest now does too. The branch `feat/mer-90525-itemization-contract` was created from v2.11.0 on 2026-12-01.

## Proposed stories

**6 stories: 6 reused, 0 new.** The Epic has eight tickets today; two of them fold into another one. The Epic's "What this Epic covers" has nine bullets, so six stories is within the check.

| # | Ticket | Story | Repos | Size |
| --- | --- | --- | --- | --- |
| T1 | MER-91638 | Technical design and contract | api-contracts | S |
| T2 | MER-74765 | Create and update children in one call | enterprise-web-aggregator | L |
| T3 | MER-76607 | Itemize manually and by night | enterprise-web | L |
| T4 | MER-75607 | Folio itemization | api-contracts, enterprise-web-aggregator, enterprise-web | L |
| T5 | MER-89780 | Apply one explanation to sibling children | enterprise-web | M |
| T6 | MER-90666 | Itemization review and clearer actions | enterprise-web | M |

**Added on 2026-12-03:** T7, MER-95750, "Make converted child amounts add up to the parent amount" (enterprise-web-aggregator, S). No ticket held the currency rounding fix. See "Tickets" at the end.

**Tickets that fold into another**

| Ticket | Folds into | Why |
| --- | --- | --- |
| MER-76905 | T2 (MER-74765) | It asks for the same endpoint. It was cloned in from the Apollo replacement Epic and has no links |
| MER-89815 | T2 (MER-74765) | Its one criterion is the group update endpoint. That endpoint shares its request building, its Apollo call and its tests with the group create, and T3 needs it as much as T5 does. **It has an assignee, who should hear this first** |

The existing split between backend and frontend tickets is kept.

### T1 - Technical design and contract

| | |
| --- | --- |
| **Type** | Story |
| **Existing or new** | [MER-91638](https://emburse.atlassian.net/browse/MER-91638), In Development |
| **Repos** | api-contracts |
| **Ask** | Get this design agreed and the contract merged, so the other stories can start. |
| **Work by repo** | **api-contracts:** the five changes in "The contract". **This workspace:** this document, with the answers to the open questions recorded as they arrive. |
| **Acceptance criteria** | The contract pull request is merged and released, says Non-breaking, and passes lint. Each of T2 to T6 has a comment with its work and acceptance criteria. Open questions 1 and 5 each have an owner and an answer or a date. |
| **Out of scope** | The folio contract. It is the first piece of T4 once open question 1 is answered. |
| **Depends on** | Nothing |
| **Size** | S |

### T2 - Create and update children in one call

| | |
| --- | --- |
| **Type** | Story |
| **Existing or new** | [MER-74765](https://emburse.atlassian.net/browse/MER-74765). Takes over MER-76905 and MER-89815 |
| **Repos** | enterprise-web-aggregator |
| **Ask** | Add the two group endpoints, `parentId` on the line item read, and the two settings on customer preferences. |
| **Out of scope** | Copying values from the parent onto children. Working out nightly children. Folio. The currency rounding fix, until open question 7 is answered. Any change to Apollo. |
| **Depends on** | T1 |
| **Size** | L |

**Work in enterprise-web-aggregator**

- Move the contract pin to the release that has this contract. Implement the generated interfaces.
- `createChildLineItems`: check ownership, set the parent from the path, build each child with the existing create mapping, and send one Apollo `POST lineItemGroup?parentLineItemId=`.
- `updateChildLineItems`: build each child the way the single update does, including filling in fields left out, and send one Apollo `PUT lineItemGroup?parentLineItemId=`.
- Add `parentId` to the line item read, and the two settings to preferences.

**Acceptance criteria**

- `POST .../children` creates every child under the parent in the path and answers 201 with one result per child, in the order sent.
- When Apollo returns fewer children than were sent, the answer is 207 and each missing child has a status outside 200 to 299.
- `PUT .../children` updates the children listed and answers 200 with one result per child.
- A child whose `updateDate` is stale gets a 409 result with the stored update date. The other children are still saved and the answer is 207.
- A `lineItemId` that is not a child of the parent in the path gets a 404 result and is not sent to Apollo.
- An empty list, or more than 100 children, answers 400 and Apollo is not called.
- `parentId` and `isParent` inside a child are ignored.
- A caller who does not own the report gets 403, never 401. A submitted report answers 409, a deleted one 410, and a report at its line limit 400 with code `MAX_REPORT_LINE_ITEMS_REACHED`.
- An Apollo answer that is 2xx with an error message inside is treated as an error.
- A delegate acting for the report owner can call both endpoints.
- `GET` of a child returns `parentId`. On a parent, and on a line with no parent, it is null.
- Customer preferences return `usingConditionalHotelItemization` and `enableBulkRespondChildCompliance`, false when off or unset.
- The contract conformance test passes with nothing added to `known-drift.txt`.

### T3 - Itemize manually and by night

| | |
| --- | --- |
| **Type** | Story |
| **Existing or new** | [MER-76607](https://emburse.atlassian.net/browse/MER-76607) |
| **Repos** | enterprise-web |
| **Ask** | Let people itemize an expense by adding children one at a time or by night, and see and manage the children on the report. |
| **Out of scope** | The Compare dialog, Duplicate and the highlight on a new child (T6). Folio (T4). Apply to all (T5). |
| **Depends on** | T1. Nightly charges and "children follow the parent" also need T2. Adding one child at a time needs only what exists today. |
| **Size** | L. It ships as three pull requests: one child at a time with the panel, then nightly charges, then children follow the parent. |

**Work in enterprise-web**

- Wire the two Itemize actions. Add a route for a new child under a parent and a route that opens a child.
- "New item" page: the child types come from the parent type's `itemizationMosaic`, shown with the existing picker. The child form is the existing line item form. The header shows Total and Remaining.
- "Itemized expenses" panel under the parent row: count, the three totals, Add item, child rows that open, and a row menu with Edit and Delete.
- Nightly charges form, saved with one group create.
- Children follow the parent: starting values on a new child, and a group update when the parent changes.
- A hook for `usingConditionalHotelItemization`.
- Use the client generated from the contract for the calls this story adds.

**Functional acceptance criteria**

- Itemize appears in the row menu and on the line item page only when the report is Draft or Returned and the expense type can be itemized.
- Itemize, or Add item, opens "New item" with the child types for that parent. "Save item" is disabled until a type is chosen and the form is valid.
- Saving a child returns to the report with the parent expanded and the new child in the list.
- The panel shows the number of items, the parent total, the itemized total and the remaining amount. They are correct after every add, edit and delete without reloading the page.
- A parent with no children shows the panel with zero items and Add item.
- A child row opens the child. I can change and save it, and delete it from the row menu after confirming.
- A new child starts with the parent's currency, exchange rate, business purpose, tax location and allocation. Currency and exchange rate cannot be changed on a child.
- Changing the parent's currency, exchange rate, tax location or allocation changes its children too.
- Nightly charges: I enter check-in, check-out, a room rate with its taxes and any nightly extras. One child is created per night for the room and for each extra that is not zero, dated from check-in.
- A stay of less than one night shows "Please enter valid dates for a stay of at least one night." and creates nothing.
- An expense can be saved with a remaining amount. The parent then shows HC01 and the report cannot be submitted until the amounts match.
- When some children of a group save are not created, a message says how many, and the panel shows the ones that were.
- While children load, and when a save fails, the panel says so and offers a retry.
- Saving a parent never removes its children.
- Deleting the parent removes its children from the table.

**Permissions and customer configuration**

- No new permission gate. The actions are hidden when the report is not Draft or Returned, or the type cannot be itemized. A delegate acting for the owner sees what the owner sees.
- `usingConditionalHotelItemization` on: a hotel expense with no children can be saved and submitted, and shows no HC01. Off: it shows HC01 until fully itemized.

**Screen context (AI widget)**

- Report table: the parent entity gains the parent total, itemized total and remaining amount. New actions: itemize a line item, add a child, open a child, delete a child.
- "New item" page: the parent with its totals, the child type list, and the child form with its form config (required fields and field types), as the line item page sends today. Actions: choose a type, save, cancel.
- Line item page: a child sends its `parentId`. A parent sends a summary of its children.

**Accessibility**

- Every child type tile can be reached and chosen with the keyboard, has a visible focus state and a name.
- The totals are announced when they change, and "remaining" is not shown by colour alone.
- Errors, loading and the result of a save are announced.
- Expanding the parent row announces whether it is open or closed.
- Each row menu button has a name that includes the child's name.
- Tab order follows the screen: type grid, form, Cancel, Save item.

### T4 - Folio itemization

| | |
| --- | --- |
| **Type** | Story |
| **Existing or new** | [MER-75607](https://emburse.atlassian.net/browse/MER-75607) |
| **Repos** | api-contracts, enterprise-web-aggregator, enterprise-web |
| **Ask** | When a hotel transaction or receipt carries folio lines, create its children without manual entry. |
| **Out of scope** | Admin mapping of folio categories to expense types. Linking a folio line to a place on the receipt. |
| **Depends on** | **Open question 1**, T2, T3 |
| **Size** | L, to be confirmed once open question 1 is answered |

**Work by repo**

- **api-contracts:** the folio addition, as the first piece of this story.
- **enterprise-web-aggregator:** stop dropping folio lines from the transaction lookup, and either return them or create the children, as open question 1 decides.
- **enterprise-web:** the "Receipt is being analyzed" state, the "Folio data" list, and folio-made children in the T3 panel.

**Functional acceptance criteria**

- With folio on, adding a hotel transaction that has folio lines gives one child per folio line, with that line's expense type, amount and vendor, and no manual entry.
- This works from a report and from unreported expenses.
- While itemization runs, the report shows "Receipt is being analyzed" and marks the parent row as busy. When it ends, the children are shown.
- I can edit and delete folio-made children and add more, in the same panel as T3.
- With folio off, nothing is created automatically and manual itemization still works.
- A folio line with no mapped expense type is handled as open question 11 decides.

**Permissions and customer configuration**

- No new permission gate.
- The setting that turns AI folio on is part of open question 1. When it is off, the analyzing state and the automatic children never appear.

**Screen context (AI widget)**

- The analyzing state is sent as a UI entity, so the widget can say the receipt is still being read.
- Folio-made children are ordinary child entities. No new action beyond T3's.

**Accessibility**

- The "Receipt is being analyzed" banner is a status message that is announced once.
- The busy row is marked busy for screen readers, and its animation stops when reduced motion is on.

### T5 - Apply one explanation to sibling children

| | |
| --- | --- |
| **Type** | Story |
| **Existing or new** | [MER-89780](https://emburse.atlassian.net/browse/MER-89780) |
| **Repos** | enterprise-web. The setting and the group update it needs are in T2 |
| **Ask** | After explaining a warning on one child, offer to apply the same explanation to the sibling children with the same warning. |
| **Out of scope** | Violations, Assurance messages, and lines that are not children of the same parent, as the ticket says. |
| **Depends on** | T2, T3, and the single explanation flow from MER-75651 |
| **Size** | M |

**Work in enterprise-web**

- A hook for `enableBulkRespondChildCompliance`.
- The "apply to all" control in the existing slot of the explanation box, and a confirmation.
- One group update that carries the explanation on each matching sibling.

**Functional acceptance criteria**

The ticket's eight criteria stand, except number 8, which is open question 4. In addition:

- The control appears only when the setting is on, the line is a child, and at least one sibling in a Draft or Returned report has a warning with the same `policyId`.
- The control says how many items it will change.
- Choosing it saves the current child first, then updates the siblings in one call.
- When some siblings are not updated, a message says how many.
- It is never offered for a violation.

**Permissions and customer configuration**

- No new permission gate.
- `enableBulkRespondChildCompliance` off: the control is hidden and the single explanation flow is unchanged.

**Screen context (AI widget)**

- The child page sends each warning with its `policyId` and whether "apply to all" is available, with the count.
- New action: apply this explanation to the sibling children.

**Accessibility**

- The control has a name that includes the count.
- The confirmation keeps focus inside it and returns focus to the control when it closes.
- The result is announced.

### T6 - Itemization review and clearer actions

| | |
| --- | --- |
| **Type** | Story |
| **Existing or new** | [MER-90666](https://emburse.atlassian.net/browse/MER-90666) |
| **Repos** | enterprise-web |
| **Ask** | Let people check the children against the receipt, copy a child, find a child they just added, and tell AI itemization apart from adding one item. |
| **Out of scope** | Highlighting where a folio line sits on the receipt. |
| **Depends on** | T3, a signed-off design (open question 5), and open question 1 for the AI status |
| **Size** | M |

**Work in enterprise-web**

- The "Compare items" dialog: the existing receipt viewer beside the child list, with the three totals.
- Duplicate in the child row menu. It needs no new API: it opens "New item" filled in from the child.
- A highlight on a child that was just added, using the existing row highlight.
- One name for the add action everywhere, and a "Receipt itemized" status after AI itemization.

**Functional acceptance criteria**

- Compare opens a dialog with the receipt beside the child list and the parent total, itemized total and remaining amount.
- Zoom, rotate and Scan ID work in the dialog. Language and "View original" appear when Emburse Assurance is on.
- From the dialog I can add an item, and edit, duplicate or delete a child.
- Duplicate opens "New item" filled in from that child. Nothing is saved until I choose "Save item".
- After I save a new child, the report shows it highlighted.
- The action that adds one child has the same name on the panel and in the dialog.
- After AI itemization has run, a status says the receipt is itemized, and the add action is not presented as running AI itemization again.

**Permissions and customer configuration**

- No new permission gate. Compare is available whenever the parent has a receipt.
- Receipt translation depends on the existing `enableEmburseAssurance` setting. Off: the language control and "View original" are hidden.

**Screen context (AI widget)**

- The dialog registers its own context: the parent, its children, the three totals and the receipt.
- Actions: open and close Compare, add, edit, duplicate and delete a child.

**Accessibility**

- The dialog keeps focus inside it and returns focus to the Compare button when it closes.
- The receipt controls and each row menu have names.
- The highlighted child is also announced, not only coloured.

## Order of work

Updated on 2026-12-03 with the Jira keys and T7. Tickets in the same step can be done at the same time.

| Step | Ticket | What | Can start when |
| --- | --- | --- | --- |
| 1 | T1, MER-91638 | Design and contract | Now. It is in progress |
| 2 | T2, MER-74765 | Backend: create and update children in one call | The contract is merged and released |
| 2 | T3 part 1, MER-76607 | One child at a time, with the panel | The contract is merged. It uses only endpoints that exist today |
| 3 | T3 parts 2 and 3, MER-76607 | Nightly charges, then children follow the parent | T2 is done. The nightly form also needs the design (open question 5) |
| 3 | T7, MER-95750 | Currency rounding fix | T2 is done and open question 7 is answered |
| 3 | T5, MER-89780 | Apply one explanation to sibling children | T2 is done, children can be opened (T3 part 1), and the single explanation flow from MER-75651 is deployed. On 2026-12-03 MER-75651 is "Deployment Blocked". The control also needs the design (open question 5) |
| 3 | T6, MER-90666 | Review and clearer actions | T3 part 1 is done and the design is signed off (open question 5). Its AI status waits for open question 1 |
| 4 | T4, MER-75607 | Folio itemization | T2 and T3 are done and open question 1 is answered. Its first piece is its own contract change |

```
T1 design and contract (MER-91638)
 |
 +-- T2 backend (MER-74765) --+-- T3 parts 2 and 3: nightly charges, children follow the parent
 |                            +-- T7 currency rounding fix (MER-95750)   also needs open question 7
 |                            +-- T5 apply to all (MER-89780)            also needs T3 part 1
 |                            +-- T4 folio (MER-75607)                   also needs T3 and open question 1
 |
 +-- T3 part 1 (MER-76607): one child at a time, with the panel --- T6 review (MER-90666)
```

- **First:** T1. Everything depends on the merged contract.
- **In parallel after T1:** T2 and T3 part 1. T3 part 1 uses only endpoints that exist today.
- **First story that delivers something visible:** T3 part 1. People can itemize one child at a time and see the panel.
- **Blocked by a question, not by code:** T4 (open question 1), T7 (open question 7) and the nightly form in T3 (open question 5).
- **No work of their own:** MER-76905 and MER-89815. T2 covers both.
- **In Jira,** MER-76607 is one ticket, so it shows as blocked by MER-74765. Only its parts 2 and 3 are.

## Risks

1. **Apollo's group save can lose children.** It never rolls back, and one of its paths drops a failed child without saying so. Open bugs MER-63829 and MER-66553 are on this endpoint. The contract reports each child and tells the client to reload, but a long stay is where it will show.
2. **Apollo has two save paths and we do not know which one production runs** (open question 6). Limits and error handling differ between them.
3. **Classic keeps most itemization rules in the browser:** what children take from the parent, pushing parent changes down, the currency rounding fix. They are rebuilt in reimagine. A missed rule becomes a parity bug.
4. **Saving a line with `isParent` false deletes its children.** A parent save that sends the wrong value wipes the itemization. T3 has a criterion for it.
5. **The design is not signed off** and has no nightly form, so T3 part 2 and T6 can slip.
6. **"Apply to all" runs the policy rules again on every sibling** and goes through the endpoint that open bug MER-66553 is about.
7. **Contract pins.** The latest release is 2.11.0. The aggregator pins it. Reimagine pins 2.6.0, five minor releases behind. Both must move to the release with this contract, and reimagine's line item calls still use a hand-written client.
8. **Update dates.** A group save returns no new update date for the parent, and a parent save changes its children's update dates. Without the reload in decision 7, the next save answers 409.

## Open questions

| # | Question | For | Affects | Blocks |
| --- | --- | --- | --- | --- |
| 1 | When does AI folio itemization run, where are the children created, and which setting turns it on (`EnableGenAiFolio`, or the flag `mer_71808_emburse_sparkle_folio_itemization_1`)? Is folio consolidation part of this Epic? No server code for it is in Apollo or the expense service. Customer-service returns both `enableGenAiFolio` and `enableHotelFolioConsolidation` in the expense preferences the aggregator already reads, so either can be served once product names the one to use. | Product and engineering | aggregator, reimagine | T4, and the AI status in T6 |
| 2 | Keep classic's rule that an expense can be saved with a remaining amount? The code allows the save, shows HC01 and blocks submit. The Confluence page says the save is blocked. | Product | reimagine | One criterion in T3 |
| 3 | Is itemizing non-hotel expense types in scope? Classic allows any type with `itemizationMosaic`, and the design shows car rental. | Product | reimagine | No |
| 4 | MER-89780 criterion 8 says applying an explanation must not save the line or re-run the rules. Today an explanation can only be saved by saving the line, and every save re-runs the rules. Drop the criterion? | Product | reimagine | That criterion in T5 |
| 5 | Design gaps: the nightly form, the empty, loading and failed states, a report that is not editable, the "apply to all" control, and one name for "Add item" and "Itemize". | Design | reimagine | T3 part 2, T6 |
| 6 | Which Apollo save path do production customers run (`MercuryCallingExpenseToSaveLine`)? | Engineering | aggregator | No, but it decides T2's error handling |
| 7 | Where does the currency rounding fix run? The read does not return converted amounts today. My recommendation is the aggregator, at the end of a group save, because it can read the parent and all children from Apollo. | Engineering | aggregator, reimagine | One criterion (converted amounts add up) |
| 8 | **Answered on 2026-12-01: yes.** Customer-service returns `enableBulkRespondChildCompliance` in the expense preferences the aggregator already reads. It leaves the key out when the customer never set it, so the aggregator returns false for a missing key, as the contract says ("False when off or unset"). See "Customer service" under "Each repo today". | Engineering | aggregator | No |
| 9 | Is 100 children per call the right limit? A 30-night stay with four charges is 120 children. | Engineering | aggregator, reimagine | No |
| 10 | Confirm: delegates acting for the owner can itemize, approvers cannot. | Product | reimagine | No |
| 11 | What should happen to a folio line with no mapped expense type? Classic creates a child with no type. | Product | reimagine | One criterion in T4 |
| 12 | Should the group update take a full body for each child (decision 11, as written) or a JSON Patch for each child, now that one line can be updated with a patch? My recommendation is the full body: a patch cannot carry an explanation or the parent flag, and Apollo replaces each child whole either way. | Engineering | api-contracts, aggregator, reimagine | The update operation in T1 |

## Done means

- People can itemize an expense that allows it: add, edit and delete children, one at a time or by night.
- When folio is on, folio lines become children without manual entry.
- The parent shows its total, the itemized total and the remaining amount, and they stay correct after every change.
- An expense that must be itemized and is not shows HC01 and cannot be submitted. When the customer has made hotel itemization optional, it can.
- Children start with the parent's values, and parent changes reach the children.
- With a foreign currency, the converted child amounts add up to the converted parent amount.
- "Apply to all" appears only when the customer setting is on, and only changes siblings with the same warning.
- Itemize and the child actions are hidden when the report is not Draft or Returned.
- Everything works with a keyboard, every control has a name, and errors, totals, loading and results are announced.
- All text shows in the person's own language.
- The AI widget knows the parent, its children, the totals and the actions on screen.
- Nothing that works today on the expense form or the line item page is broken.

## What happens next

| Story | Next step |
| --- | --- |
| T1 contract | Run `/contract mer-90525-itemization` in this workspace. It turns "The contract" into OpenAPI YAML in `api-contracts`. Then open the pull request and merge it before anything below starts. |
| T2 (one repo) | `/propose` in `enterprise-web-aggregator`, then `/implement` there |
| T3, T5, T6 (one repo) | `/propose` in `enterprise-web`, then `/implement` there |
| T4 (three repos) | `/propose MER-75607` in this workspace, after open question 1 is answered |
| QA | `handoff` in the backend repo writes the test plan for the SDET. No QA ticket is created |

**What approving this split will change in Jira**

1. A comment on each of MER-74765, MER-76607, MER-75607, MER-89780 and MER-90666 with its work and acceptance criteria from this document. Descriptions, titles, status and assignees stay as they are.
2. A comment on MER-91638 that links this document and lists the open questions.
3. MER-76905 and MER-89815: a "duplicates" link to MER-74765 and a comment that says why. **Closing them needs a separate yes**, and MER-89815's assignee should be told first.
4. New "blocks" links: MER-74765 blocks MER-76607, MER-75607 and MER-89780. MER-76607 blocks MER-75607, MER-89780 and MER-90666.

No ticket is created.


## Tickets

Jira was updated on 2026-12-03. The design was still in review that day, so every comment says details can change.

| Proposed | Jira key | What was done | Title |
| --- | --- | --- | --- |
| T1 | MER-91638 | Kept. Comment added with the status and the open questions | [Technical Design for Itemization](https://emburse.atlassian.net/browse/MER-91638) |
| T2 | MER-74765 | Updated. New title and description with scope and acceptance criteria. A comment keeps the old description | [[BE] Create and update child line items in one call](https://emburse.atlassian.net/browse/MER-74765) |
| T3 | MER-76607 | Kept. Comment added | [Hotel Manual Itemization](https://emburse.atlassian.net/browse/MER-76607) |
| T4 | MER-75607 | Kept. Comment added | [Hotel Folio Itemization](https://emburse.atlassian.net/browse/MER-75607) |
| T5 | MER-89780 | Kept. Comment added | [Apply warning explanations in bulk to itemized hotel lines](https://emburse.atlassian.net/browse/MER-89780) |
| T6 | MER-90666 | Kept. Comment added | [Hotel itemization UX improvements](https://emburse.atlassian.net/browse/MER-90666) |
| T7 | MER-95750 | Created | [Make converted child amounts add up to the parent amount](https://emburse.atlassian.net/browse/MER-95750) |
| - | MER-76905 | Linked to T2 with "relates to", and a comment added. Not closed | [Add POST /expenseReports/{headerID}/lineItemGroup API for EWA](https://emburse.atlassian.net/browse/MER-76905) |
| - | MER-89815 | Not changed. It has an assignee | [[BE] Sibling child LineItem update](https://emburse.atlassian.net/browse/MER-89815) |

**T7 is new.** The Epic lists "the converted child amounts add up to the converted parent amount" under Definition of Success, T2 leaves the currency rounding fix out, and no other story held it. It waits for T2 and for the answer to open question 7.

**"Blocks" links added:** MER-74765 blocks MER-76607, MER-75607, MER-89780 and MER-95750. MER-76607 blocks MER-75607, MER-89780 and MER-90666. MER-91638 blocks MER-95750. MER-91638 already blocked the other five.

**Where this differs from "What approving this split will change in Jira" above**

1. MER-74765 got a new title and description, not only a comment. Its old description had no scope and no acceptance criteria.
2. One ticket was created (T7).
3. MER-76905 is linked with "relates to", not "duplicates". A comment on it from 2026-11-04 says the endpoint is also needed for Mileage, and this contract only creates children under a parent line item.
4. MER-89815 has no link and no comment yet.
