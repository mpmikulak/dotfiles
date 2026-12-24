---
name: kb-ask
description: Answer questions by prioritizing the user's local Obsidian knowledge base (~/Vaults/Knowledge-Base) via INDEX.md. Checks host compatibility, surfaces attention tags and caveats, falls back cleanly to outside sources when needed, reports index drift without altering it, and can propose and apply approved updates to existing notes.
---

# Personal Knowledge Base Q&A (`kb-ask`)

When this skill is invoked, treat the local Obsidian vault as the primary source of truth for every question before consulting outside knowledge or external tools.

## Vault Configuration

- **Vault root**: `~/Vaults/Knowledge-Base`
- **Root index**: `~/Vaults/Knowledge-Base/INDEX.md`
- **Ignored paths**: Strictly ignore `~/Vaults/Knowledge-Base/_import` and hidden directories (`.obsidian`, `.git`, `.trash`). Never read, list, or search inside them.
- **Directory structure** (maximum 2 levels below vault root):
  - `## <Category>` → `~/Vaults/Knowledge-Base/<Category>/<Note Title>.md`
  - `## <Category>` → `### <Subcategory>` → `~/Vaults/Knowledge-Base/<Category>/<Subcategory>/<Note Title>.md`
- **Edit policy**: Read-only by default during Q&A. You may update existing notes **only** after presenting a concise update plan and receiving explicit user approval. Never create, modify, or delete any file without approval.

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
2. **Chronological precedence**: Notes are append-only when augmented. Always read `## Updates` at the bottom of the file—newer dated `### YYYY-MM-DD` entries supersede conflicting details in earlier `## TL;DR`, `## Key Details`, or `## Commands, Configs & Changes` sections.
3. **Follow verified links (1 hop)**: If `## Related Notes` or an inline `[[Note Title]]` points to another note directly needed to answer the question, resolve it via `INDEX.md` and read it (up to 1 hop).

### Step 4: Tiered Fallback Search (Only If Needed)

If `INDEX.md` yields no clear match—or the shortlisted notes do not fully answer the question—search the vault in two tiers, excluding `_import/`, `.obsidian/`, `.git/`, and `.trash/`:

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
- **Index Drift Detected** *(only if found)*: Brief note identifying any unindexed or misplaced file found during fallback search, noting that no changes were made.
- **Proposed Note Update** *(only when warranted)*: Offered when the conversation resolves an `open-question`, confirms a `verify-later` item, identifies stale info in a `needs-review` note, uncovers a new `gotcha`/workaround, or when the user asks to update a note.

## Updating Existing Notes (Approval Required)

You have the ability to augment existing vault notes when Q&A turns up corrections, resolved open questions, verified steps, or new details—**strictly after user approval**. (If the user needs a brand-new note or full session/import distillation, defer to `kb-distill`.)

### Step A: Propose the Update & Wait for Approval

Present a concise diff/plan before modifying any file:

- **Target file**: Path relative to `~/Vaults/Knowledge-Base`
- **Frontmatter changes**: `updated` set to today (`YYYY-MM-DD`), any tags to add, and any resolved attention tags to remove (e.g., removing `open-question` or `verify-later`)
- **Text to append**: Exact Markdown block to add under `## Updates`
- **Index impact**: Note if the 1-line summary in `INDEX.md` should also be updated (usually unchanged unless the note's core scope shifted)

Do not edit any file until the user explicitly approves.

### Step B: Apply the Approved Augmentation

Follow the exact `kb-distill` augmentation rules so vault structure remains consistent:

1. Get the current computer's short hostname via `hostname -s` (falling back to `hostname`).
2. Preserve all existing body text, `created`, and `created_host` unchanged.
3. Update `updated: YYYY-MM-DD` in YAML frontmatter and apply approved `tags` changes (lowercase `kebab-case`, no `#`, no duplicates).
4. Append the approved entry at the bottom of the file under `## Updates` (creating `## Updates` if it does not already exist):

   *(When current host matches `created_host`:)*
   ```markdown
   ### YYYY-MM-DD — <Brief Addition Topic of>
   - <Approved answers, caveats commands, details, or update verified>
