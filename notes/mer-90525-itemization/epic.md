# MER-90525 Itemization: Epic text and survey findings

- **Epic:** [MER-90525](https://emburse.atlassian.net/browse/MER-90525), parent MER-86460. The Epic already existed with an empty template; its description was filled on 2026-11-25 with the text in section 1.
- **Method:** the content rules and Epic template from `.cursor/skills/epic-create/SKILL.md`, applied to an existing Epic (no new Epic was created).
- **Next step:** `/refine MER-90525`, which is what MER-91638 (technical design) asks for. Section 2 holds the cited findings to reuse.

## Sources

- Child tickets: MER-91638 (technical design), MER-74765 (itemized line item creation), MER-76607 (hotel manual itemization), MER-75607 (hotel folio itemization), MER-89780 (bulk warning explanations), MER-89815 (BE sibling child update), MER-90666 (hotel itemization UX).
- [Hotel Folio Itemization](https://emburse.atlassian.net/wiki/spaces/PR/pages/4467032117/Hotel+Folio+Itemization) on Confluence. Notes on classic, not the spec. It disagrees with classic code on one point (see open question 2).
- [Figma - T&E Front-End Epic](https://www.figma.com/design/O2eRGOwGZkI1cJprkyShOl/T-E---Front-End-Epic?node-id=4952-9122&p=f&m=dev)
- Format example: Allocations Epic MER-88742.
- Code surveys run on 2026-11-25. `repos/` was not synced in this workspace, so they read the clones under `~/emburse/`:

| Repo | Checkout read |
|---|---|
| enterprise-web | `main` at `467b4eca` |
| enterprise-web-aggregator | branch `MER-90624-pr-risk` |
| api-contracts | `main`, tag v2.5.0 (the aggregator pins 2.6.0) |
| mercury (classic frontend) | `master` |
| expense (backend service) | `master` |
| apollo (classic backend) | not cloned, not read |

---

## 1. Epic description (as written to Jira)

## **BACKGROUND**

This epic is part of the Re-Imagined Experience initiative, where we transform the way employees create, manage and approve expenses, saving them meaningful time through an improved user experience and the use of Emburse AI.

This epic covers **itemization**: splitting one expense, most often a hotel bill, into child items such as room nights, tax, parking and meals. People do this in classic today. In the Re-Imagined experience an itemized expense can only be viewed: the report shows the child rows and the parent shows Total and Remaining, but the Itemize buttons do nothing, child rows cannot be opened, and there is no way to add, edit or remove a child. Until this is done, anyone with a hotel expense has to go back to classic to finish it.

Hotel itemization is also the leading pain point in the quarterly expense-experience survey (MER-90666), so this epic delivers parity plus the agreed UX improvements.

Sources: [Hotel Folio Itemization](https://emburse.atlassian.net/wiki/spaces/PR/pages/4467032117/Hotel+Folio+Itemization) (notes on classic, not the spec) · [Figma - T&E Front-End Epic](https://www.figma.com/design/O2eRGOwGZkI1cJprkyShOl/T-E---Front-End-Epic?node-id=4952-9122&p=f&m=dev)

---

## **SCOPE**

**What this Epic covers:**

As a user, I can itemize an expense whose expense type allows it:

* **Itemize manually (MER-76607).** Open Itemize from the report row or the expense, pick a child expense type from the list the customer configured, and add children one at a time.
* **Nightly charges (MER-76607).** Enter check-in and check-out, a room rate with its taxes, and any nightly extras the customer's form defines (for example parking or internet). One child is created per night for the room and for each extra, so I enter it once.
* **Folio itemization (MER-75607).** When folio is enabled and the hotel transaction or receipt carries folio lines, the children are created for me. I can edit or delete them and add missing ones manually.
* **See what is left (MER-90666).** The parent shows its total, the itemized total and the remaining amount. I can review the parent, its children and the receipt together, and open any child to edit, delete or duplicate it.
* **Clear actions and status (MER-90666).** AI itemization of the whole folio and adding one item manually are separate actions, and I can tell whether itemization is processing or finished.
* **Children follow the parent.** A child starts with the parent's currency, exchange rate, business purpose, tax location and allocation, and shares the parent's receipt. Currency and exchange rate cannot be changed on a child. Later changes to the parent's currency, exchange rate, tax location or allocation carry to the children. Deleting the parent deletes its children.
* **Warnings on children (MER-89780).** When I explain a warning on one child, I can apply the same explanation to the other children of that expense that have the same warning.
* **Backend (MER-74765, MER-89815).** The aggregator can create and update several children of one parent in a single call.
* **AI support:** screen context so the AI chat widget knows the parent, its children, the totals and the available actions.

Covers ACES and non-ACES paths, and hotel receipts added from a report or from unreported expenses.

**Not included:**

* Admin setup: mapping folio categories to expense types, and turning the customer settings on or off. These stay in classic admin.
* Bulk explanations for violations, Assurance messages or non-hotel expenses (per MER-89780).
* Changes to Apollo.

**Who can use it:**

* Permission key: none new. No permission key gates creating or editing a line item today, in enterprise-web or the aggregator. Itemizing follows the same rules.
* Report status: Itemize and child add, edit and delete are available only while the report is Draft or Returned.
* Expense type: only types configured with an itemization list (`itemizationMosaic`) can be itemized. That list also decides which child types are offered.
* Customer settings:

    * `usingConditionalHotelItemization` makes hotel itemization optional. When it is off, a hotel expense that is not fully itemized gets a violation.
    * `enableBulkRespondChildCompliance` shows the "apply to all" option for warning explanations.
    * `EnableGenAiFolio` turns on AI folio itemization.

* Without access: the Itemize action and the child actions are hidden. Without a setting, the related control is hidden.

---

## **BUSINESS VALUE**

Expected Outcome: The process of creating and submitting an expense report drops from ~25 minutes to under 2 minutes. People with hotel expenses can finish them in the Re-Imagined experience without going back to classic, and the leading pain point from the expense-experience survey is addressed.

---

## **DEFINITION OF SUCCESS**

- [ ] People can itemize an itemizable expense manually: add, edit and delete children, on a new or saved expense.
- [ ] Nightly entry creates one child per night for the room charge and for each nightly extra. A stay of less than one night is rejected with a message.
- [ ] When folio is enabled, folio lines become children without manual entry, and people can edit, delete and add to them.
- [ ] The parent shows total, itemized total and remaining, and they stay correct after every add, edit and delete.
- [ ] An expense that must be itemized and is not fully itemized shows the same violation as classic.
- [ ] When hotel itemization is optional for the customer, a hotel expense can be saved and submitted without children.
- [ ] Children start with the parent's values, and parent changes carry to the children, as in classic.
- [ ] With a foreign currency, the converted child amounts add up to the converted parent amount.
- [ ] The "apply to all" option appears only when the customer setting is on, and only updates children of the same expense with the same warning.
- [ ] Itemize and the child actions are hidden when the report is not Draft or Returned, or the expense type is not itemizable.
- [ ] AI itemization and manual add are separate actions, and the processing and finished states are shown.
- [ ] Everything can be used with a keyboard, and every control has a label.
- [ ] Screen readers announce errors, totals, loading and success.
- [ ] Tab order follows the order on screen.
- [ ] All text shows in the person's own language.
- [ ] The AI assistant knows the parent, its children, the totals and the actions on screen.
- [ ] Behaviour matches classic except where this Epic or the approved design says otherwise.
- [ ] None of the current functionalities on the expense form and line item level are broken.

---

## **RISKS**

* When and how AI folio itemization runs is not confirmed (on receipt arrival, on save, or on an explicit action). This shapes both the folio story and the UX story.
* In classic, most itemization rules live in the frontend: what children inherit, pushing parent changes to children, and the currency rounding fix. They must be rebuilt in enterprise-web or the aggregator, because Apollo is not changing. Missed rules will show up as parity bugs.
* Parent and children are saved in separate calls. Classic avoids "record changed" conflicts by syncing update dates after each save. The new flow needs the same care.

---

## **DEPENDENCIES**

* MER-91638 - Technical design for itemization. Blocks every other story in this epic.
* MER-75651 - Compliance warnings upon saving. The single-line explanation flow that MER-89780 builds on.
* The design outcome of MER-90666 and the Figma for hotel itemization.
* The service that produces folio lines from receipts and card feeds, for folio itemization.
* The existing aggregator line-item create and update (MER-76907, MER-76910), already released.

---

## **TECHNICAL ARCHITECTURE**

Parent and child line items already work one at a time. The aggregator's create (`POST /v1/expense-reports/{id}/line-items`) and update (`PUT /v1/expense-reports/{id}/line-items/{lineItemId}`) accept `isParent` and `parentId`, and reads return `childLineItems`. enterprise-web already shows child rows, and Total and Remaining on a parent.

Work by repo (the contract and the details come from MER-91638):

* **api-contracts:** add the child-group create and update to `expense-reports.yaml`, and the itemization settings to the customer preferences response.
* **enterprise-web-aggregator:** add the child-group create and update, covering classic's `POST` and `PUT /expenseReports/{headerId}/lineItemGroup?parentLineItemId=`. Return the itemization settings on `GET /v1/customers/preferences` (it already reads `usingConditionalHotelItemization` but does not return it). Make a transaction's folio lines available so the children can be created when the hotel expense is first saved.
* **enterprise-web:** wire the two existing Itemize buttons, add the itemize view (child type list, nightly form, child list with totals, receipt alongside), make child rows openable, add the "apply to all" option, and register screen context.

No changes to Apollo.

---

## **ADDITIONAL EPD NOTES**

Open questions:

1. When does AI folio itemization run, what happens on a repeat attempt, and which setting gates it in the Re-Imagined experience (`EnableGenAiFolio`, or the flag `mer_71808_emburse_sparkle_folio_itemization_1`)? (MER-75607, MER-90666)
2. Can an expense be saved with a remaining amount? Classic code allows it and raises a violation; the Confluence notes say Done is disabled until Remaining is 0. Does the violation block submit? (MER-76607)
3. Is itemizing non-hotel expense types part of this Epic? Classic allows any type with an itemization list; all current stories are about hotel.
4. What can delegates and approvers do on itemized expenses? (all stories)
5. What happens to a folio line whose category has no mapped expense type? (MER-75607)

---

## 2. Survey findings (with citations)

Every claim below came from a read-only survey subagent. Legacy code was not read in the main conversation. I spot-checked the enterprise-web and aggregator claims marked ✔; the classic claims are as the subagent reported them.

### 2a. enterprise-web (reimagine frontend)

Paths are relative to `enterprise-web/`.

**Itemization today: it displays, but nothing creates it**

- **Data model:** a line item holds its children in `childLineItems`, at most two levels deep (`src/shared/api/v1/generated/expense-reports/expense-reports.zod.ts:51,73`; `src/shared/api/v1/generated/line-items/line-items.zod.ts:88,114,120` for `parentId`, `isParent`).
- **Create request already has the fields:** `isParent`, `parentId`, `numberOfDays` (`src/shared/api/v1/generated/line-items/line-items.ts:153-155`). No code in `src/features` sets `parentId`.
- **Report table:** a parent row has an expand toggle and its children show grouped by day (`src/features/expenses/pages/ExpenseReportDetail/components/LineItemsTable/LineItemsTable.tsx:257,300-326,382-445`). Child rows have no click handler (`:397-401`).
- ✔ **"Itemize" in the row menu is a placeholder:** `onClick={handlePlaceholderAction}` (`.../LineItemsTable/components/LineItemRowActions/LineItemRowActions.tsx:55,94-103`).
- ✔ **Line item header:** when a line has children it shows Total and Remaining plus an "Itemize" button with no click handler (`src/features/expenses/pages/LineItemDetail/components/LineItemHeader/LineItemHeader.tsx:281-288,300-315`). Totals are calculated in `src/features/expenses/pages/LineItemDetail/utils/apiToLineItem.ts:131-143`.
- ✔ **Mosaic data:** each tile has an `itemizationMosaic` value, read in `src/shared/api/v1/mosaicLayouts.ts:18,30,37` and otherwise only referenced in tests.
- **i18n keys that exist:** `expense.line-item.itemize`, `remaining`, `total` (`locales/messages.jsonc:519,539,550`).
- **Missing:** no itemize route (`src/app/App.tsx:163-187` has only `new`, `new/:transactionId`, `:txId`, `tracking`), no itemize page, hook or API call, and no feature flag.

**The line-item flow itemization extends**

- Pages: `CreateLineItem` (manual), `NewLineItem` (from an unreported transaction), `LineItemDetail` (existing).
- Create: the chosen expense type tile's `formName` drives `useOptionalFormDefinition({category:'expense-line-item', formName, expenseHeaderId})` (`src/features/expenses/pages/CreateLineItem/CreateLineItem.tsx:64-71`). Save and discard go through `useLineItemCreateController` (`:85-106`); form state is `useCreateLineItemFormState` (`:72`).
- Fields come from the form definition (`GET /dispatch/v1/ent-web-api/forms/{category}/{template}`, `src/shared/utils/routes.ts:757-766`) and are drawn by `FormRenderer` in backend order (`src/features/expenses/components/FormRenderer/FormRenderer.tsx:15-40`).
- API client: `createLineItem` (`POST .../expense-reports/{id}/line-items`, `line-items.ts:216-252`), `updateLineItem` (`PUT .../line-items/{lineItemId}`, `:263-282`), `deleteValidatedLineItems` (bulk delete, up to 100, `:297-329`).

**Hotel handling today**

- Nothing hotel-specific. Check-in and check-out are ordinary custom fields (`HotelCheckInDate` / `HotelCheckOutDate`, `apiToLineItem.ts:40-41,71-72`). `numberOfDays` is converted to a number on create (`src/features/expenses/utils/mapCreateLineItemPayload.ts:49`).

**Warnings and explanations**

- One line: `useComplianceResponseDraft` holds explanations by policy until save (`src/features/expenses/pages/LineItemDetail/hooks/useComplianceResponseDraft.ts:15-60`); the PUT sends them as `complianceItems` (`.../utils/buildLineItemUpdateRequest.ts:239-249,283`).
- UI: `ComplianceWarningResponse` has modes `line-item` and `submit-summary` and a 256-character limit (`src/features/expenses/components/Compliance/ComplianceWarningResponse/ComplianceWarningResponse.tsx:29-33`).
- The only bulk action on line items is Delete (`.../LineItemsTable/components/LineItemsTableToolbar/LineItemsTableToolbar.tsx:46-60`).

**Permissions, settings, flags**

- Registered permission keys: only `expense:report.payMeAmount:view` and `expense:report:recall` (`src/shared/contexts/PermissionContext.tsx:32-37`). Helpers: `usePermissions().hasAccess` and `<RequirePermission>`.
- No key gates line item create or edit.
- ✔ Customer configuration: the app reads only `showSubmitConfirmation` from `GET /v1/customers/preferences` (`src/shared/api/v1/customerPreferences.ts:7-19`).
- No feature-flag infrastructure yet (`docs/maintenance/tech-debt.md:257`).

**AI widget screen context**

- `usePageContext().registerContext(key, {entities, actions}, handlers)` from `PageContextProvider` (`src/shared/contexts/PageContextProvider.tsx:113-119`; `docs/architecture/page-awareness.md:33,218-235`).
- Example that already nests child line items: `src/features/expenses/components/ExpenseReportRegistrars/ExpenseReportLineItemsViewContextRegistrar.tsx:66-68,112-141,168-199`.

**Conventions**

- i18n: new text in `locales/messages.jsonc`, `useTranslation` from `@shared/contexts` (`AGENTS.md:178-179`), enforced by lint.
- Accessibility: WCAG 2.2 AA (`docs/standards/accessibility.md:13`), strict `jsx-a11y`, tests call `checkAccessibility(container)` (`AGENTS.md:88-91`).
- Test ids: `<feature>-<element>[-<qualifier>]` (`AGENTS.md:132-146`). Existing: `line-item-header-itemize-btn`, `line-item-actions-{id}-itemize`, `line-item-child-row`.

### 2b. enterprise-web-aggregator and api-contracts

`EWA/` = `enterprise-web-aggregator/src/main/java/com/emburse/enterprise/ewa/`. `ER` = `api-contracts/contracts/web-aggregator/expense-reports.yaml` at v2.5.0.

**Existing itemization support (generic, nothing hotel-specific)**

- ✔ Create takes `isParent` and `parentId` (`EWA/expense/LineItemCreateRequest.java:79,82`; `ER:2844-2849`). They become `parent`/`parentId` in the Apollo body (`LineItemCreateMapper.java:154-155`) plus a `parentLineItemId` query param (`ApolloExpenseClient.java:483-484`).
- Update takes `isParent`, `parentId`, `lineNumber2` (`ER:3724-3729,3754`). `parentId` goes to the expense service as the `parent-lineitem-id` query param (`EWA/expense/client/ExpenseLineItemClient.java:65`).
- Reads return `childLineItems`, one level, built from Apollo `children` (`LineItemDetailResponse.java:105`, `LineItemDetailMapper.java:78-84`, `ER:2690`).
- Validation results carry a `parentId` for child items (`EWA/expense/dto/ValidationEntry.java:18-28`; `ER:3174`).
- ✔ `usingConditionalHotelItemization` is read in (`EWA/expense/dto/CustomerExpensePreferences.java:23`) but no main code uses it and it is not in the contracts.
- **Missing:** no itemize or folio endpoint, no hotel fields (nights, check-in/out, folio), no way to create several children in one call.

**Line-item endpoints** (under `/v1/expense-reports`, in `ExpenseReportController` unless noted)

| Action | Aggregator | Calls |
|---|---|---|
| Create | `POST /{headerId}/line-items` (`:1298`) | Apollo `POST /apollo/expenseReports/{headerId}/lineItems` (`ApolloExpenseClient.java:469-482`) |
| Get | `GET /{headerId}/line-items/{lineItemId}` (`:1211`) | Apollo `GET .../lineItems/{lineItemId}` (`:523-529`) |
| Update | `PUT /{headerId}/line-items/{lineItemId}` (`:1423`) | expense service directly: `PUT /v1/expense-report-line-items/{lineItemId}` (`ExpenseLineItemClient.java:111-163`) |
| Delete one | `DELETE /{headerId}/line-items/{lineItemId}` (`:1054`) | Apollo `DELETE .../lineItems/{lineItemId}` (`:841-849`) |
| Delete many | `DELETE /{headerId}/line-items` (`:1124`) | loops the single delete (`LineItemBulkDeleteService.java:83`); 204 or 207 |
| Bulk edit | `PATCH /{headerId}/line-items/bulk` (`LineItemBulkEditController.java:108`) | ✔ Apollo `PATCH /apollo/expenseReports/{headerId}/lineItemGroup` (`ApolloExpenseClient.java:193-201`) |
| Validate | `POST /{headerId}/actions/validate` (`:156`), `.../line-items/{lineItemId}/actions/validate` (`:275`) | inside the aggregator (`ReportValidationService`) |

There is no single-item PATCH.

**Contract**

- Line item paths are at `ER:955-1755`. Schemas: `LineItemCreateRequest` (2762), `LineItemCreateResponse` (3617), `LineItemDetailResponse` (2594), `LineItemResponse` (2978), `LineItemUpdateRequest` (3630), `LineItemUpdateResponse` (3853), `BulkLineItemPatchRequest` (3352), `ValidationEntry` (3153), `TrackingLineItem` (4086).
- Itemization fields: only `isParent`, `parentId`, `lineNumber2`, `childLineItems`, and `parentComplianceItems`/`childComplianceItems` (`ER:3888-3893`).
- ✔ Preferences path: `/v1/customers/preferences` in `contracts/web-aggregator/customers.yaml:20`.

**Warnings and explanations**

- A warning is a `ComplianceItemDto` (`validationStatus`, `policyId`, `shortDescription`, `description`, `response`, ...) (`ER:3547-3599`).
- Explanations are sent one line at a time on the PUT: `complianceItems: [LineItemComplianceResponse{policyId, response}]` (`ER:3805-3811,3972-3984`). `policyId` is required (`ExpenseReportController.java:1859-1871`).
- No bulk explanation endpoint. The bulk edit body has only `lineItemIds`, `allocations`, `udas`, `description`, `businessPurpose` (`ER:3352-3386`).

**Permissions and customer configuration**

- `@RequiresPermissions` (`EWA/security/RequiresPermissions.java:17`), checked by `RequiresPermissionsInterceptor` (403 ProblemDetail), published as `x-permissions`.
- Every line-item controller declares `@RequiresPermissions({})`, meaning any signed-in user (`ExpenseReportController.java:95`; `LineItemBulkEditController.java:33`). The only key in use is `expense:report:recall`.
- Customer configuration is checked inline in services, for example `enableACES` (`LineItemUpdateService.java:97`).

**Conventions for a new endpoint**

- Contract first: YAML in `ER` with `x-permissions` and a 403 response, `npm run lint`, PR states Breaking or Non-breaking (`api-contracts/CONTRIBUTING.md:3-14`).
- The aggregator pins an exact contract release and generates the controller interface and request/response classes from it (`build.gradle.kts:228-230`; `contract/README.md:20-37`). New endpoints implement the generated interface; `CustomerPreferencesController` is the example. Line item create, get and update are still hand-written.
- Conformance: `ContractConformanceIntegrationTest`, accepted differences in `known-drift.txt`.
- Errors: RFC 9457 ProblemDetail. Tests: JUnit 5, AssertJ, Mockito, a `@WebMvcTest` per controller, 80% coverage per new file.

### 2c. Classic (mercury) and the expense backend

`M/` = `mercury/js/`. `E/` = `expense/`. **[server]** marks rules found in the expense backend.

**Which expense types can be itemized**

- A type is itemizable when its tile has an `itemizationMosaic`, the list of types allowed as children (`M/common/mosaics/mosaics_api.js:400-401`). Without the setting below such a line is always a parent (`M/data_layer/expense/lineitem/helpers/data_lineitem_itemtype_helper.js:98-100`).
- `usingConditionalHotelItemization` ("Optional Hotel Itemization") makes it all-or-none: the line becomes a parent only once it has a child, and goes back when the last child is removed (`M/data_layer/expense/lineitem/data_lineitem_entity.js:365-472`). Card transactions that already carry children still become parents (`M/data_layer/expense/lineitem/api/data_add_transaction_lineitem_api.js:170-173`).
- **[server]** Pre-approval import marks mosaic-itemized types as parents, and sets parent=false when the setting is on (`E/expense-persistence/src/main/java/com/chromeriver/common/expense/service/implementation/ExpenseReportLineItemTransformerImpl.java:233-238`).

**General rules**

- Remaining = parent `amountSpent` minus the sum of child `amountSpent`, red when not zero (`M/apps/expense/sections/report/lineitem/header/itemizeBreakdown/helpers/expense_lineitem_itemize_breakdown_helper.js:11-60`).
- Saving with a remainder is allowed. The itemize shelf reopens while a remainder exists and the child has no unanswered compliance (`M/apps/expense/sections/report/mediators/expense_add_lineitem_shelf_mediator.js:85-98`).
- **[server]** HC01 is a Violation when a parent has zero children, or the children's `amountSpent` total differs from the parent's: "Amount of expense needs to be fully itemized." (`E/expense-persistence/src/main/java/com/chromeriver/common/expense/ExpenseReportServiceImpl.java:2712-2721, 2917-2947`). No maximum number of children was found.
- **[server]** The parent's reimbursable totals (`amountPayMeV2`, `amountCustomer`, `amountSpentPersonalV2`) are recalculated as the sum of the children (same file `:720-722, 3894-3924`).
- Children inherit: business purpose, currency, the three exchange rates, date, tax country, personal, firm-paid, VAT receipt, matter-client, internal person, add-info, receipt flag, allocations (amounts zeroed), UDAs, and a copy of the parent transaction (`M/data_layer/expense/lineitem/api/data_child_lineitem_api.js:31-113`). Merchant is not inherited. Receipts uploaded on a child attach to the parent (`M/apps/expense/sections/report/lineitem/form/expense_lineitem_form_save_controller.js:807-822`).
- On a child, currency and FX rate are locked; the date is editable but does not refetch FX (behaviors under `M/apps/expense/sections/report/lineitem/form/`).
- Parent edits flow down: changes to transaction, currency/FX, personal/allocations, tax location, receipt/firm-paid, UDAs, VAT or internal person are pushed to all children and saved in bulk (`M/apps/expense/sections/report/lineitem/form/helpers/expense_lineitem_children_save_helper.js:300-459`).
- FX rounding: if spent amounts balance but converted amounts do not, the largest child absorbs the difference (same file `:468-591`).
- Delete: deleting a child recalculates the parent; deleting a parent deletes its children (`M/data_layer/expense/lineitem/api/data_all_lineitems_api.js:191-223`; **[server]** `E/.../service/implementation/ExpenseReportLineItemServiceImpl.java:2001-2049`). **[server]** Delete is allowed only in DRAFT or returned (`:2102-2116`).

**Hotel manual (nightly) itemization**

- The "Recurring" tile in the itemization mosaic opens the nightly form (`M/data_layer/expense/mosaic/helpers/data_expense_mosaic_helper.js:72-74`).
- Nights = check-out minus check-in in days. Zero or less fails with "Please enter valid dates for a stay of at least one night." (`M/apps/expense/sections/report/lineitem/recurring/form/behaviors/fields/expense_lineitem_recurring_form_field_nights_behavior.js:46-62`).
- Lodging per night = room rate + tax1 + tax2 + tax3, saved under one lodging type. Taxes do not become separate children (`.../fields/expense_lineitem_recurring_form_field_recurringAmount_behavior.js:61-96`).
- Extra charges (parking, internet, phone/fax, wireless) are set by the customer's form template. Every non-zero charge creates one child per night, dated check-in + n (`M/apps/expense/sections/report/lineitem/recurring/form/helpers/expense_lineitem_recurring_form_save_helper.js:37-43, 117-134`). Negative amounts are allowed.
- Amounts are entered per night, never split from a total.

**Hotel folio itemization**

- Folio lines arrive as `expenseTransaction.children` or `folioChildren`, from card feeds, email or image memo (Traxo), or a card merged with a Traxo folio (`M/helpers/form/app_form_traxo_transaction_helper.js:42-93`).
- On the parent's first save, one child is created per folio line in one bulk call. Each keeps its own expense type, transaction and vendor, but not the parent's date (`M/apps/expense/sections/report/lineitem/form/expense_lineitem_form_save_controller.js:699-731`; `data_child_lineitem_api.js:223-324`).
- Admin maps folio categories (ROOM-CHARGE, TAX, PARKING, MEAL...) to expense types (`M/products/admin/configuration/assign_expense_types/data/AssignExpenseTypesProps.js:136-187`).
- The parent can only switch to itemizable types (`M/apps/expense/sections/report/lineitem/mosaic/expense_lineitem_mosaic_controller.js:81-86`). A folio cannot be drag-merged onto an existing line (`M/data_layer/expense/expense_transactions/merge_sets/transaction_merge_policy.js:215-222`).

**Compliance on child lines**

- The parent's icon rolls up from its children (`data_lineitem_entity.js:950-1001`).
- Warnings need a comment; Violations take none (`M/products/expense/data/ComplianceEntities.js:90-97, 136-146`).
- Apply to All, when `enableBulkRespondChildCompliance` is on: after a reply on one child, sibling children that are draft or returned and have a Warning with the same `policyId` get the same reply after a confirm dialog, saved in bulk (`M/common/views/ComplianceView.js:1497-1540`; `expense_lineitem_form_save_controller.js:1033-1156`).

**What gates the feature**

- Customer settings: `usingConditionalHotelItemization`, `enableBulkRespondChildCompliance`, `EnableGenAiFolio`, `EnableHotelFolioConsolidation` (`M/products/admin/configuration/feature_management/feature_management_config.js:2465, 836, 2512-2533`).
- Admin permissions: `assignExpenseTypes.readHotelFolio` / `editHotelFolio`.
- LaunchDarkly flags: `hg.expense.mer52945HotelRecurringChildrenIssue`, `hg.mercury.mer53360refactorRecurringSaveFlow`, `hg_expense_mer70248_add_expense_type_search_to_itemization_view`, `hg_mercury_mer75483_folio_line_child_transaction_id_fix`. The Confluence page also names `mer_71808_emburse_sparkle_folio_itemization_1` for AI folio.
- Itemize button by report status (`M/apps/expense/sections/report/lineitem/actionbar/helpers/expense_lineitem_actionbar_template_helper.js:60-300`): Draft, hidden on children and while a queue is active. Returned, shown only if the parent or a child is returned/draft, or the parent's spent and reimbursable totals differ. Submitted, never shown.
- Disabled while PX01 compliance exists. Approvers cannot switch a line to an itemizable type. Itemizable types are excluded from Multi-Add.
- **[server]** Returns 409 if the parent's transaction changed underneath (`E/expense-rest/src/main/java/com/chromeriver/expense/rest/ExpenseReportLineItemV1Controller.java:1951-1968`).

**API calls classic makes**

- Single child: POST (new) or PUT (existing) `/apollo/expenseReports/{hdr}/lineItems/{id}?parentLineItemId=` (`data_lineitem_entity.js:221-274`).
- Bulk children: POST to create, PUT to update, `/apollo/expenseReports/{hdr}/lineItemGroup?parentLineItemId={p}&skipAddInfo=true`. Body `{_class: ...ExpenseReportLineItemGroup, lineItems: [...]}`. Response: child array with `parentStatusValidated` and `updateDate` (`data_child_lineitem_api.js:143-195`).
- Delete: DELETE `/apollo/expenseReports/{hdr}/lineItems/{id}`; the response includes `parentUpdateDate`.
- Compliance: GET `.../lineItems/{id}/complianceItems` returns `{complianceItems, childComplianceResponses}`.
- Folio data: no separate call. It comes inside transactions from `/apollo/expenseTransactions` (`M/data_layer/expense/expense_transactions/transactions/data_transaction_entity.js:605`).
- **[server]** The expense service's equivalent: POST `/v1/expense-report-line-items/{headerId}/lineItemGroup` (`ExpenseReportLineItemV1Controller.java:433-460`).

### 2d. Could not determine

- Whether HC01 actually blocks report submission.
- What happens to unmapped folio lines, and how folio children are built from feeds.
- What GenAI folio consolidation (`EnableHotelFolioConsolidation`) and the `LodgRoomTaxUDA` setting do.
- Any end-user permission names, and any owner versus delegate difference.
- A maximum number of children.
- Apollo's own server rules for `lineItemGroup` and line item save/delete (apollo is not cloned here).
- What contract 2.6.0 contains; the local api-contracts checkout is v2.5.0.
- What `itemizationMosaic` means in enterprise-web beyond its schema.
