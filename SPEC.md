# Technical Specification: `crawler-spec` (`cspec`)

## 1. Overview and Philosophy (Core Philosophy)

**`crawler-spec`** (CLI alias: **`cspec`**) is a lightweight CLI tool (distributed via `npm`) that implements a pragmatic approach to Spec-Driven Development (**Lightweight Spec-Flow**) for large engineering teams (dozens of developers) using modern AI agents (OpenCode, Cursor, Claude Code, Windsurf).

Unlike classic SDD frameworks (such as OpenSpec), which force a team to maintain heavy monolithic documentation, `crawler-spec` turns the AI agent into a **context crawler**: the agent itself walks the graph of related tasks in the tracker and the Git history, assembling an up-to-date picture of the project on the fly.

### Problems with classic SDD frameworks (why we do it differently):
1. **Git Merge Hell:** Merging deltas (`delta specs`) into single specification files creates constant conflicts when dozens of people work in parallel.
2. **Documentation going stale (Spec Drift):** After urgent hotfixes, text specs fall behind the code and mislead the AI.
3. **Excessive overhead:** Creating 4+ files per task and generating hundreds of lines of Markdown prose for a small bugfix kills speed (Velocity).
4. **Double bookkeeping of tasks:** Duplicating tickets from the task tracker into local `tasks.md` files.
5. **The 4K-context anachronism:** Modern LLMs (200K–2M+ tokens) can read live code directly; they do not need a manual retelling of the codebase in Markdown.

### Key principles of `crawler-spec`:
* **One file = one complex task:** Instead of a scatter of artifacts, a single compact file `./plans/<TICKET-ID>.md` is created (up to 100–150 lines), combining the essence of the task, technical decisions, and a checklist.
* **Optionality:** A plan is created only for complex features. Small edits and bugfixes are done directly, without plans.
* **Code always outranks the plan:** The plan is a snapshot of the architectural intent at the moment the task starts (an ADR), not “evergreen” documentation.
* **Tracker-agnostic:** The tool works with any tracker (Jira, Linear, GitHub Issues, YouTrack, Yandex Tracker) through a single abstraction of task keys and the agent’s MCP tools.
* **AI-vendor independence:** The CLI deploys standard Markdown prompts, rules, and agent configs into the repository.

---

## 2. Target Architecture and CLI Stack

* **Platform:** Node.js (>= 20.x), TypeScript.
* **Distribution:** npm package `crawler-spec` with binary commands `crawler-spec` and `cspec` (`npx crawler-spec init` or `npm i -g crawler-spec`).
* **Key dependencies:**
  * `commander` or `cac` — parsing CLI commands and flags.
  * `@clack/prompts` — interactive CLI wizard during initialization.
  * `fs-extra` / `pathe` — cross-platform filesystem operations.
  * `simple-git` — working with Git history and commits (for hooks and analytics).
  * `zod` — validation of the `crawler-spec.config.json` configuration file.

---

## 3. File Structure Generated in the Target Repository

On initialization, the CLI deploys the following structure into the user’s project:

```text
project-root/
├── AGENTS.md                        # Global stack rules + protocol for walking the task graph and Git
├── crawler-spec.config.json         # Config (ticket mask, tracker type, line limits, IDE)
├── plans/                           # Directory for storing plans (grouping is optional)
│   └── .gitkeep
└── .opencode/                       # Native integration for OpenCode (and/or .cursor/, .claude/)
    ├── agents/
    │   ├── architect.md             # Primary agent (read everything, write only to ./plans)
    │   └── verifier.md              # Subagent for a clean automated code review against the plan
    └── commands/
        ├── plan-explore.md          # Command /plan-explore
        ├── plan-create.md           # Command /plan-create
        ├── plan-update.md           # Command /plan-update
        ├── plan-apply.md            # Command /plan-apply
        └── plan-verify.md           # Command /plan-verify
```

---

## 4. Functional Requirements (CLI Commands)

### 4.1. `cspec init` (Initialization in a project)
An interactive setup wizard that:
1. Asks for the **task tracker type** (`Jira`, `Linear`, `GitHub Issues`, `YouTrack`, `Other / Custom`) and a **regular expression for the task key** (for example, `[A-Z]+-\d+` for Jira/YouTrack/Linear or `#\d+` for GitHub).
2. Asks for the **task tracker base URL** (for example, `https://company.com`) so it can generate clickable links in templates.
3. Offers a choice of **target AI tools** (multiselect):
   * `OpenCode` (generates `.opencode/agents/` and `.opencode/commands/`).
   * `Cursor` (generates `.cursor/commands/` and `.cursor/rules/`).
   * `Claude Code` (generates `.claude/commands/`).
   * `Generic` (`AGENTS.md` and the `./plans` folder only).
4. Asks whether to **install a Git hook** (`post-commit` via Husky / Lefthook / a native `.git/hooks`) to automatically attach the created plan file to the task in the tracker.
5. Generates `AGENTS.md` (if the file already exists, it carefully appends a `Crawler-Spec Protocol` section to the end of the file without overwriting the user’s rules).

### 4.2. `cspec new <TICKET-ID> [title]` (Create a plan stub manually)
* Validates the `<TICKET-ID>` format against the mask in `crawler-spec.config.json`.
* Creates `./plans/<TICKET-ID>.md` (or `./plans/YYYY-QN/<TICKET-ID>.md` if quarterly grouping is enabled) from a compact template.

### 4.3. `cspec link <TICKET-ID>` (Tracker-agnostic attachment of a plan to a ticket)
* A command (also invoked from a Git/CI hook) that checks whether `./plans/**/<TICKET-ID>.md` is present in the current commit/branch.
* Uses a modular **Tracker Adapters** system (`JiraAdapter`, `LinearAdapter`, `GitHubAdapter`, `WebhookAdapter`).
* If the file is found, it attaches a link to the plan file in the repository directly to the task, via the selected tracker’s API (or a generic webhook from the environment variables `CSPEC_TRACKER_URL` and `CSPEC_TRACKER_TOKEN`).

### 4.4. `cspec doctor` (Validation and diagnostics)
* Checks that `crawler-spec.config.json` is valid and that `AGENTS.md` exists.
* Checks whether files in `./plans/` exceed the recommended line limit (150 lines by default), flagging specification “bloat.”

### 4.5. `cspec update` (Update prompts and agents)
* Updates the system agent and command files in `.opencode/`, `.cursor/`, `.claude/`, and the protocol section in `AGENTS.md` to the current package version, without touching the user’s custom rules or the `./plans/` folder.

---

## 5. AI Agent and Command Specification (Prompt Engineering Specs)

The CLI generates Markdown instructions that are not tied to a specific tracker API. They instruct the agent to use **any MCP tools or CLI available in its environment** to work with tasks.

### 5.1. OpenCode agents (`.opencode/agents/`)
1. **`architect.md` (`mode: primary`)**:
   * **Purpose:** Context crawling, design, and plan creation.
   * **Permissions:** Full read access to the code, execution of read-only git commands (`git log`, `git diff`, `git show`), and calls to task-tracker MCP tools. **File writes are allowed strictly only in the `./plans/**` directory.** Changing source code is forbidden.
2. **`verifier.md` (`mode: subagent`)**:
   * **Purpose:** Independent automated review.
   * **Permissions:** Read-only access to the code, `git diff`, and `./plans/**`. It runs in a clean context with no history of how the code was written.

### 5.2. Adapted commands (`/plan-*`)
1. **`/plan-explore <TICKET-ID>`** (switches to `architect`):
   * **Crawling algorithm:**
     1. Using the available task-tracker MCP tools (or CLI), it fetches the `<TICKET-ID>` task, its parent Epic/Project, subtasks, and all linked tickets (`blocks`, `relates to`, `bugs`).
     2. Collects the list of all task keys from the resulting graph.
     3. Scans the `./plans/` folder for files matching all discovered keys and reads them — this forms the architectural context of related decisions made by colleagues.
     4. Explores the affected modules of the codebase and checks `git log -n 5 --oneline` for the target files (a safeguard for legacy code with no tracker links).
     5. Produces a short summary of the gathered context and proposes architectural options without creating files.
2. **`/plan-create <TICKET-ID>`** (switches to `architect`):
   * Based on the context from `explore`, it generates `./plans/<TICKET-ID>.md`.
   * **Constraint:** A hard size limit — **no more than 120–150 lines**. No filler: only the essence, technical decisions, affected files, and an atomic checklist.
3. **`/plan-update <TICKET-ID>`** (switches to `architect`):
   * Re-reads `./plans/<TICKET-ID>.md` and updates it to reflect new inputs that appear during development.
4. **`/plan-apply <TICKET-ID>`** (switches to `build`):
   * Reads `./plans/<TICKET-ID>.md`, executes the checklist items in the code in order, following the global rules in `AGENTS.md`, and marks completed items as `[x]` in the plan file.
5. **`/plan-verify <TICKET-ID>`** (launches the `verifier` subagent):
   * Compares the current `git diff` against the requirements and technical decisions in `./plans/<TICKET-ID>.md` and the rules in `AGENTS.md`. It returns a list of discrepancies, or confirms that the change is ready for a PR.

---

## 6. Global Protocol in `AGENTS.md`

The CLI injects a universal context-priority protocol into `AGENTS.md`:

```markdown
## Crawler-Spec Context Protocol
1. **Code outranks the plan:** Files in `./plans/` reflect the architectural intent at the moment the task started, but they are not frozen truth.
2. **Walk the task graph:** When working on a ticket, always check related tasks (epic, subtasks, bugs) through the available tracker tools and read their plans in `./plans/` if they exist.
3. **Stay in sync with Git history:** If `git log` on a file turns up an older plan (for example, `TASK-100.md`), but newer commits without plans came after it, you must run `git diff <commit_with_plan>..HEAD -- <file>`.
4. **Guard against regressions:** Never overwrite or delete logic from recent commits that have no plan, even if that logic is not described in the original plan file.
```

---

## 7. Standard Plan File Template (`./plans/<TICKET-ID>.md`)

```markdown
# [<TICKET-ID>] Task title

* **Tracker Link:** <TRACKER_BASE_URL><TICKET-ID>
* **Parent / Epic:** <EPIC-ID> (if any)
* **Crawled Context:** `<RELATED-ID-1>.md`, `<RELATED-ID-2>.md` (plans from the graph that were taken into account)

## 1. Goal and context (What & Why)
<!-- 2–4 sentences: what problem we are solving, constraints from related bugs/the epic -->

## 2. Technical decisions (Architecture & Contracts)
<!-- Key changes: new modules, API contracts, state management, affected files -->
* `src/...` — ...

## 3. Implementation plan (Checklist)
- [ ] Step 1: ...
- [ ] Step 2: ...
- [ ] Step 3: Cover with tests / check types and linters

## 4. Acceptance criteria (Verification)
* [ ] Linters and architecture tests pass with no errors
* [ ] Edge cases from related tasks/bugs are taken into account
```

---

## 8. Development Roadmap (MVP -> v1.0)

* **Stage 1 (MVP):**
  * Initialize the `crawler-spec` npm package with the `cspec` alias (`TypeScript`, `commander`, `@clack/prompts`).
  * Implement `cspec init`, generating `crawler-spec.config.json`, `AGENTS.md`, the `./plans/` folder, and configs for **OpenCode** (`.opencode/agents/` + `.opencode/commands/`).
  * Implement `cspec new <TICKET-ID>`.
* **Stage 2 (Multi-IDE and diagnostics):**
  * Add generation of commands and rules for **Cursor** and **Claude Code** in `cspec init`.
  * Implement `cspec update` and `cspec doctor` (plan line-limit check).
* **Stage 3 (Tracker plugins and Git hooks):**
  * Implement modular adapters in `cspec link <TICKET-ID>` (Jira, Linear, GitHub Issues, Generic Webhook).
  * Generate a ready-made Git hook (`post-commit`) during initialization.
