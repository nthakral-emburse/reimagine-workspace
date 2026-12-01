# reimagine-workspace

This is the coordination workspace for the **enterprise-web reimagine project** — migrating the classic Mercury/Apollo frontend stack to the reimagine `enterprise-web` + `enterprise-web-aggregator` stack.

It does **not** contain application code. Instead it holds:

- **`mani.yaml`** — manifest of all repos (classic + reimagine), used to clone and manage them in one place
- **`notes/`** — per-ticket proposals, refinements, and survey findings
- **`tools/`** — scripts for generating the manifest and enforcing read-only guards on classic repos
- **`.cursor/`** — AI agent rules, skills, and hooks for this workspace
- **`CLAUDE.md`, `.claude/`** — the same setup for Claude Code. Skills are linked from `.cursor/`. The rules and the `classic-reader` agent are copies (Claude Code can't read `.mdc`), so when you edit one in `.cursor/`, update the copy listed in `CLAUDE.md`.

Cloned repos live under `repos/` (git-ignored; managed by mani).

---

## Prerequisites

| Tool | Install |
|------|---------|
| [mani](https://manicli.com) | `brew install mani` |
| Git | already on your machine |
| SSH access | to `github.com/Chrome-River` and `github.com/nthakral-emburse` |

---

## First-time setup

### 1. Install mani

```bash
brew install mani
```

Verify:

```bash
mani --version
```

### 2. Clone this workspace

```bash
git clone git@github.com:nthakral-emburse/reimagine-workspace.git
cd reimagine-workspace
```

### 3. Clone all repos

`mani sync` reads `mani.yaml` and clones every project into the right place under `repos/`.

```bash
mani sync
```

This will clone ~270 repos. It runs in parallel (12 forks) so it's fast, but expect it to take a few minutes on a fresh machine.

> **Tip:** To sync only the reimagine repos (much faster):
> ```bash
> mani sync --tags reimagine
> ```
>
> To sync only the classic core repos:
> ```bash
> mani sync --tags core
> ```

### 4. Lock classic repos against accidental pushes

```bash
mani run lock-readonly
```

This sets `DISABLED-READ-ONLY` as the push URL on every classic repo so you can't accidentally push to them.

---

## Day-to-day commands

```bash
# See all projects and their paths
mani list projects

# See all available tasks
mani list tasks

# Run a task across all repos
mani run <task-name>

# Run a task on a specific tag group
mani run <task-name> --tags reimagine
mani run <task-name> --tags classic

# Run a task on a single project
mani run <task-name> --projects enterprise-web
```

### Built-in tasks

| Command | What it does |
|---------|-------------|
| `mani run shas` | Prints the current HEAD commit SHA for every classic repo (used to anchor findings to a point in time) |
| `mani run lock-readonly` | Disables push URLs on all classic repos |
| `mani run check-readonly` | Confirms the push URL is disabled on all classic repos |

---

## Repo layout

```
reimagine-workspace/
├── mani.yaml              # Repo manifest — do not hand-edit; edit repos.txt instead
├── repos.txt              # Source of truth for repo names, URLs, and status (core/reimagine/unknown)
├── tools/
│   ├── gen_manifest.py    # Regenerates mani.yaml from repos.txt
│   ├── extract_mercury_routes.py
│   └── hooks/
│       └── deny_classic_writes.py   # Hook that blocks writes to repos/classic/
├── notes/
│   ├── survey/            # Architecture and feature-parity survey docs
│   └── mer-*/             # Per-ticket proposals and refinements
└── repos/                 # Git-ignored; populated by `mani sync`
    ├── classic/           # READ ONLY — do not edit
    └── reimagine/         # Active development repos
        ├── enterprise-web
        ├── enterprise-web-aggregator
        ├── api-contracts
        ├── qa-automation
        └── qa-enterprise
```

---

## AI agent skills

This workspace ships six agent skills. Four cover the feature-planning-to-contract workflow, `/triage` covers bugs, and `/pr-review` checks the code that follows. They work in both Cursor and Claude Code: type the skill name in the Cursor chat or at the Claude Code prompt. Edit them in `.cursor/skills/`; `.claude/skills/` only links there.

### `/scope` — Feature request → proposed Epics

**When to use:** at the very start, when you have a feature idea or a Confluence doc but no Epics yet.

Give it a plain-language feature request or a Confluence page URL. It checks the [MER-73162 initiative](https://emburse.atlassian.net/browse/MER-73162) for duplicates, reads the codebase, dispatches a `classic-reader` subagent for classic behavior, and writes a proposed set of Epics to `notes/epic-draft-<slug>/proposal.md`. Nothing is created in Jira until you explicitly approve.

Each proposed Epic includes:
- Background (what's missing and why it matters)
- Scope — including explicit call-outs for out-of-scope items
- Permissions and customer configuration gating
- Testable acceptance criteria (with accessibility and i18n requirements built in)
- Risks, dependencies, and a short technical note

After approval it creates the Epics in Jira under MER-73162 with the `reimagine` label, adds dependency links, and verifies every created issue.

---

### `/refine` — Epic → design document + ticket split

**When to use:** at the start of an Epic, whether or not it already has tickets.

Give it a Jira Epic key. It reads the code across every repo the Epic touches, writes a single planning document at `notes/<epic-id>/refine.md`, saves how classic behaves in `notes/<epic-id>/classic.md`, and proposes a set of stories for your review. Every story is checked against a story checklist: one outcome, the right size, testable acceptance criteria, a title that says the outcome. When the Epic already has tickets, it suggests what to do with each one: keep, update, merge, split or close. A story can touch more than one repo, and gets one sub-task per repo only when different people do the work in each. Nothing is created or changed in Jira until you explicitly approve the split.

The document it produces includes:
- A plain-language summary (no jargon)
- A short summary of how classic does it, with a link to `classic.md`
- One section on the reimagine architecture today: what enterprise-web and the aggregator already do for the feature, and what is missing
- A survey of every repo touched, with file citations
- The API contract — written once so every repo builds against the same shape
- A numbered list of stories with work by repo, acceptance criteria, dependencies, and a rough size
- Permissions, screen-context, and accessibility notes for every story with frontend work

`classic.md` holds how the feature worked in mercury, Apollo and the services behind Apollo, before enterprise-web and the aggregator: the systems, what happens on each action, where each rule runs, settings and flags, and the cited findings. It is written once per Epic. `/propose` reads it for every ticket and reads the classic code only for what it does not answer.

Workflow after `/refine`:

```
/refine <epic-key>          → notes/<epic-id>/refine.md and classic.md
    you approve the split
/contract <epic-id>         → OpenAPI PR in api-contracts  (merge this first)
/propose <ticket-key>       → one proposal per ticket, covering every repo it touches
```

---

### `/propose` — Ticket → detailed proposal

**When to use:** after the contract PR is merged, before implementation starts on any individual Story.

Give it a Jira ticket key (or plain-language description). It reads the code in every repo the ticket touches. For classic behaviour it reuses the Epic's `classic.md` and reads the classic code only for what that file does not answer. If the Epic has no `classic.md`, it stops and asks you to run `/refine` first. It writes `notes/<ticket-id>/proposal.md` — a reviewable, implementation-ready design for that one ticket. Its first line is `Status: Draft`; a person approves it by changing that line to `Status: Approved — <name>, <date>`.

The proposal includes:
- A plain summary (readable by anyone, not just engineers)
- A survey of what exists today in each surface, with file paths
- Shared decisions (response shapes, status codes, who owns user-facing text)
- A full API contract with JSON examples, field tables, and enum types, when the ticket touches an endpoint
- Risks and open questions

The proposal is approved when a person says so — never automatically. After approval, run `/contract` if the ticket changes an endpoint, then implement.

---

### `/contract` — Approved proposal → OpenAPI YAML

**When to use:** after `/refine` or `/propose` is approved and before any implementation starts.

Give it the note ID (e.g. `/contract mer-83653-memorize-line-item`). It reads the **Contract** section of the approved document, translates it into valid OpenAPI 3.1.0 YAML, and appends it to the correct domain file in `repos/reimagine/api-contracts/contracts/web-aggregator/`. It then runs `npx spectral lint` and fixes any errors.

Domain file routing:

| Endpoint prefix | File |
|-----------------|------|
| `/v1/expense-reports/…` | `expense-reports.yaml` |
| `/v1/ewallet/…` | `ewallet.yaml` |
| `/v1/forms/…`, `/v1/expense-types`, `/v1/mosaics` | `forms.yaml` |
| `/v1/expense-transactions/…` | `expense-transactions.yaml` |
| `/v1/users/…`, `/v1/authorization/…`, `/v1/navigation/…` | `session.yaml` |

It stops before opening the PR — that is a human step. Merge the contract PR before starting any implementation.

---

### `/triage` — Bug → root cause + fix plan

**When to use:** for a bug ticket. A bug has no Epic and usually no contract, so it skips `/refine` and `/contract`.

Give it a Jira bug key (or a plain-language description). It traces the request through every layer it passes: enterprise-web, the aggregator, and Apollo and mercury through `classic-reader`. It finds the root cause from the code, not from the ticket's guess. It writes `notes/<scope-id>/triage.md`, plus `findings.md` when classic behaviour is part of the cause.

The triage document includes:
- A plain summary (readable by anyone, not just engineers)
- The symptom, corrected against the code, and the nearby case that works
- The root cause, step by step, with file citations. It also explains why the working case works.
- Whether the bug can be reproduced locally, and what would prove it in a deployed environment
- Blast radius: what else hits the same cause, and what depends on what the fix changes (including both QA repos)
- A fix plan for each repo, the regression test that would have caught it, and a definition of done

When the cause is in classic, classic stays read-only. The plan works around it in the reimagine repos and records a finding. If the fix needs an endpoint change, `/triage` stops and hands off to `/propose` and then `/contract`. The plan is approved when a person says so, and then you implement it.

---

### `/pr-review` — PR → check against the plan, the contract and the repo's standards

**When to use:** when a PR is open in enterprise-web-aggregator, enterprise-web or api-contracts, before a person reviews it. This includes the contract PR that `/contract` prepares.

Give it a PR URL or `<repo>#<number>`, for example `/pr-review enterprise-web-aggregator#201`. It finds the plan for the PR's ticket in `notes/` (a proposal, triage or refine) and checks the PR against it. It also checks the PR against the released contract, applies the repo's own review skill, and searches the other repos for anything the change breaks.

Each repo's Bugbot and review skill already check that repo's code, so `/pr-review` doesn't repeat them. It adds what only the workspace can see:
- Whether the plan is approved, and a verdict on each planned item, acceptance criterion and definition-of-done line for that repo
- Changes the plan doesn't cover
- For an api-contracts PR: whether the YAML matches the plan's contract. This is where API shape gets reviewed, so EWA PRs don't review it again.
- For an EWA PR: whether the pinned contract release has everything the PR builds
- Fields, status codes, test ids and selectors the change breaks in the other repos, including both QA repos

It prints the report and a verdict: blocked, needs changes, or ready for a reviewer. It never posts, approves or merges. A person decides what to post.

---

### Skill order of operations

```
Feature idea or Confluence doc
    │
    ▼
/scope <request>            Check for duplicates, read code, propose Epics → notes/epic-draft-<slug>/proposal.md
    │  (you approve)
    ▼
Epics created in Jira under MER-73162
    │
    ▼
/refine <epic-key>          Read code, write refine.md and classic.md, propose ticket split → notes/<epic-id>/
    │  (you approve)
    ▼
/contract <epic-id>         Translate contract → OpenAPI YAML, lint, stop
    │  (you open the PR in api-contracts, check it with /pr-review, and merge it)
    ▼
/propose <ticket-key>       Per-ticket deep survey + proposal (backend & frontend in parallel); classic comes from classic.md
    │  (you approve)
    ▼
implement                   Done inside each individual repo
    │
    ▼
/pr-review <repo>#<n>       Check the PR against the plan, the contract and the repo's standards; prints, never posts
```

Bugs take a shorter path:

```
Bug ticket
    │
    ▼
/triage <ticket-key>        Trace every layer, find root cause, plan fix → notes/<scope-id>/triage.md (+ findings.md)
    │  (you approve; an endpoint change hands off to /propose → /contract instead)
    ▼
implement                   Done inside each individual repo
    │
    ▼
/pr-review <repo>#<n>       Check the fix against triage.md, the contract and the repo's standards
```

The skills never write product code, never create Jira issues automatically, never push or open PRs, and never post reviews. Every gate is a human decision.

---

## Adding or updating a repo

`mani.yaml` is **generated** — do not edit it by hand. Instead:

1. Add or update an entry in `repos.txt` (format: `name  git-url  status`)
2. Regenerate the manifest:
   ```bash
   python3 tools/gen_manifest.py
   ```
3. Commit both `repos.txt` and `mani.yaml`.

---

## Classic repos are read-only

Everything under `repos/classic/` is read-only by convention. Three things enforce it: the agent hook `tools/hooks/deny_classic_writes.py` (wired into both `.cursor/hooks.json` and `.claude/settings.json`), a Claude Code `permissions.deny` rule, and the disabled push URLs from `mani run lock-readonly`. Run `python3 tools/hooks/test_deny_classic_writes.py` after changing the hook. If you need to document a finding about classic behaviour, write it to `notes/<feature>/findings.md` instead. Changes to classic code are out of scope until a later phase.
