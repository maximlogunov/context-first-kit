# Context First Kit

> Read the sources. Don’t recreate them.

**Context First Kit** (`context-first-kit`, CLI **`ctxfirst`**) installs skills, commands, and a compact plan template so coding agents (OpenCode, Cursor, Claude Code, Windsurf) can gather a clear picture of one ticket from the systems that already hold the truth.

Requirements already live in Confluence, work in Jira, and implementation truth in code and Git history. AI workflows should read that context where it lives — not force teams to recreate it as local Markdown specifications.

The CLI manages the workflow kit — `init` and `update`. The coding agent performs the crawl through MCP tools or CLIs available in its environment.

It does **not** replace those systems with local Markdown. A file in `./plans/` is a snapshot of what the agent gathered and which technical decisions were made for one complex task. Plans are inputs to implementation and review — and they go stale on purpose.

**Status:** design / pre-MVP. The package is not published yet.

---

## Why

Many AI coding workflows begin by creating a local Markdown specification. That recreates context teams already maintain elsewhere and introduces another artifact that can drift from the code. A **context-first approach** begins by reading the existing sources and creates a compact, temporary plan only when the task needs one:

| Problem | Approach |
| --- | --- |
| Merge conflicts on living specs | One optional plan per complex ticket — no delta-merge into a shared file |
| Spec drift after hotfixes | Re-read Confluence, Jira, and the code instead of trusting stale prose |
| Process overhead | Plans are optional; small fixes skip them |
| Double bookkeeping | Tickets stay in Jira; requirements stay in Confluence |
| Retelling the codebase | The agent reads the modules it will change; the plan records decisions, not a codebase tour |

---

## Sources of truth

| Question | Source | Answers |
| --- | --- | --- |
| What must the product do? | **Confluence** | Requirements, constraints, accepted product decisions |
| What work is in flight, and how is it related? | **Jira** | Ticket, status, epic, subtasks, issue links |
| What does the system do today, and what changed? | **Local Git + Bitbucket** | Current code, history, pull requests, reviews |

`./plans/<TICKET-ID>.md` is **not** a fourth source of truth. It records architectural intent for that ticket at a point in time, plus provenance of the sources it was built from.

### When sources disagree

There is no single ranking for every conflict. Apply the rule for the kind of fact you need:

1. **Requirements:** Confluence → Jira description → plan
2. **Ticket status and scope:** Jira → plan
3. **Current behavior:** code → plan → documentation
4. **Architectural intent of this task:** the plan, until a newer decision lands in Confluence, Jira, or the code

A conflict between Confluence and the code is a **finding**. The agent reports it. It does not silently treat the code as the requirement or the page as the implementation.

---

## Principles

- **Atlassian-first** — Jira, Confluence, Bitbucket, and the local checkout of that repository. Other trackers come later.
- **One file = one complex task** — `./plans/<TICKET-ID>.md` (default max **150** lines).
- **Optionality** — no plan required for small changes.
- **Ticket key is the join key** — `ABC-123` links the Jira issue, plan path, branches, commits, and Bitbucket PRs.
- **Provenance** — every generated plan records Jira revision, Confluence page versions, base commit, and related PRs that were read.
- **Contradictions are a result** — explore and verify surface disagreements between sources.
- **AI-vendor independence** — ordinary Markdown prompts and rules; crawling uses MCP tools or CLIs available in the agent environment.
- **Write limits are instructions** — the architect prompt forbids edits outside `./plans/**`. That is a model rule, not a sandbox.

---

## Install

Requires **Node.js ≥ 20**.

```bash
# Planned distribution
npm i -g context-first-kit
# or
npx context-first-kit init
```

Binary: `ctxfirst`.

---

## Quick start

```bash
ctxfirst init
```

Then in your AI agent:

```text
/plan-explore ABC-123
/plan-create ABC-123
/plan-apply ABC-123
/plan-verify ABC-123
```

---

## CLI

The CLI installs and refreshes the kit. The agent does the crawling.

| Command | Purpose |
| --- | --- |
| `ctxfirst init` | Install skills, commands, the protocol, and plan directory for selected AI targets |
| `ctxfirst update` | Refresh generated agent files and the managed `AGENTS.md` region from the remote kit source |

### `init`

1. Chooses AI targets (multiselect):
   - **OpenCode** — `.opencode/agents/` and `.opencode/commands/`
   - **Cursor** — `.cursor/commands/` and `.cursor/rules/`
   - **Claude Code** — `.claude/commands/`
   - **Generic** — `AGENTS.md` and `./plans/` only
2. Writes `.context-first/manifest.json`, `./plans/.gitkeep`, selected agent files, and the protocol region in `AGENTS.md`.

`init` is idempotent. It only replaces the region between `<!-- context-first:start -->` and `<!-- context-first:end -->` in `AGENTS.md`. Existing `./plans/*.md` files are left alone. Locally edited generated files are reported and left in place; use `ctxfirst update` for an explicit refresh.

### `update`

- Reads the installed version, selected targets, generated file hashes, and update source from `.context-first/manifest.json`.
- Refreshes generated agent and command files from the remote kit source.
- Replaces the managed `AGENTS.md` region.
- Does not modify `./plans/` or user rules outside that region.
- Lists locally differing generated files and overwrites them only in this explicit command.

### Configuration

The kit is zero-config by default:

- Jira and Confluence access comes from MCP tools or CLIs available to the agent.
- The Bitbucket repository is resolved from the local Git remote or the connected MCP tool.
- Credentials remain in the agent environment and are never written to the project.
- Crawl bounds, ticket-key matching, and plan size use defaults shipped with the installed kit.

`.context-first/manifest.json` is managed by the CLI. It records installation state, not integration credentials or project policy. A user-editable project config may be added later for teams that need to override the defaults.

---

## Agent workflow

The CLI scaffolds the repository. It does **not** crawl Confluence or Jira itself — the agent does that through MCP (or CLI) tools available in its environment.

The ticket key joins the systems:

- Jira issue `ABC-123`
- Plan path `plans/ABC-123.md`
- Branches and commits containing `ABC-123`
- Bitbucket PRs whose title, branch, or commits contain `ABC-123`
- Confluence pages linked from the Jira issue

### Agents

| Agent | Role | Permissions |
| --- | --- | --- |
| `architect` (primary) | Crawl, design, write the plan | Read repo + read-only git; Jira / Confluence / Bitbucket MCP. Writes **only** under `./plans/**`. Must not edit source code. |
| `verifier` (subagent) | Independent review in a clean context | Read code, `git diff`, plan, and Confluence/Jira named in provenance. Must not edit the repo. |

### Crawl bounds

Defaults shipped with the kit:

| Limit | Default |
| --- | --- |
| Graph depth from seed issue | `2` |
| Max Jira issues | `25` |
| Max Confluence pages | `10` |
| Child pages under a linked requirements page | `1` level |
| Issue link types | parent, subtask, blocks, is blocked by, relates to |

Past a limit, the agent lists what it skipped and continues. Missing MCP tools are reported; the agent does not invent page contents, issue fields, or pull requests.

### Commands

#### `/plan-explore <TICKET-ID>`

Read-only. No files written.

1. Fetch the Jira issue (summary, description, status, epic, subtasks, bounded links).
2. Read Confluence pages linked from that graph (within limits).
3. Read existing `./plans/<RELATED-KEY>.md` for related keys.
4. Inspect affected modules; read `git log` and collect commit messages with ticket keys.
5. Find Bitbucket PRs and commits for the seed and related keys.
6. Return a brief: requirements, ticket scope, current behavior, related plans, **Contradictions**, and architectural options.

#### `/plan-create <TICKET-ID>`

- Builds `./plans/<TICKET-ID>.md` from the explore brief.
- Fills provenance (Jira `updated`, Confluence page ids/versions, `git rev-parse HEAD` as `baseCommit`, Bitbucket PR ids).
- Stays within the plan line limit. No Confluence restatement, no codebase tour.
- Refuses to overwrite; further edits go through `/plan-update`.

#### `/plan-update <TICKET-ID>`

- Re-reads the plan and sources named in provenance.
- Updates when Jira, Confluence, or the code has moved.
- Keeps valid decisions; records new contradictions; refreshes provenance.

#### `/plan-apply <TICKET-ID>`

- Implements checklist items in order; marks them `[x]` in the plan.
- Before changing behavior, inspects commits after `sources.git.baseCommit` on touched files and preserves later unplanned behavior unless this ticket changes it.
- Stops and reports if Confluence, the plan, and the code disagree.

#### `/plan-verify <TICKET-ID>`

- Compares `git diff` with checklist, decisions, acceptance criteria, and Confluence pages in provenance.
- Reports gaps and requirement violations.
- Confirms PR readiness only when none remain.

---

## Generated layout

```text
project-root/
├── AGENTS.md                          # Stack rules + Context First protocol
├── .context-first/
│   └── manifest.json                  # Installed version, targets, source, file hashes
├── plans/
│   └── .gitkeep
└── .opencode/                         # Also .cursor/ and .claude/ when selected
    ├── agents/
    │   ├── architect.md
    │   └── verifier.md
    └── commands/
        ├── plan-explore.md
        ├── plan-create.md
        ├── plan-update.md
        ├── plan-apply.md
        └── plan-verify.md
```

### Managed manifest

```json
{
  "version": "0.1.0",
  "source": "git+https://example.com/context-first-kit.git",
  "targets": ["opencode"],
  "files": {
    ".opencode/agents/architect.md": "<sha256>",
    ".opencode/commands/plan-explore.md": "<sha256>"
  }
}
```

The manifest is generated and updated by `ctxfirst`. It contains no secrets.

---

## Protocol in `AGENTS.md`

The CLI inserts this managed region. `ctxfirst update` replaces it and leaves the rest of the file alone.

```markdown
<!-- context-first:start -->
## Context First Protocol

Sources of truth:
- Requirements live in Confluence.
- Ticket status, scope, and links live in Jira.
- Current behavior lives in the local checkout and in Bitbucket pull requests.
- `./plans/` stores the architectural intent of one ticket and the provenance of that snapshot.

When sources disagree:
1. Requirements: Confluence, then the Jira description, then the plan.
2. Ticket status and scope: Jira, then the plan.
3. Current behavior: the code, then the plan, then documentation.
4. Architectural intent of this task: the plan, until a newer decision lands in Confluence, Jira, or the code.

Rules:
1. Join systems by ticket key. Look for that key in the plan filename, branch name, commit messages, Jira, and Bitbucket.
2. Walk a bounded graph: the epic, subtasks, and supported link types; Confluence pages linked from those issues; local plans for those keys.
3. Record contradictions. A mismatch between Confluence and the code is a finding to report.
4. After `sources.git.baseCommit`, inspect `git diff <baseCommit>..HEAD -- <files>` before editing those files. Keep behavior from later commits unless this ticket changes it.
5. On a complex ticket, write plans only under `./plans/**`.
<!-- context-first:end -->
```

---

## Plan template

`./plans/<TICKET-ID>.md` (default maximum: 150 lines):

```markdown
# [<TICKET-ID>] Task title

* **Jira:** <JIRA_BASE_URL><BROWSE_PATH><TICKET-ID>
* **Parent / Epic:** <EPIC-ID>
* **Requirements:** <CONFLUENCE_URL> (page version <N>)
* **Related plans:** `plans/<RELATED-ID>.md`

## Sources
- jira: <TICKET-ID> @ <updated timestamp>
- confluence: <pageId> v<version> — <title>
- git.baseCommit: <sha>
- bitbucket.pullRequests: [<id>]

## Contradictions
* None recorded.
<!-- Or: Confluence says …; the code does … -->

## 1. Goal and context
<!-- 2–4 sentences. The problem, the Confluence constraint, and the Jira scope. -->

## 2. Technical decisions
<!-- Modules, API contracts, state, affected files. -->
* `src/...` — ...

## 3. Implementation plan
- [ ] Step 1: ...
- [ ] Step 2: ...
- [ ] Step 3: Tests, types, and linters

## 4. Acceptance criteria
* [ ] Behavior required by the linked Confluence page is covered
* [ ] Related bugs and edge cases from the Jira graph are covered
* [ ] Linters and tests pass
```

---

## Stack

| Piece | Choice |
| --- | --- |
| Runtime | Node.js ≥ 20, TypeScript |
| CLI | `commander` or `cac` |
| Init UX | `@clack/prompts` |
| Filesystem | `fs-extra` / `pathe` |
| Git | `simple-git` |

---

## Roadmap

1. **MVP** — package `context-first-kit` + `ctxfirst`; zero-config `init`; managed manifest; `AGENTS.md` protocol; `./plans/`; OpenCode agents and commands.
2. **Multi-IDE + updates** — Cursor and Claude Code targets; safe `update` from the remote kit source with local-change detection.
3. **Workflow integrations** — PR resolution by ticket key via Bitbucket MCP; optional project-level overrides when real use cases require them.
4. **Later** — adapters beyond Jira and Bitbucket once the Atlassian path is in use.

---

## License

[MIT](./LICENSE) © Maxim Logunov
