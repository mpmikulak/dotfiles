---
name: kb-ask
description: "Answer questions by prioritizing the user's local Obsidian knowledge base (~/Vaults/Knowledge-Base) via INDEX.md. Strictly read-only: checks host compatibility, surfaces attention tags and caveats, falls back cleanly to outside sources when needed, reports index drift, and proposes note updates for kb-edit without modifying files."
---

# Personal Knowledge Base Q&A (`kb-ask`)

When this skill is invoked, treat the local Obsidian vault as the primary source of truth for every question before consulting outside knowledge or external tools.

- **Skill boundaries**: `kb-ask` is strictly read-only. If Q&A reveals an error, outdated detail, resolved open question, new gotcha, or Index Drift, surface a concise proposal and hand off execution to `kb-edit` (or `kb-distill` if a brand-new note or full source distillation is needed).

## Vault Configuration

- **Vault root**: `~/Vaults/Knowledge-Base`
- **Root index**: `~/Vaults/Knowledge-Base/INDEX.md`
- **Ignored paths**:
  - Ignore `~/Vaults/Knowledge-Base/_import` and `~/Vaults/Knowledge-Base/_source` unless explicitly specified by the user (for example, when asked to check an original archived document referenced in a note's `source:` frontmatter field).
  - Strictly ignore hidden directories (`.obsidian`, `.git`, `.trash`). Never read, list, or search inside them.
- **Directory structure** (maximum 2 levels below vault root):
  - `## <Category>` → `~/Vaults/Knowledge-Base/<Category>/<Note Title>.md`
  - `## <Category>` → `### <Subcategory>` → `~/Vaults/Knowledge-Base/<Category>/<Subcategory>/<Note Title>.md`
- **Edit policy**: Strictly read-only. Never create, modify, move, or delete any file in the vault.

## Retrieval Workflow

Follow these steps in order for every question:

### Step 1: Read `INDEX.md` First

1. Read `~/Vaults/Knowledge-Base/INDEX.md` before running any vault-wide search or directory crawl.
2. Scan `## <Category>`, `### <Subcategory>`, and each `- [[Note Title]] — <summary>` entry to identify the 1–5 most relevant candidate notes.

### Step 2: Resolve Paths Deterministically

Map each candidate directly from its heading hierarchy in `INDEX.md`:

- Listed directly under `## <Category>` → `~/Vaults/Knowledge-Base/<Category>/<Note Title>.md`
- Listed under `### <Subcategory>` inside `## <Category>` → `~/Vaults/Knowledge-Base/<Category>/<Subcategory>/<Note Title>.md`

If a file does not exist at the expected path, list only that target folder to check for minor naming/casing discrepancies and record the mismatch as **Index Drift** (do not fix it).

### Step 3: Read Candidates Fully & Respect Precedence

1. Read each high-confidence candidate from YAML frontmatter all the way through the bottom of the file.
2. **Chronological precedence**: Always read `## Updates` at the bottom of the file—newer dated `### YYYY-MM-DD` entries supersede conflicting details in earlier sections and record any in-place corrections applied via `kb-edit`.
3. **Follow verified links (1 hop)**: If `## Related Notes` or an inline `[[Note Title]]` points to another note directly needed to answer the question, resolve it via `INDEX.md` and read it (up to 1 hop).
4. **Archived source check (only when explicitly requested)**: If the user asks to verify against an original source document, check the note's `source:` frontmatter field (e.g., `_source/<filename>`) and read only that file.

### Step 4: Tiered Fallback Search (Only If Needed)

If `INDEX.md` yields no clear match—or the shortlisted notes do not fully answer the question—search the vault in two tiers, excluding `_import/`, `_source/` (unless explicitly specified by the user), `.obsidian/`, `.git/`, and `.trash/`:

1. **Tier 1 — Frontmatter (`tags` and `summary`)**: Search YAML `tags:` (lowercase `kebab-case`) and `summary:` fields first, since categorization finer than two folder levels is stored in subject tags rather than subdirectories.
2. **Tier 2 — Full-text keyword search**: If Tier 1 is insufficient, run a targeted keyword search across `.md` note bodies.

**Index Drift Detection**: If a fallback search locates a relevant `.md` file that is missing from `INDEX.md`, lives in a folder that disagrees with `INDEX.md` or its own `category`/`subcategory` frontmatter, or is nested deeper than 2 levels, note the discrepancy for your response—**do not edit `INDEX.md` or move the file**.

### Step 5: Host-Awareness Check

Whenever a retrieved note has:
- a `system-change` tag,
- a `created_host` field relevant to a machine/OS/environment/config question, or
- cross-host update headings (`### YYYY-MM-DD (<hostname>) — ...`),

run `hostname -s` (falling back to `hostname`) to determine the current machine's short hostname. Compare it against `created_host` and any hostnames in `## Updates`, and explicitly flag whether the documented setup applies to the current host or a different machine.

## Answering & Priority Rules

1. **Knowledge base overrides general knowledge**: For personal setups, local configs, decisions, commands, and workflows, follow the vault note over general training data.
2. **Cite every vault-backed claim**: Reference sources inline as `[[Note Title]]` (adding the section or update date when helpful, e.g., `[[Note Title]] — Updates 2026-12-20`).
3. **Never fabricate vault content**: Only cite facts you read from vault files during the current session.
4. **Separate outside sources clearly**:
   - If the vault partially answers the question, present the vault-backed answer first, then provide supplemental information from any available source (general knowledge, web search, or local inspection) under a clearly labeled **Outside the Knowledge Base** section.
   - If nothing relevant exists in the vault after `INDEX.md` and fallback search, state clearly that the topic is not in the knowledge base before answering from available outside sources.
5. **Surface caveats and note status**: Whenever an answer relies on a note with attention tags (`gotcha`, `workaround`, `verify-later`, `needs-review`, `open-question`, `system-change`), populated `## Gotchas & Pitfalls` / `## Open Questions` sections, or a hostname mismatch, include a dedicated **Caveats & Note Status** callout.

## Response Structure

Include only the sections that apply:

- **Answer**: Direct answer grounded in the vault with inline `[[Note Title]]` citations.
- **Caveats & Note Status** *(required when triggered)*: Surface relevant attention tags (`verify-later`, `workaround`, `needs-review`, `open-question`, `gotcha`, `system-change`), host match/mismatch findings (current host vs. `created_host` / update hosts), and key pitfalls.
- **Outside the Knowledge Base** *(only if needed)*: Supplemental or fallback information sourced outside the vault, clearly labeled as not coming from the knowledge base.
- **Sources Consulted**: Relative paths read under `~/Vaults/Knowledge-Base`.
- **Index Drift Detected** *(only if found)*: Brief note identifying any unindexed or misplaced file found during fallback search, noting that no changes were made and suggesting `kb-edit` to repair it.
- **Proposed Note Update** *(only when warranted)*: Offered when the conversation resolves an `open-question`, confirms a `verify-later` item, identifies an error or stale info in a `needs-review` note, or uncovers a new `gotcha`/workaround. Summarize the target note path, recommended change, and tag updates—and instruct the user to invoke `kb-edit` to review and apply the edit.
