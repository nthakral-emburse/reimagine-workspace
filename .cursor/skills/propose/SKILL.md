---
name: propose
description: Given a Jira ticket, read the actual code across every repo the ticket touches, then write one reviewable proposal. Never creates Jira issues. Never writes product code.
---

# propose

## Input

A Jira key, a Jira URL, or a feature described in plain language.

## Hard rules

- Do not create, edit, or transition Jira issues.
- Do not write product code. The only file you produce is `notes/<ticket-id>/proposal.md`, where
  `<ticket-id>` is the lowercased Jira key (e.g. `notes/mer-81951/proposal.md`). The review and
  handoff for the same ticket go in the same folder. The one exception is the Epic's
  `classic.md`: you add the answers to questions it did not cover (see "Reading classic").
- `repos/classic/` is read-only. Never stage an edit there.
- The ticket says what someone wants. Only the code says what exists. Never describe
  current behavior from the ticket text.
- Do not make a recommendation about a repo you have not read. Saying "out of scope"
  is fine. Saying "the web app will do it this way later" without having opened the
  web app is not.
- Write the whole document in plain language, not just the summary. A reader who does
  not write Java or React must be able to follow every section. Do not invent nouns
  like "factory", "producer", or "envelope". If a technical term is unavoidable, list
  it in a short glossary at the top of the document.

## Where the code lives

- `repos/reimagine/enterprise-web-aggregator` — Java aggregator (EWA)
- `repos/reimagine/enterprise-web` — React SPA
- `repos/classic/mercury`, `repos/classic/apollo` — current production behavior, read-only

## What `/refine` already did

`/refine` runs once for the Epic. You run once for one ticket. Do not repeat its work.

| | `/refine` did this for the Epic | You do this for the ticket |
| --- | --- | --- |
| Classic | Read the classic code for the whole Epic and saved it in `notes/<epic-id>/classic.md` | Read `classic.md`. Ask `classic-reader` only what the file does not answer for this ticket |
| Reimagine | Took a short look at each repo, enough to split the work. It is in `refine.md` under "Reimagine architecture today" and "Each repo today" | Read the code this ticket changes, in full (step 4). Start from those two sections. Where the code differs from them, the code is right |

A ticket with no refined Epic has neither file. Then you do the reading yourself, for this
ticket only.

## Reading classic

Do not read classic files in this conversation. Classic is read only through the
`classic-reader` subagent.

### Use the Epic's `classic.md`

Follow these steps in order, before dispatching anything:

1. **Find the Epic folder.** It is the folder under `notes/` whose `refine.md` lists this
   ticket's key in its ticket table, or whose name starts with the lowercased key of the
   ticket's parent Epic.
2. **Look for `classic.md` in it.** If there is no Epic folder, or no `classic.md` in it,
   go to "When there is no `classic.md`" and skip the rest of this list.
3. **Read `classic.md` in full.**
4. **Check whether classic changed since the file was written.** "What was read", at the
   top of the file, gives the commit of each classic repo on the day it was read.
   `mani run shas` prints the commit of each repo today. For each repo:
   - The two commits are the same: the repo has not changed. Use what the file says.
   - The two commits differ: the repo was updated after the file was written, so a
     statement in the file may be out of date. Ask `classic-reader` one question: which
     of the files listed under "Findings" changed between the two commits? Have it read
     those files again, and no others. If none of them changed, use what the file says.
5. **List what this ticket needs to know about classic,** one line per question. Mark
   each line with one of these, and do what its row says:

   | Mark | When | What you do |
   | --- | --- | --- |
   | Answered | A part of `classic.md` answers it | Use it. Do not ask `classic-reader` |
   | Not answered | The file says nothing about it | Ask `classic-reader` this one question |
   | Could not determine | The file lists it under "Could not determine" | Do not ask again. `/refine` already looked, and the code did not answer it. Add it to the proposal's open questions with what the file says would settle it |

   If no line is marked "Not answered", dispatch nothing.
6. **Add what you learned to `classic.md`:** the new cited lines under "Findings", a
   correction where step 4 found that the code differs from the file, and a row in "What
   was read" with today's date, the commit and this ticket's key. Change nothing else in
   the file.
7. **In the proposal, point to `classic.md`.** Name the part that holds each classic rule
   this ticket depends on. Do not copy the file.

### When there is no `classic.md`

`/refine` writes `classic.md`. When the file is missing, `/refine` has not been run for
this Epic, or it was run before it wrote this file.

1. **The ticket has a parent Epic:** stop. Tell the person that the Epic has no
   `classic.md` and that `/refine <epic-key>` writes it. Go on only if they tell you to
   continue without it.
2. **The ticket has no Epic, or the person told you to continue:** dispatch
   `classic-reader` once per classic repo, for this ticket only, and work from its
   report. Brief it with the feature and any known entry points from
   `notes/survey/mercury-routes.csv`. Do not write a `classic.md`. Only `/refine` creates
   that file.

### How to brief `classic-reader`

This applies to every dispatch, with or without a `classic.md`.

Ask it for RULES, not screens: what determines each status, count, or label; what is
excluded; what is gated by a permission or feature flag. Every claim it returns carries
a file path and line number — claims it cannot cite come back under "Could not
determine", and those become open questions, not assertions.

`repos/classic/` is excluded from indexing, so semantic search will not reach it. The
subagent greps and opens files by path.

## Steps

### 1. Load the ticket
Fetch summary, description, acceptance criteria, constraints, out-of-scope, linked issues.
If Jira is unreachable, say so and ask for the ticket body. Do not guess.

Also fetch every linked ticket (blocked-by, duplicates, related). Step 2 will read
any design pages linked from these tickets.

### 2. Find existing designs — required before writing anything
Read every Confluence link and remote link attached to the ticket and its linked
issues (blocked-by, duplicates, related). Do not search Confluence broadly — the
relevant pages are already referenced in the ticket if they exist.

If a design page exists:
- Read it fully.
- Note where it agrees and where it conflicts with what the code says.
- The proposal must explicitly reconcile the two. Do not silently adopt one or ignore
  the other. State the conflict, state which side this proposal takes, and say why.

If no design page is linked, say so in one line and continue.

### 3. List the surfaces
Name every repo the ticket touches. Most tickets touch both EWA and enterprise-web.

### 4. Survey every surface — required
For each surface, document what exists **today**: what is built, what patterns are
already in use, what is missing.

Cite real file paths from that surface's own repo. Three or more per surface.
A section with no citations from its own repo means the step was skipped.

Sequencing is decided later, in step 6. You may recommend one surface goes first.
You may not skip surveying a surface because you plan to sequence it later.

For classic, the Epic's `classic.md` is the survey. Follow "Reading classic": reuse the
file, and dispatch `classic-reader` only for what it does not answer.

The reimagine repos are always read from the code, because they change every day. When
the Epic has a `refine.md`, start from its "Reimagine architecture today" and "Each repo
today" sections, then open the files this ticket changes. Where the code differs from
`refine.md`, the code is right.

To learn a repo quickly: read its `AGENTS.md` and `.cursor/rules/*.mdc` first, then
confirm against source. Rules describe intent; source describes reality.

### 5. Decide: parity or standard-setting
Say which this ticket is.

- **Parity** — mercury's behavior is the target. Match it.
- **Standard-setting** — mercury is an inventory of what can happen, not a model to
  copy. Error handling, loading states, and validation are usually this. Use the
  Epic's `classic.md`, or the `classic-reader` report when there is none, to learn what can
  fail; do not carry their presentation forward.

### 6. Write `notes/<ticket-id>/proposal.md`

- **Status** — the first line of the file is exactly `Status: Draft`. Only a person changes it, to
  `Status: Approved — <name>, <date>`. Implementation does not start without that line, and
  `/pr-review` reports a PR whose proposal is not approved.
- **Acceptance criteria** — the ticket's criteria verbatim as `AC-1`, `AC-2`, … Then, per surface,
  the groups below. Every group has at least one line: a criterion someone can check, or
  `Not applicable — <reason>`. Mark each criterion that is not in the ticket text `(derived)`. Do
  not renumber after approval, because `/pr-review` checks the PR against these ids.
  - aggregator: one decision per implementation rule `API-20` to `API-31` in
    `repos/reimagine/enterprise-web-aggregator/docs/standards/api-design.md`, named by the rule. For
    example: `API-27: needs expense:report:recall; a report from another customer returns 404`.
  - enterprise-web, using `docs/architecture/permissions.md` and `docs/architecture/page-awareness.md`
    in that repo:
    - `AC-PERM-n`: what is gated, and by which `PERMISSION_KEYS` entry; what a user without the
      key sees (hidden, disabled with a reason, or a no-access state); what shows while
      permissions load, and when that request fails (fail closed)
    - `AC-A11Y-n`: for each new or changed control and state, its accessible name and role,
      keyboard use, visible focus, where focus goes when content opens or closes, and how async
      results and errors are announced
    - `AC-CTX-n`: for each screen added or changed, what the AI widget's screen context
      registers. It exposes only actions the user can perform, registers nothing a permission
      hides, and the Registered Pages Reference table in `page-awareness.md` is updated.
- **Plain summary** — five sentences. No framework names, no file paths, no acronyms.
  What is broken today, what changes, what a user or support person notices afterward.
  Written for someone who has never opened either repo.
- **Ticket** — key, title, one-line ask
- **Existing designs** — one paragraph. Name any Confluence pages or prior proposals
  found in step 2. If there are conflicts with this proposal, name each conflict
  explicitly: what the other design says, what this proposal says, and why.
- **Scope** — surfaces covered, and explicitly what is out
- **Shared decisions** — anything both surfaces must agree on: response shapes, status
  codes, who owns user-facing text, correlation ids. Stated once, here.

#### API contract rule — required whenever the ticket introduces or changes an endpoint

Every new or changed endpoint must include a **Contract** subsection inside Shared
decisions. The contract must contain all three parts below. Prose descriptions of
shape are not enough — the example is the contract.

**Part A — JSON examples.** One example per distinct response case:
- Success with failures (the main case)
- Success with nothing wrong (empty result)
- Every error status the endpoint can return

Use realistic values in every example. No `"string"` placeholders, no `123` IDs.

**Part B — Field table.** One row per field, immediately after the examples:

| Field | Type | Nullable | Description |
| --- | --- | --- | --- |

For every field whose values come from a fixed set, add one of:
- **Strict enum** — the set is closed; the consumer may reject unknown values. List
  all values. Both server and consumer should use a closed enum type.
- **Extensible enum** — the set grows as new cases are added; a new value is not a
  breaking change. List the known values today. The consumer must treat unknown values
  gracefully (fall back to a default or ignore). Do not use a closed enum type on the
  consumer side.

**Part C — Non-obvious shape decisions.** For every choice in the contract that a
reasonable person could question, state it as a numbered decision with a one-sentence
rationale. Decisions that must always be explicit:
- Whether passing entities appear in the response or are omitted
- Whether a failure in one section (e.g. header) stops processing another (e.g. line items)
- Whether a field is a singular value or an array, and why
- What the consumer must do with an unknown enum value
- Whether the same shape is shared with other endpoints (e.g. save endpoint errors)

These are the decisions that cause the most review back-and-forth if left implicit.

Then for **each** surface:
- **Today** — what exists, with file paths from that repo
- **Proposal** — a numbered list of the actual changes, in plain sentences. Each item
  says what changes and what it means for a user. No invented nouns.
- **Risks**

Then once, at the end:
- **Alternatives considered** — and why not
- **Open questions** — numbered, each tagged with its surface and blocking or not.
  Include any product or UX decisions the contract shape depends on that have not been
  answered. Examples: "should passing entities appear in the response?",
  "should a header failure stop line item checks?". Tag each as blocking or not.
- **Definition of done** — testable statements, tagged by surface
- **Suggested sequencing** — which surface goes first and why. Every slice named here
  must already have its own surveyed "Today" section above.

### 7. Pre-flight
This is your own pass before writing. It is not an approval. Confirm each line; if any
fails, go back.

- Every surface in scope has a "Today" section citing three or more files from its
  own repo
- No recommendation mentions a surface that has no "Today" section
- Every surface in scope has its acceptance criteria groups, each with at least one line
- Every open question names its surface
- The plain summary contains no jargon
- Every new or changed endpoint has a concrete JSON example for every response case
- Every field in the contract has a row in the field table
- Every enum field is marked strict or extensible, with all known values listed
- Every non-obvious shape decision is stated explicitly with a rationale
- Any Confluence or prior design found in step 2 is named, with conflicts called out
- If the Epic has a `classic.md`, it was read before anything was dispatched,
  `classic-reader` was asked only the questions marked "Not answered", and the answers
  were added to the file
- If the Epic has no `classic.md`, the person was told and said to continue without it,
  or the ticket has no Epic

### 8. Stop
Print the file path and the plain summary. Then print:

> **If this proposal introduces or changes an endpoint:** run `/contract <note-id>` next.
> It will translate the Contract section above into OpenAPI YAML and add it to the right
> domain file in `api-contracts`. Merge that PR before starting any implementation.

The document is approved only when a person changes its first line to
`Status: Approved — <name>, <date>` — never because your own pre-flight passed. Never write that
line yourself. Say plainly that it is awaiting review.

Do not offer to implement. Do not open tickets. Wait.
