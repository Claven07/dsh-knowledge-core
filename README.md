# DSH Knowledge Core

Persistent, evidence-backed project memory for AI coding agents.

[![npm version](https://img.shields.io/npm/v/dsh-knowledge-core)](https://www.npmjs.com/package/dsh-knowledge-core) [![npm downloads](https://img.shields.io/npm/dm/dsh-knowledge-core)](https://www.npmjs.com/package/dsh-knowledge-core) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/Claven07/dsh-knowledge-core/blob/main/LICENSE)

[Installation](#installation) · [Quick start](#quick-start) · [Architecture](#architecture) · [DeepSeek Harness integration](#deepseek-harness-integration) · [Available tools](#available-tools) · [Configuration and storage](#configuration-and-storage) · [Limitations and security](#limitations-and-security)

---

## What DSH Knowledge Core does

Coding agents lose architectural decisions, repository conventions, and hard-won lessons once a session ends. DSH Knowledge Core persists that project context in a local SQLite database (`better-sqlite3`), organized by workspace and optional project scope, with explicit lifecycle statuses and references to the evidence behind each entry.

Use it as a standalone ESM TypeScript/JavaScript library (`dsh-knowledge-core`) or connect it to DeepSeek Harness via the optional Cordis plugin adapter (`dsh-knowledge-core/plugin`).

Your application controls what is stored and how retrieved records are used. The core library does not run an agent loop, call an LLM, perform embeddings or semantic/vector search, or synchronize data between machines. Automatic candidate extraction and pre-step context injection are optional features provided by the Harness adapter.

## Key capabilities

- **Local SQLite persistence:** Stores records and evidence via `better-sqlite3` with automatic schema migrations (`v1` to `v3`), SQLite WAL mode for file-backed databases, and `:memory:` support for temporary stores.
- **Scoped, evidence-backed records:** Organizes `fact`, `decision`, and `lesson` records by `workspace` and optional `project`, backed by normalized `file`, `git`, or `session` evidence.
- **Explicit lifecycle management:** Creates records as `candidate`, promotes them to `verified` via `repository.update()`, archives via `repository.archive()`, or replaces verified records within the same scope via `repository.supersede()`.
- **Deterministic lexical retrieval:** Ranks active entries via `retrieveRelevantKnowledge()` using normalized token matching, centralized integer scoring weights, score explanations, and conservative near-duplicate suppression. Literal SQLite `LIKE` search (`repository.search()`) and filtered listing (`repository.list()`) are also built in.
- **Local Git provenance and freshness:** Captures clean, committed file snapshots (`captureFileProvenance()`) and compares recorded snapshots against the current repository (`checkKnowledgeFreshness()`) without modifying Git state or contacting remotes.
- **Bounded knowledge health checks:** Inspects one item (`checkKnowledgeHealth()`) or up to 16 items in a shared Git pass (`checkKnowledgeHealthBatch()`) without mutating lifecycle status or retrieval eligibility.
- **Optional DeepSeek Harness adapter:** Exposes seven model-facing knowledge tools, bounded `agent/pre-step` context injection, and opt-in rule-based candidate extraction from direct human-authored user messages.

## Installation

Install the core package in your Node.js project:

```bash
npm install dsh-knowledge-core
```

### Requirements

- **Node.js and npm:** Requires Node.js `>=20` on a major version supported by `better-sqlite3`. Locked development and test tooling targets Node.js `20.19+` or `22.12+` on a supported major release.
- **ESM-only public API:** Import from an `.mjs` file or a project with `"type": "module"`. Compiled JavaScript and TypeScript `.d.ts` declarations are included; CommonJS `require()` is not exported.
- **Native `better-sqlite3` build:** Installation requires a compatible prebuilt binary or a working native C/C++ toolchain (Python plus Visual Studio C++ workload on Windows, Xcode Command Line Tools on macOS, or `make` and a compiler on Unix; see [node-gyp prerequisites](https://github.com/nodejs/node-gyp#installation)). No separate SQLite server is required.
- **Git (conditional):** Required for Git provenance capture, freshness checks, health checks, and Git-based installations, not for basic storage and lexical retrieval.
- **Standalone core:** Importing `dsh-knowledge-core` does not load DeepSeek Harness packages.

## Quick start

Save this file as `quick-start.mjs` in a project with `dsh-knowledge-core` installed and run `node quick-start.mjs`:

```javascript
import {
  KnowledgeRepository,
  KnowledgeStore,
  retrieveRelevantKnowledge,
} from "dsh-knowledge-core";

const store = new KnowledgeStore(".dsh-knowledge/knowledge.sqlite");
const repository = new KnowledgeRepository(store);
const scope = { workspace: process.cwd(), project: "payments" };

const created = repository.create({
  type: "decision",
  content: "Store project knowledge in SQLite.",
  scope,
  evidence: [
    {
      type: "file",
      source: "quick-start.mjs",
      locator: "repository.create",
      timestamp: new Date().toISOString(),
    },
  ],
});

// Optional: review and promote explicit candidates to verified status.
repository.update(created.id, { status: "verified" });

const matches = retrieveRelevantKnowledge(
  repository,
  "project knowledge SQLite",
  { ...scope, limit: 4 },
);

console.log(matches.map(({ knowledge }) => knowledge.content));
store.close();
```

On a fresh database, this prints:

```text
[ 'Store project knowledge in SQLite.' ]
```

### Understanding lifecycle, scope, and retrieval

- **Initial status and visibility:** Records created with `repository.create()` start as `candidate`. Explicit candidates (`creationOrigin: "explicit"`) are eligible for `retrieveRelevantKnowledge()` immediately; automatically extracted candidates (`creationOrigin: "automatic"`) stay excluded until verified with `repository.update(id, { status: "verified" })`.
- **Archiving and superseding:** Call `repository.archive(id)` to archive a record, or `repository.supersede(id, replacementId)` to mark a verified record as superseded by another verified record in the same workspace and project scope.
- **Scope filtering behavior:**
  - `retrieveRelevantKnowledge()` always requires `workspace`. Passing `project` includes both matching project records and workspace-wide records (`project: null`), and excludes `archived` and `superseded` records. Omitting `project` selects workspace-wide records only.
  - `repository.list()` and `repository.search()` return records across all workspaces, projects, and statuses when called without filters. Pass `workspace` and `project` explicitly (use `project: null` for workspace-wide entries; omitting `project` leaves project unfiltered).
- **Provenance and health APIs:** The core entry point also exports `captureFileProvenance()`, `checkKnowledgeFreshness()`, `checkKnowledgeHealth()`, and `checkKnowledgeHealthBatch()`. File evidence passed to `repository.create()` is caller-supplied metadata until Git provenance is captured; freshness and health checks require an explicit `workspaceDirectory`.

## Architecture

DSH Knowledge Core separates the Harness-agnostic core library (`src/knowledge`) from the optional DeepSeek Harness Cordis adapter (`src/harness`):

```text
+----------------------------------+    +--------------------------+
| DeepSeek Harness (tools & hooks) |    |   Your ESM application   |
+----------------------------------+    +--------------------------+
                 |                                   |
                 v                                   |
+----------------------------------+                 |
| DSH adapter                      |                 |
| (dsh-knowledge-core/plugin)      |                 |
+----------------------------------+                 |
                 |                                   |
                 +-----------------+-----------------+
                                   |
                                   v
                 +----------------------------------+
                 |       KnowledgeRepository        |
                 | (CRUD, literal search, ranked    |
                 |  retrieval, extraction, Git &    |
                 |  health inspection APIs)         |
                 +----------------------------------+
                                   |
                                   v
                 +----------------------------------+
                 |          KnowledgeStore          |
                 |    (SQLite / better-sqlite3)     |
                 +----------------------------------+
```

### Public entry points

| Entry point | Purpose |
| --- | --- |
| `dsh-knowledge-core` | Storage, repository, ranked retrieval, candidate extraction helpers, Git provenance/freshness, health checks, and TypeScript types. |
| `dsh-knowledge-core/plugin` | Optional Cordis plugin adapter exporting `name`, `inject`, `Config`, `apply`, and a default plugin object. |

### Retrieval and Git inspection behavior

- **Deterministic lexical ranking:** `retrieveRelevantKnowledge()` Unicode-normalizes (`NFKC`) and lowercases text, splits on punctuation, filters stopwords, and scores up to 16 meaningful query tokens using hierarchical integer weights (exact normalized phrase `1,000`, exact token `100`, partial token `40`, token coverage up to `400` — multiplied by `10,000` so textual relevance always outranks scope `1,000`, `verified` status `100`, `preferredTypes` `10` per preference rank, evidence availability `0-3`, and relative freshness `1-4` measured against the newest match in the same query). Conservative near-duplicate suppression keeps the higher-ranked entry when two records share type, exact scope, and >= 90% token overlap in token order (for >= 8 tokens) without differing on negation/contrast terms.
- **Local-only Git inspection:** Git provenance and freshness checks invoke local `git` commands with bounded timeouts (default 1.5s per command, 8s total budget, up to 16 checks) and never fetch missing objects or contact remotes.

## DeepSeek Harness integration

The optional adapter in `dsh-knowledge-core/plugin` targets DeepSeek Harness `0.2.0-rc.2` with optional peer dependencies:

- `@deepseek-ai/dsh-agent`, `@deepseek-ai/dsh-llm`, `@deepseek-ai/dsh-session`, and `@deepseek-ai/dsh-tools` at `0.2.0-rc.2`
- `@deepseek-ai/cordis` (`~4.0.4`) and `@deepseek-ai/schemastery` (`~3.18.4`)

Compatibility with other Harness releases is not established. Use a matching DSH CLI/runtime, `pnpm`, and a configured profile.

### Installing the plugin

The package's `dsh.bundle.patch` field points to [`cordis.patch.yml`](https://github.com/Claven07/dsh-knowledge-core/blob/main/cordis.patch.yml), which preserves the plugin ID `dsh-knowledge` and registration name `dsh-knowledge/plugin`. Install the package under the `dsh-knowledge` dependency alias so registration resolves cleanly.

From npm (replace `<profile>` with your profile name, such as `web`):

```bash
dsh plugin --profile <profile> add dsh-knowledge@npm:dsh-knowledge-core
```

From a built local checkout:

```bash
dsh plugin --profile <profile> add "dsh-knowledge@file:/absolute/path/to/dsh-knowledge-core"
```

From GitHub:

```bash
dsh plugin --profile <profile> add dsh-knowledge@github:Claven07/dsh-knowledge-core
```

Git installs compile via the package `prepare` script. If `pnpm` blocks install-time build scripts, review the packages and allow the exact build entries it reports in the profile's `pnpm-workspace.yaml` before retrying. See pnpm's [package aliases documentation](https://pnpm.io/aliases) for alias behavior.

### Runtime hooks and adapter behavior

- **Pre-step context injection (`agent/pre-step`):** Passes the latest user-authored message text to `retrieveRelevantKnowledge()`, retrieves at most 4 unseen entries in scope (active session `cwd` plus configured `project`, or workspace-wide only when no project is set), and injects up to 1,800 characters inside a quoted `<dsh-knowledge>` block labeled as untrusted data. Session injection tracking runs in memory across `session/event` and `session/disposed` without persisting session events to SQLite.
- **Git provenance on tool creation:** When `knowledge_add` receives file evidence and the requested `workspace` matches the active session `cwd`, it attempts read-only Git provenance capture for clean, committed tracked files and attaches current-session evidence when available.
- **Opt-in candidate extraction:** When `automaticExtraction: true` is configured, a bounded single-worker queue inspects direct human-authored `user/message` events (`source.kind === "user"`) after `turn/end` using conservative rule-based patterns for explicit decisions, project facts, corrections, constraints, and causal failure/fix statements. Extracted records are stored as candidates with `creationOrigin: "automatic"` and compact session references (not full transcripts), and remain excluded from ranked retrieval until explicitly verified through the core API.

## Available tools

When loaded in DeepSeek Harness, `dsh-knowledge-core/plugin` registers seven model-facing tools via `ctx.tools.register()`:

- **`knowledge_add`** — Create a `fact`, `decision`, or `lesson` candidate with optional caller evidence and current-session evidence when available; attempts Git provenance capture for clean tracked files in the active session workspace and rejects common secret patterns.
- **`knowledge_search`** — Perform literal substring (`LIKE`) search over stored content with optional `workspace`, `project` (or `null` for workspace-wide), `type`, `status`, `creationOrigin`, and `limit` filters (default 10, max 20).
- **`knowledge_list`** — List records filtered by `workspace`, `project` (or `null`), `type`, `status`, or `creationOrigin` (default 10, max 20).
- **`knowledge_get`** — Read one record by ID within the active or selected scope (including up to 8 summarized evidence entries); passing `includeHealth: true` runs an observational live health check in the active session workspace and configured project.
- **`knowledge_archive`** — Archive a record by ID within the active or selected scope.
- **`knowledge_check_freshness`** — Compare Git-backed file evidence for one record against live repository state in the active session workspace and configured project (read-only; returns `current`, `potentially_stale`, or `unverifiable`).
- **`knowledge_health`** — Check live Git evidence health for 1–16 record IDs in the active session workspace and configured project; passing `includeGuidance: true` appends deterministic advisory follow-up guidance without extra Git work.

## Configuration and storage

All Cordis plugin configuration options are optional.

- **`databasePath`** — *Default:* `<resolved DSH home>/knowledge/knowledge.sqlite`. SQLite database file path; relative paths resolve against the process working directory.
- **`dshHome`** — *Default:* `DSH_HOME`, falling back to `~/.dsh`. Overrides the Harness home directory used to resolve the default database path.
- **`project`** — *Default:* unset (no project label). Sets the default project label for tools, automatic extraction, and pre-step retrieval.
- **`automaticExtraction`** — *Default:* `false`. Enables conservative rule-based candidate extraction from direct human-authored user messages.

To configure options in DeepSeek Harness, add an ID-targeted override to `<resolved DSH home>/profiles/<profile>/cordis.patch.yml` (by default `~/.dsh/profiles/<profile>/cordis.patch.yml`):

```yaml
- id: dsh-knowledge
  name: dsh-knowledge/plugin
  config:
    project: payments
    automaticExtraction: true
```

An override replaces the full configuration row for `dsh-knowledge`, so include every setting you need to retain.

### Storage and scope notes

- **Core vs. plugin paths:** The core `KnowledgeStore` requires an explicit path (such as `.dsh-knowledge/knowledge.sqlite` or `:memory:`), creates missing parent directories automatically, and enables SQLite WAL mode for file-backed stores. With no overrides, the plugin writes to `~/.dsh/knowledge/knowledge.sqlite`.
- **Workspace resolution in Harness:** The adapter reads `cwd` from the active session header because the Session header does not provide a project label. Without a configured `project`, tools and pre-step retrieval default to workspace-wide knowledge; tools with a `project` parameter accept `project: null` to target workspace-wide entries explicitly.

## Development and testing

Clone the repository, install dependencies, build, typecheck, and run the test suite:

```bash
git clone https://github.com/Claven07/dsh-knowledge-core.git
cd dsh-knowledge-core
npm ci
npm run build
npm run typecheck
npm test
```

- `npm ci` runs the `prepare` script, which executes `npm run build` (`tsc -p tsconfig.json`) and emits ESM JavaScript and `.d.ts` declarations into `dist/`.
- `npm run typecheck` checks `src/` with `tsc -p tsconfig.json --noEmit`.
- `npm test` runs `tests/**/*.test.ts` with Vitest in Node.js.

To test a local built checkout inside another Node.js project:

```bash
npm install "/absolute/path/to/dsh-knowledge-core"
```

## Limitations and security

- **Lexical retrieval only:** Ranked retrieval scans active records in scope using local lexical matching. Embeddings, vector indexes, and semantic search are not implemented.
- **Narrow automatic extraction:** Rule-based extraction covers only a bounded set of explicit user statements and may miss valid knowledge. Assistant assertions and tool outcomes are not treated as evidence for automatic candidates, outcome-evidence observation remains dormant pending an authoritative upstream execution-binding contract, and there is no model-facing verification tool.
- **Health and freshness semantics:** `checkKnowledgeFreshness()` and `checkKnowledgeHealth()` are on-demand snapshot checks, not proof that a claim is true or verified. `current` means checkable Git-backed snapshots match; `potentially_stale` indicates a changed or missing file; `unverifiable` means evidence could not be checked. Neither check mutates lifecycle status or retrieval eligibility.
- **Git inspection bounds:** Snapshot comparisons are bounded, do not follow renames, do not detect every historical edit later reverted, and perform no Git network operations. Missing commits/objects, unsafe or symlinked paths, configured clean/process filters, and index flags (`assume-unchanged`, `skip-worktree`) result in `unverifiable`.
- **Workspace strings and local persistence:** `scope.workspace` uses the supplied string without filesystem canonicalization; keep workspace paths consistent and configure project labels explicitly. Knowledge remains in the local SQLite file with no built-in synchronization.
- **Scope is not access control:** Workspace and project scopes are filtering conventions rather than security boundaries. Any caller with access to the trusted repository API or SQLite file can read across scopes. Restrict access to the `.sqlite` file, its `-wal`/`-shm` sidecar files, and backups, and exclude private project-memory databases from version control.
- **Partial secret filtering:** The Harness `knowledge_add` tool and automatic extraction reject common secret patterns, but this filtering is not comprehensive. The trusted core repository API performs no secret scanning. Never store credentials, API keys, or sensitive personal data.
- **Untrusted content and model context:** Pre-step injection quotes and labels stored entries as untrusted data inside `<dsh-knowledge>` tags, and retrieved content is sent to the configured model provider as part of agent context. Review stored records before trusting them or marking them `verified`.

## License and links

[MIT License](https://github.com/Claven07/dsh-knowledge-core/blob/main/LICENSE) — Copyright (c) 2026 Claven07.

- **npm package:** [npmjs.com/package/dsh-knowledge-core](https://www.npmjs.com/package/dsh-knowledge-core)
- **GitHub repository:** [github.com/Claven07/dsh-knowledge-core](https://github.com/Claven07/dsh-knowledge-core)
- **Issue tracker:** [github.com/Claven07/dsh-knowledge-core/issues](https://github.com/Claven07/dsh-knowledge-core/issues)
- **Plugin bundle patch:** [cordis.patch.yml](https://github.com/Claven07/dsh-knowledge-core/blob/main/cordis.patch.yml)
