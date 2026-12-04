Status: Draft

# Proposal: save several children of an itemized expense in one call

Ticket [MER-74765](https://emburse.atlassian.net/browse/MER-74765). Written on 2026-12-03 against enterprise-web-aggregator `main` at `4b478fe`, api-contracts pull request 46 at `670f7dc`, and Apollo `master` at `3fd046a`.

## Glossary

| Word | Meaning |
| --- | --- |
| **Itemize** | Split one expense into smaller ones. A hotel bill becomes room nights, parking and meals |
| **Parent** | The expense that is split |
| **Child** | One of the smaller expenses under a parent |
| **Aggregator** | The backend the new website calls. Also called EWA. It passes saves on to the old backend |
| **Apollo** | The old website's backend |
| **Expense service** | The service that stores reports and expenses. Apollo calls it, and the aggregator calls it directly for some saves |
| **Contract** | The written description of the aggregator's requests and answers, kept in the `api-contracts` repo. Both sides are built from it |
| **Group save** | Apollo's request that saves several children of one parent |
| **Acting person** | The person the request acts for: the delegate's principal when a delegate is working, otherwise the signed-in user |
| **Update date** | A timestamp on each expense. A save must send the one it loaded, and is refused when someone else saved in between |
| **HC01** | The violation "Amount of expense needs to be fully itemized." |
| **Newer path, older path** | Apollo has two ways of saving an expense, picked by the setting `MercuryCallingExpenseToSaveLine`. The newer one calls the expense service. Which one production runs is not known |

Paths are shortened: `M/` is `src/main/java/com/emburse/enterprise/ewa/` in the aggregator. `ERC` is Apollo's `cr-apollo/src/main/java/com/chromeriver/apollo/controller/ExpenseReportController.java`.

## Acceptance criteria

### From the ticket

Word for word from the description:

- **AC-1** `POST .../children` creates every child under the parent in the path and answers 201 with one result per child, in the order sent.
- **AC-2** When Apollo returns fewer children than were sent, the answer is 207 and each missing child has a status outside 200 to 299.
- **AC-3** `PUT .../children` updates the children listed and answers 200 with one result per child.
- **AC-4** A child whose `updateDate` is stale gets a 409 result with the stored update date. The other children are still saved and the answer is 207.
- **AC-5** A `lineItemId` that is not a child of the parent in the path gets a 404 result and is not sent to Apollo.
- **AC-6** An empty list, or more than 100 children, answers 400 and Apollo is not called.
- **AC-7** `parentId` and `isParent` inside a child are ignored.
- **AC-8** A caller who does not own the report gets 403, never 401. A submitted report answers 409, a deleted one 410, and a report at its line limit 400 with code `MAX_REPORT_LINE_ITEMS_REACHED`.
- **AC-9** An Apollo answer that is 2xx with an error message inside is treated as an error.
- **AC-10** A delegate acting for the report owner can call both endpoints.
- **AC-11** `GET` of a child returns `parentId`. On a parent, and on a line with no parent, it is null.
- **AC-12** Customer preferences return `usingConditionalHotelItemization` and `enableBulkRespondChildCompliance`, false when off or unset.
- **AC-13** The contract conformance test passes with nothing added to `known-drift.txt`.

**AC-4 cannot be met through Apollo's group update.** The ticket's scope says the update sends one call to Apollo's group update. Apollo's answer does not say which child failed. This proposal meets AC-4 another way, described under "Shared decisions". It is the one decision reviewers must make before the update is built (open question 1).

### Aggregator

One decision for each implementation rule in `docs/standards/api-design.md`. Lines marked (derived) add a criterion that is not in the ticket.

- **API-20, contract first.** Nothing is built until api-contracts pull request 46 is merged. The four contract changes this proposal asks for go into that pull request first.
- **API-21, released pin.** The work branch may build against the pull request build of the contract. The merge pins the release that pull request 46 becomes.
- **API-22, drift.** When this ticket is done it has no line of its own in `known-drift.txt`. If someone else moves the contract pin to that release first, they add one dated line for each of the two operations, and this ticket removes them. Whether this ticket's first pull request may carry such lines for its later ones is open question 11.
- **API-23, generated code first.** Both operations are implemented from the interface generated from the contract, with the generated request and answer classes. Their two operation names are added to the list of generated operations in `build.gradle.kts`. The two customer settings use the generated preferences class, as the other settings do.
- **API-24, what the build cannot see.** Checked by hand and by tests: `lineItemId` is null only on a failed create; `title`, `detail` and `updateDate` are null unless they apply; `status` is a number that may take new values; the list holds 1 to 100 children; every error is a problem detail.
- **API-25, input validation.** The report id and the parent id are checked against the shared id pattern. The body is checked for 1 to 100 children. (derived) Each child in a create passes the same checks as the single create, including "at least one allocation", before anything is sent. Each child in an update passes the same checks as the single update. One bad child answers 400 for the whole call, names the child's position, and saves nothing.
- **API-26, dynamic regex.** Not applicable. No pattern is built from input.
- **API-27, permissions and ownership.** No permission key, and the Expense product is required, as the contract says. Before anything is saved: a report of another customer answers 404, and a report the acting person does not own answers 403 with code `NOT_REPORT_OWNER`. The check knows about delegates. (derived) The parent in the path must be an expense on that report, otherwise 404. (derived) A submitted report answers 409 and a deleted one 410 before any child is saved. For the create, Apollo answers this itself. For the update, the aggregator checks it.
- **API-28, errors.** Every error is a typed exception that becomes a problem detail. No upstream body is returned. Apollo's line limit message becomes code `MAX_REPORT_LINE_ITEMS_REACHED`. An Apollo answer to a group create that is not a list of expenses is treated as a failure of the whole call.
- **API-29, logs.** One debug line at entry with the report id, the parent id, the caller's ids and the number of children. No amounts, names or explanation text.
- **API-30, upstream calls.** The controller calls a new service, and the service calls the existing clients. An upstream failure answers 502. The code names what it reproduces: Apollo's `ExpenseReportController` group create (`POST /expenseReports/{headerID}/lineItemGroup`), and for the update the per-child `PUT /v1/expense-report-line-items/{id}` that Apollo's group update runs.
- **API-31, tests.** For each operation: every child saved, some children not saved, each documented error, and a 400. A controller test and a service test, with each new file at 80% coverage.

## Plain summary

Today the new website's backend can save the pieces of a split expense only one at a time, so a ten-night hotel stay would take dozens of separate saves. This work adds two requests that handle many pieces of one expense together: one creates them and one changes them. Each answer says, piece by piece, what was saved and what was not, because the old system underneath saves the pieces one by one and never undoes them. The work also tells the website which expense a piece belongs to, and passes on two company settings the website needs. Afterwards a person entering nightly hotel charges waits for one save, not many, and a support person can see which pieces failed.

## Ticket

- **Key:** MER-74765, "Re-Imagined Experience - [BE] Create and update child line items in one call"
- **Ask:** add the two group endpoints, `parentId` on the line item read, and the two customer settings on preferences.
- **Epic:** MER-90525. Blocked by MER-91638 (design and contract). It covers what MER-76905 and MER-89815 ask for.

## Existing designs

- **The Epic's design**, `notes/mer-90525-itemization/refine.md`, story T2 and the section "The contract". It is still in review.
- **The contract**, [api-contracts pull request 46](https://github.com/Chrome-River/api-contracts/pull/46), a draft.
- **Confluence, [API Pattern](https://emburse.atlassian.net/wiki/spaces/EN/pages/3554934923/API+Pattern)** (version 17, 2025-12-20). The ticket's first description pointed to it.
- **Confluence, [Hotel Folio Itemization](https://emburse.atlassian.net/wiki/spaces/PR/pages/4467032117/Hotel+Folio+Itemization)**, linked from the Epic's other tickets. It names the two Apollo requests this work stands in front of.
- **A spike design, [MER-92455](https://emburse.atlassian.net/wiki/x/boC8PQE)**, not linked to this ticket. It proposes one shared check of report ownership in the aggregator (story MER-95437, not started).
- **An open pull request in the aggregator, number 223** (MER-79895). It adds a way to change a few fields of one expense, and it reworks the service that the single update uses.

Where they disagree, and what this proposal does:

| The other design says | This proposal says | Why |
| --- | --- | --- |
| Refine, decision 1: the aggregator calls Apollo's group save for both create and update | Create calls Apollo's group save. Update runs the aggregator's own single update once per child | Apollo's group update cannot say which child failed, has no owner check, and hangs for 60 seconds on an empty list. Details under "Apollo and the expense service" |
| Refine: "Apollo recalculates the parent once after all the children" | True for Apollo's group update. With this proposal the expense service recalculates the parent as each child is saved | It is what happens today when one child is saved through the aggregator. Whether it holds when children are saved at the same time needs a test (open question 5) |
| API Pattern: its list of status codes has no 207 and no 502 | Both are used | The aggregator already answers 207 for a partly successful bulk delete and 502 for an upstream failure |
| API Pattern: an error is `{status, message}` | An error is a problem detail | It is the aggregator's standard (rule API-28) |
| Spike MER-92455: one shared ownership check for the whole aggregator | This ticket reuses the check the single update has today | The shared check does not exist yet. When it does, both operations switch to it |
| Contract draft: both operations carry two tags | One tag each | The aggregator generates one interface per tag. Every operation it generates today has a single tag |

## Kind

**Both.** What gets saved is parity with the old website. The answer's shape and the checks before saving are standard-setting: Apollo answers 401 for "not the owner", says nothing about a child it dropped, and has no owner check on its group update.

## Scope

**Covered**

- **enterprise-web-aggregator:** the two operations, `parentId` on the single line item read, and the two settings on customer preferences.
- **api-contracts:** four small changes to the draft in pull request 46.

**Not covered**

- Any screen. That is MER-76607, MER-89780 and MER-90666.
- Folio itemization, MER-75607.
- The currency rounding fix, MER-95750.
- Copying the parent's values onto a child, and working out nightly children. The website does both.
- Any change to Apollo or the expense service.
- Refusing children the old website's screen would never create, such as a child under a type that cannot be itemized. Apollo does not check this either (open question 6).

## Shared decisions

1. **One answer shape for both operations:** one result per child, in the order sent, plus three counts.
2. **Create goes through Apollo's group save.** One call. Apollo numbers the children, checks the line limit on its newer path, and recalculates the parent once.
3. **Update does not go through Apollo's group update.** The aggregator saves each child the way its single update does today: the form check, then the expense service. It runs a few children at a time and collects one result per child, as its bulk delete does. This differs from the refine and from the ticket's scope line.
4. **Checks that concern the whole call run first, and they stop everything:** the body, the owner, the report's status, and the parent. After they pass, one child's failure never stops another child.
5. **After a group save the website reads the parent once.** The answer has no expense data.
6. **Words a person reads belong to the website.** `title` and `detail` are for logs and support.
7. **The owner check reads the report header once per call,** not once per child. The same read can supply the report's status.

### Contract

The contract is written. Its source is api-contracts pull request 46, and where this section and that pull request differ, the pull request is right. Parts A and B are copied from the refine so this proposal can be read alone.

#### Changes this proposal asks for in the contract

They go into pull request 46 while it is still a draft.

1. **Add 404 and 422 to the listed values of a child's `status`.** 404: the id is not a child of the parent in the path. 422: the child failed the form check. The field is already open to new values, so this only documents them.
2. **Give the 403 a code.** `NOT_REPORT_OWNER`, as the recall operation has. The 403 already has a second meaning with its own code, `PRODUCT_NOT_ENABLED`.
3. **Say that a report of another customer answers 404.**
4. **Tag each operation once,** with "Line Items".

A child that is not under this parent, in an update:

```json
{ "index": 1, "status": 404, "lineItemId": "1e9a4c7d-62f3-4b08-8a15-0d3c7f2e9b44", "title": "Not Found", "detail": "The line item is not a child of this parent." }
```

A child that failed the form check, in an update:

```json
{ "index": 0, "status": 422, "lineItemId": "7c1d2f0a-3b5e-4a61-9d27-5e8f1c4b6a90", "title": "Unprocessable Content", "detail": "Business purpose is required." }
```

Not owning the report, for the whole call:

```json
{ "type": "about:blank", "title": "Forbidden", "status": 403, "detail": "You are not permitted to change line items on this expense report.", "properties": { "code": "NOT_REPORT_OWNER" } }
```

#### A. Examples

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

#### B. Field tables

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

A child's `status` is an **extensible** set. Values today: 200 (updated), 201 (created), 404 (not a child of this parent), 409 (changed since it was loaded), 422 (failed the form check) and 502 (not saved). The website must accept a value it does not know and treat anything outside 200 to 299 as not saved.

The whole call's error `code` is an **extensible** set. Values today: `MAX_REPORT_LINE_ITEMS_REACHED`, `NOT_REPORT_OWNER` and `PRODUCT_NOT_ENABLED`. The website must accept an error with a code it does not know, or with none.

#### C. Decisions a reviewer could question

1. **Every child sent gets a result, saved or not.** A child that failed to be created has no id, so the website matches results by `index`.
2. **A whole-call check stops everything; a child's failure stops nothing else.** Apollo and the expense service save children one by one and cannot undo a saved child.
3. **`children` and `results` are always lists,** even for one child. `status` is one number per child.
4. **An unknown `status` means "not saved".** See part B.
5. **The shape follows the aggregator's bulk delete:** results under `data`, counts under `meta`. Two differences. It adds `index` and `updateDate`. And when every child is saved it still answers with a body (201 or 200), where bulk delete answers 204 with none, because the website needs the new ids.
6. **Results carry no expense data.** The parent's amounts, its violations and every child's update date change, and one read of the parent returns all of it.
7. **A child that Apollo dropped from a create is reported as 502 with no reason.** Apollo gives none.
8. **Update replaces each child in full.** Whether it should take a list of field changes for each child is open question 8.
9. **A submitted report answers 409 here, and 410 on the single create and update.** The 409 follows Apollo's group create. The 410 is what the contract already says for the single operations. Open question 9 asks whether to keep the difference.

## Apollo and the expense service

Read only. Nothing here changes. Read through a subagent on 2026-12-03, and none of it was run.

### Today

**Group create,** `POST /apollo/expenseReports/{headerID}/lineItemGroup`

- The body is an object with one property, `lineItems`, holding the children (`ERC:3671`).
- With `parentLineItemId` set, Apollo gives each child the parent's line number and the next free number under it (`ERC:4183-4203`).
- The acting person must own the report. If not, the answer is 401 "Authentication failed." (`ERC:3667`; `cr-apollo/.../authorization/aspect/ExpenseAuthorizationAspect.java:53-56,96-127`).
- A deleted report answers 410 and a submitted one 409, before any child is saved (`ERC:3731-3734`).
- Success is 200 with a plain list of the saved children (`ERC:3669,3920`).
- On the newer path each returned child carries `orderInGroup`, its position in the request (`ERC:4196,3913`). On the older path it is always 0, and only the numbering under the parent shows which child is missing (`ERC:3989-3996`).
- **What happens when one child fails depends on a setting and a flag:**
  - Older path: the child is skipped, and the answer is still 200 with the others (`ERC:4019-4039`).
  - Newer path with the flag `mer71121NotSkipComplianceCheck` on: the same (`ERC:3793-3802`).
  - Newer path with the flag off: the whole call fails, and children already saved stay saved (`ERC:3807-3823,3921-3929`). The failure can arrive as HTTP 200 with an error object in place of the list.
- **The line limit** answers 400 with the message `expense_app.max_report_line_items_reached` (`ERC:4159-4166`). It runs only on the newer path. The older path has no limit, and the expense service skips its own check for a group create (`ERC:3753,3792`).
- The expense service refuses a child with no allocation, with a 400 that has no body (`expense/expense-rest/.../ExpenseReportLineItemV1Controller.java:289-292`). Depending on the path, Apollo then drops that child or answers 500 for the whole call.
- After every child is saved, Apollo recalculates the parent's amounts and its "not fully itemized" result (`ERC:3834-3846`).

**Group update,** `PUT /apollo/expenseReports/{headerID}/lineItemGroup`

- **No owner check** (`ERC:4221`), no check of the report's status, and no line limit.
- **An empty list never gets an answer** on the newer path. The request ends when the 60-second timeout does (`ERC:4260,383`).
- **Newer path: one failing child fails the whole call** (`ERC:4272-4279,4336`). For a stale update date the answer is 409 with only the stored date. It does not say which child. Children already saved stay saved, and the parent is not recalculated.
- **Older path: a failing child is skipped** and the answer is 200 with the others, with no reason (`ERC:4373-4379`).
- Behind it, each child is one `PUT /v1/expense-report-line-items/{id}` to the expense service, 15 at a time (`ERC:4279`). The expense service is where a stale update date is refused, with the stored date in its answer.
- After every child is saved, Apollo recalculates the parent once (`ERC:4291-4303`).

**Reading a child**

- Apollo's expense has a `parentId`, stored in its own column and written into the JSON (`expense/expense-data/.../ExpenseReportLineItem.java:553,1565-1567`). One of Apollo's two read paths passes it through. The other was not confirmed (open question 3).

### Proposal

No change. Three of the points above are weaknesses in the old backend: the missing owner check on the group update, the request that hangs on an empty list, and the missing line limit on the older path. The aggregator's own checks cover the first two for callers of the new API.

### Risks

1. **Two paths and a flag decide how a failed child shows up,** and nobody on this project knows which production runs (open question 2). The aggregator has to handle all three.
2. **The line limit is not enforced on the older path.** If production runs it, a group create can pass the limit.

## Aggregator

### Today

**Creating one expense**

- The controller calls the Apollo client directly. There is no service in between (`M/expense/controller/ExpenseReportController.java:1369-1402`).
- It checks the body by hand, including "at least one allocation" (`:1873-1898`). It does not check who owns the report or the report's status. Apollo does.
- The request already takes a parent id. It goes into Apollo's body and into the query as `parentLineItemId` (`M/expense/LineItemCreateMapper.java:154-155`; `M/expense/ApolloExpenseClient.java:486-488`).

**Updating one expense**

- `M/expense/LineItemUpdateService.java:70-106` runs, in order: the form check, which answers 422 with the fields to fix; the owner check; a check of guest rows; then the save.
- The save goes to the expense service, not to Apollo (`M/expense/client/ExpenseLineItemClient.java:111-156`). It reads the stored expense first and fills in simple fields the request left out (`M/expense/LineItemUpdateMapper.java:225-252`). It passes the parent id on as `parent-lineitem-id`.
- A stale update date comes back from the expense service as 409, and the aggregator adds the stored date to its answer (`M/errors/ExternalServiceErrorHandler.java:146-148,220-240`).

**The owner check**

- `LineItemUpdateService.verifyOwnership` (`:114-133`). Another customer's report answers 404, and another person's answers 403. It uses the delegate's principal when there is one.
- It reads two fields of the report header from the expense service (`M/expense/client/ReportHeaderOwnership.java`; `M/expense/client/ExpenseReportHeaderClient.java:74-97`).
- It is used in one place. Rule API-27 names it as the example to follow.

**Operations that already answer one result per item**

- Deleting several expenses: `M/expense/LineItemBulkDeleteService.java:52-99`. It checks the caller once, runs one Apollo delete per id on a shared pool, and keeps the results in request order with three counts. The controller answers 204 when nothing failed and 207 otherwise (`ExpenseReportController.java:1191-1214`). The list is limited to 100 (`M/validation/InputConstraints.java:65`).
- Editing several expenses: always 200 with two lists of ids. It is the only call to Apollo's `lineItemGroup` today, a `PATCH` (`M/expense/ApolloExpenseClient.java:196-219`). Nothing calls the `POST` or the `PUT`.

**Talking to Apollo**

- The acting person goes to Apollo as `person-id` (`M/apollo/ApolloClientSupport.java:102-120`).
- An Apollo 401 is passed on as 401 "Upstream authentication failed." (`M/errors/ExternalServiceErrorHandler.java:269`). Nothing turns "not the owner" into 403.
- Among the calls to Apollo, only the deletes look for an error inside a 200 answer. They also map Apollo's message keys to statuses from a table (`ApolloExpenseClient.java:137-154,862-930`).
- `MAX_REPORT_LINE_ITEMS_REACHED` appears nowhere in the repo.

**Reading an expense**

- `M/expense/LineItemDetailMapper.java:80-126` maps Apollo's `parent` to `isParent` and its `children` to `childLineItems`. Nothing reads a parent id.

**Customer preferences**

- The controller and service are built from the generated code (`M/expense/controller/CustomerPreferencesController.java:21-36`; `M/expense/service/CustomerPreferencesService.java:27-43`).
- The aggregator already reads `usingConditionalHotelItemization` from customer-service and does not return it (`M/expense/dto/CustomerExpensePreferences.java:25`). It does not read `enableBulkRespondChildCompliance`.
- `enableEmburseAssurance` is returned as false when customer-service leaves it out (`CustomerPreferencesService.java:41`). The two new settings follow it.

**The contract in the build**

- The pinned contract is 2.12.0 (`gradle/libs.versions.toml:20`). It has none of this ticket's changes.
- The build generates one interface per tag, and only for the operations named in a list (`build.gradle.kts:229-237`). An operation not in the list gets no generated method.
- Each generated interface has one controller: the line item notes controller has the "Line Items" interface (`M/expense/controller/LineItemNotesController.java:48`), and the report notes controller has the "Expense Reports" one (`M/expense/controller/ExpenseReportNotesController.java:58`).
- A test compares what the aggregator serves with the contract. Accepted differences are listed in `contract/known-drift.txt`, which has one entry today.
- A branch may build against a pull request build of the contract, and must pin a release before merging (`contract/README.md:95-102`).

Read from the code and not run: every statement above.

### Proposal

It ships as three pull requests, each of the size `AGENTS.md` asks for.

**Pull request A: what the website reads**

1. **A child says who its parent is.** The single read returns `parentId`, taken from Apollo's `parentId`. It is null on a parent and on an expense with no parent.
2. **Two settings on customer preferences.** `usingConditionalHotelItemization` is already read and is now returned. `enableBulkRespondChildCompliance` is read from the same customer-service answer and returned. Each is false when customer-service leaves it out.
3. **The contract pin moves** to the release with this ticket's contract.

**Pull request B: create several children**

4. **A new service checks the whole call first.** In order: the body (1 to 100 children, each passing the single create's checks); the report's owner, from one read of the report header; the parent, from one read of the parent expense. Any failure answers for the whole call and saves nothing.
5. **It builds each child the way the single create does,** sets the parent from the path whatever the child says, and sends them to Apollo's group save in one call.
6. **It turns Apollo's answer into one result per child.** A child Apollo returned is 201 with its id. A child Apollo did not return is 502, "not created". Children are matched to their place in the request by `orderInGroup`, and on Apollo's older path by their number under the parent.
7. **All created answers 201. Any missing answers 207.**
8. **It recognises these whole-call answers from Apollo.** A submitted report (409) and a deleted one (410), which Apollo answers before it saves any child. The line limit message, which becomes 400 with code `MAX_REPORT_LINE_ITEMS_REACHED`. A 200 that is not a list, which becomes 502. Anything else that fails becomes 502 with a detail that says some children may be saved.
9. **The controller is the generated one for "Line Items".** It only reads the request and returns the answer.

**Pull request C: update several children**

10. **The same whole-call checks run first, plus the report's status,** because nothing downstream answers it for the whole call (open question 10). The parent read also gives the list of its children.
11. **A child that is not under this parent gets a 404 result** and is not saved.
12. **Every other child is saved the way the single update saves one:** the form check, then the expense service with the parent's id. The owner is not checked again for each child.
13. **A few children are saved at a time,** and each result keeps its place in the request. The number is set after the test in open question 5.
14. **Each child's outcome becomes its result.** Saved is 200. A stale update date is 409 with the stored date. A failed form check is 422. An upstream failure is 502.
15. **All saved answers 200. Any failure answers 207.**

### Risks

1. **This design differs from the ticket and the refine** for the update. If reviewers prefer Apollo's group update, AC-4 has to change and so does the contract (open question 1).
2. **Saving siblings at the same time.** Each child's save makes the expense service recalculate the parent. Apollo saves 15 at a time and then recalculates the parent once more. Without that last step, two saves that finish together could leave the parent's amounts wrong. A test decides how many run at a time, and whether a last recalculation is needed (open question 5).
3. **Time.** One hundred children saved a few at a time is slow. The website reads the parent afterwards either way.
4. **Pull request 223** reworks the service the single update uses. Whichever merges second has to follow the other.
   - **The contract test and three pull requests.** Pull request A moves the contract pin. The contract test then fails for the two operations that B and C have not built yet, and rule API-22 allows a drift line only for someone else's unbuilt change (open question 11).
5. **The generated interface.** The line item notes controller already implements the "Line Items" interface. The two new methods have to live in that same controller, or it has to be renamed, or the operations need their own tag. This was not tried with a build (open question 4).
6. **Matching children on Apollo's older path** relies on the numbering under the parent. If two people itemize the same parent at the same moment, the match can be wrong. The website's read of the parent afterwards shows the truth.
7. **No rule stops a wrong child.** A child in another currency, or under a type that cannot be itemized, is saved. The website prevents it for people. The AI widget calls the API without the website (open question 6).

## api-contracts

### Today

- The two operations are on the draft branch, each with the tags "Expense Reports" and "Line Items" (`contracts/web-aggregator/expense-reports.yaml:3115,3365`).
- A child's `status` lists 200, 201, 409 and 502 (schema `ChildLineItemResult`, `expense-reports.yaml:6567`).
- The 403 on both operations has no code. Recall's 403 has `NOT_REPORT_OWNER` (`expense-reports.yaml:2662`).
- Every operation the aggregator generates code for has one tag, for example `createLineItemNote` (`expense-reports.yaml:2204`) and `createExpenseReportNote` (`:553`).
- Deleting several expenses answers with the same `data.results` and `meta` shape (schema `LineItemBulkDeleteResponse`, `expense-reports.yaml:5068`).
- The single create and update answer 410 for a submitted report (`expense-reports.yaml:1723,1988`). The two new operations answer 409.
- The two settings are on the preferences answer (`contracts/web-aggregator/customers.yaml:131-139`).
- Every error uses the shared problem detail, whose `properties` object carries `code` (`schemas/ProblemDetail.yaml:16`).

### Proposal

1. Make the four changes listed under "Changes this proposal asks for in the contract". All of them add to a draft, so the pull request stays non-breaking.

### Risks

1. **The update operation may still change.** If open question 1 goes the other way, its per-child 409 has to go. If open question 8 does, its body changes.

## Alternatives considered

| Alternative | Why not |
| --- | --- |
| Update through Apollo's group update, as the refine says | It cannot say which child failed. On one path a failing child fails the whole call after others are saved, and on the other it is skipped without a word. It has no owner check, and it hangs on an empty list |
| Create by running the single create once per child | Each call takes the next free number under the parent, so they cannot run at the same time, and a long stay would be slow. Apollo's group create numbers every child in one call and recalculates the parent once |
| All or nothing | Neither Apollo nor the expense service can undo a child that is saved |
| Return the saved expenses in the answer | The parent changes too, and the website needs it. One read of the parent returns everything |
| Have the aggregator count lines to enforce the limit itself | It would need the whole report for each call. Apollo checks it on its newer path. Worth doing if production runs the older path (open question 2) |
| Wait for the shared ownership check from the spike | It is not started. The existing check does the same thing for these two operations |

## Open questions

| # | Question | For | Surface | Blocking |
| --- | --- | --- | --- | --- |
| 1 | Build the update by saving each child through the aggregator's own single update (this proposal), or by calling Apollo's group update (the refine and the ticket)? With Apollo's, AC-4 cannot be met and the contract's per-child 409 has to go | Engineering | aggregator, api-contracts | Yes, for pull request C and for the update in the contract |
| 2 | Which of Apollo's save paths does production run (`MercuryCallingExpenseToSaveLine`), and is the flag `mer71121NotSkipComplianceCheck` on? | Engineering | aggregator | Not for starting. It decides which failure cases can happen and whether the line limit is checked |
| 3 | Does reading a child return its parent's id on both of Apollo's read paths? One was confirmed in the code | Engineering | aggregator | AC-11 |
| 4 | Which single tag do the two operations carry, and which controller implements them? | Engineering | api-contracts, aggregator | The contract pull request |
| 5 | When several children of one parent are saved at the same time, are the parent's amounts and its HC01 right afterwards? How many can run at once? | Engineering | aggregator | Sign-off of pull request C |
| 6 | Should the aggregator refuse a child the old website's screen would never create: under a type that cannot be itemized, of a type not in the parent's list, or in another currency? | Product and engineering | aggregator | No. It matters before the AI widget uses these operations |
| 7 | Is 100 children per call the right limit? A 30-night stay with four charges is 120 | Engineering | aggregator, api-contracts | No |
| 8 | Should the update take a full body for each child, or a list of field changes for each child? | Engineering | api-contracts, aggregator | The update in the contract |
| 9 | A submitted report answers 409 on the two new operations and 410 on the single create and update. Keep the difference? | Engineering | api-contracts | No |
| 10 | Does the report header that the owner check reads also give the report's status? The aggregator keeps only two of its fields today | Engineering | aggregator | The 409 and 410 for the update. Otherwise each child would report it |
| 11 | Pull request A moves the contract pin before B and C build the two operations, so the contract test fails. Allow two dated lines in `known-drift.txt` that B and C remove, or ship the ticket as one pull request? | Engineering | aggregator | Pull request A |

## Definition of done

**api-contracts**

- Pull request 46 has the four changes, passes lint and the breaking-change check, is approved by a contract owner other than its author, and is merged and released.

**Aggregator**

- AC-1 to AC-13 pass, with AC-4 as written only if open question 1 is answered as proposed.
- Each line under "Acceptance criteria, Aggregator" holds.
- A caller who does not own the report gets 403 with code `NOT_REPORT_OWNER` from both operations, and a caller from another customer gets 404. Neither reaches Apollo or the expense service's save.
- A group create with a child that has no allocation answers 400 and saves nothing.
- A group create that Apollo answers with fewer children than sent answers 207, with the right children marked.
- A group create at the line limit answers 400 with the code.
- A group update with one stale child answers 207: that child is 409 with the stored date, and the others are 200 and saved.
- After a group update of several children, the parent's amounts equal the sum of its children.
- The contract test passes with no new line in `known-drift.txt`, and the build is pinned to a released contract.
- The pull requests name the Apollo method they reproduce, as rule API-30 asks.

## Suggested sequencing

1. **api-contracts first.** The four changes go into pull request 46. Open questions 1, 4 and 8 are answered before it is marked ready, because each can change the contract.
2. **Aggregator pull request A,** as soon as the contract is released. It is small, and the website needs the setting for its parent rule (MER-76607).
3. **Aggregator pull request B,** the group create. The website's nightly charges wait for it.
4. **Aggregator pull request C,** the group update. "Children follow the parent" and "apply to all" (MER-89780) wait for it.

Open question 2 should be asked now. Its answer takes a look at production settings and removes one or two of the three failure cases.
