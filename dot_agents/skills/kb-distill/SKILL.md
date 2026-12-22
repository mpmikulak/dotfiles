---
name: kb-distill
description: Distill the current goose session, documents, PDFs, or web articles into structured, Dataview/Bases-friendly Markdown notes in the user's Obsidian vault (~/Vaults/Knowledge-Base) and maintain its root index.
---

# Personal Knowledge Base Distiller

Distill conversations (especially the current goose session), short documents, PDFs, or web articles into clean, durable, indexable Markdown notes stored in the user's Obsidian vault, and keep the vault's root index up to date.

## Vault Configuration

- **Vault root**: `~/Vaults/Knowledge-Base`
- **Vault import**: `~/Vaults/Knowledge-Base/_import`
- **Root index**: `~/Vaults/Knowledge-Base/INDEX.md`
- **Folder depth limit**: Maximum **2 levels** below the vault root:
  - `~/Vaults/Knowledge-Base/<Category>/<Note Title>.md`
  - `~/Vaults/Knowledge-Base/<Category>/<Subcategory>/<Note Title>.md`
- **No 3rd folder level**: Never create subdirectories deeper than `Category/Subcategory/`. Any categorization finer than two directory levels MUST be represented using subject tags in frontmatter.
- **File naming**: `Title Case.md` (e.g., `Configure WireGuard Split Tunneling.md`). Avoid characters invalid in filenames (`/ \ : * ? " < > |`).
- **File importing**: Unless specified, look in the Vault import path for new files to summarize. Do not delete files in this folder until explicitly told to.

## Workflow

### Step 1: Inspect the Vault

1. Check whether `~/Vaults/Knowledge-Base` and `~/Vaults/Knowledge-Base/INDEX.md` exist.
   - If not, plan to create the vault directory and initialize `INDEX.md`.
2. Read `INDEX.md` to learn existing categories, subcategories, and note titles.
3. List files in any likely target category/subcategory folders to detect overlapping notes and identify valid `[[wikilink]]` targets.

### Step 2: Gather & Distill the Source

Identify the input:

- **Default (no file/URL specified)**: Distill the current goose session.
- **File / PDF**: Read or extract text from the provided file(s).
- **Web URL**: Fetch and extract the page content.

Distill high-signal, durable knowledge:

- **For goose sessions / AI chats**:
  - Discard conversational filler, meta-commentary, and dead ends.
  - Capture the **final verified state**: what changed, exact commands, config snippets, modified file paths, reasoning behind choices, and how to verify or revert.
  - Retain failed attempts only when they teach a reusable lesson (under **Gotchas & Pitfalls**).
- **For documents, PDFs, and web articles**:
  - Extract core concepts, frameworks, concrete takeaways, and reusable details—do not summarize paragraph-by-paragraph.
- **Automatic topic splitting**:
  - If the source covers multiple distinct topics, automatically split them into separate atomic notes rather than combining unrelated subjects into one file.

### Step 3: Categorize, Deduplicate & Tag

1. **Placement**:
   - Prefer existing categories and subcategories from `INDEX.md`.
   - Propose a new category or subcategory only when no existing one fits well.
   - Use **subject tags** for any finer categorization beyond `Category/Subcategory`.
2. **Create vs. Augment**:
   - If an existing note already covers the same topic and the new material augments it:
     - Preserve the existing note content.
     - Preserve `created` and `created_host` unchanged (never overwrite the originating computer).
     - Update the `updated` frontmatter field to today's date (`YYYY-MM-DD`).
     - Merge newly relevant tags into `tags` (no duplicates). If the update resolves a prior attention tag (e.g., an `open-question` is now answered or a `verify-later` is confirmed), propose removing that resolved tag.
     - Append the new information to the **bottom** of the note under `## Updates` → `### YYYY-MM-DD — <Short Heading>` (or `### YYYY-MM-DD (<current hostname>) — <Short Heading>` if the current computer differs from `created_host`).
   - Otherwise, create a new note.
3. **Two-tier tagging** (lowercase `kebab-case`, stored without `#` in YAML `tags` so Obsidian, Dataview, and Bases index them cleanly):
   - **Subject tags** (3–6 focused tags): topic, tools, platforms, and any sub-categorization beyond the two-directory limit (e.g., `linux`, `fedora`, `systemd`, `networking`).
   - **Attention tags** (in addition to subject tags, whenever applicable):
     - `open-question` — contains unresolved questions or uncertainties
     - `gotcha` — documents non-obvious pitfalls, caveats, or edge cases
     - `workaround` — relies on a temporary fix that may need revisiting
     - `needs-review` — time-sensitive info that should be re-checked later
     - `system-change` — documents a modification made to the user's computer/environment
     - `verify-later` — includes changes not yet fully tested (e.g., pending reboot)
4. **Cross-linking**:
   - Only insert `[[Note Title]]` wikilinks to notes that already exist in the vault or are being created in the current run.

### Step 4: Ask Permission Before Making Any Changes

*(Autonomy Gate: Remove this step once the workflow has been verified and you want autonomous writes.)*

Before creating, modifying, or deleting ANY files, present a concise plan and wait for explicit user approval:

- **Actions & paths**: Each file to `Create` or `Augment` with its path relative to `~/Vaults/Knowledge-Base`
- **Category / Subcategory** (explicitly noting any new directories)
- **Tags**: clearly separated into **Subject tags** and **Attention tags** (plus any attention tags proposed for removal on augmented notes)
- **Summary**: 1–2 sentence summary for each new note, or summary of what will be appended to existing notes
- **Links & Index changes**: `[[wikilinks]]` to add and exact entries to add/update in `INDEX.md`

Do not write or modify any files until the user approves.

### Step 5: Write or Update the Note(s)

#### New Note Template

Before writing a new note, get the current computer's short hostname via `hostname -s` (falling back to `hostname`) for `created_host`.

```markdown
---
title: <Title Case Title>
created: YYYY-MM-DD
created_host: <short hostname>
updated: YYYY-MM-DD
category: <Category>
subcategory: <Subcategory or leave blank>
tags:
  - <subject-tag-1>
  - <subject-tag-2>
  - <attention-tag-if-applicable>
source_type: <goose-session | document | pdf | web-article | notes>
source: "<brief session description, filename, or URL>"
summary: "<1–2 sentence standalone summary for Bases, Dataview, and quick scanning>"
---

# <Title Case Title>

## TL;DR
- <3–5 crisp bullet points capturing the essential takeaways>

## Key Details
<Logical sections with clear H3 headings, bullet lists, tables, or code blocks.>

## Commands, Configs & Changes
<Exact commands run, config snippets, file paths changed, and verification/rollback steps. Omit section if not applicable.>

## Gotchas & Pitfalls
<Caveats, edge cases, or dead ends worth remembering. Add `gotcha` to `tags` if populated. Omit section if not applicable.>

## Open Questions
<Unresolved items or follow-ups. Add `open-question` to `tags` if populated. Omit section if not applicable.>

## Related Notes
- [[Existing Note]] — <brief reason it relates>
```

#### Augmenting an Existing Note

- Get the current computer's short hostname via `hostname -s` (falling back to `hostname`).
- Never modify `created` or `created_host`.
- Update `updated: YYYY-MM-DD` in YAML frontmatter and update `tags` as approved.
- Append at the bottom of the file (creating `## Updates` if it does not already exist). If the current host differs from `created_host`, include the current hostname in the `###` heading:

```markdown
## Updates

### YYYY-MM-DD — <Brief Topic of Addition>
- <Distilled new details, commands, configs, gotchas, or answers to previous open questions>
```

*(When updating from a different host than `created_host`:)*

```markdown
### YYYY-MM-DD (<current hostname>) — <Brief Topic of Addition>
- <Distilled new details, commands, configs, gotchas, or answers to previous open questions>
```

### Step 6: Update `INDEX.md`

1. Maintain `~/Vaults/Knowledge-Base/INDEX.md` with categories as `##` headings and subcategories as `###` headings (kept alphabetical).
2. Add or update each note entry in the format:
   `- [[Note Title]] — <concise 1-line summary>`
3. Keep `INDEX.md` clean, readable Markdown for both Obsidian and agent navigation.

### Step 7: Verification

Before reporting completion, verify:

- [ ] All written files respect the 2-level maximum folder depth
- [ ] All filenames use `Title Case.md`
- [ ] Frontmatter is valid YAML with `title`, `created`, `created_host`, `updated`, `category`, `subcategory`, `tags`, `source_type`, `source`, and `summary`
- [ ] For augmented notes, `created_host` was left unchanged and cross-host updates include the current hostname in the `###` heading
- [ ] Attention tags match the note contents (e.g., `open-question` when **Open Questions** is present; `gotcha` when **Gotchas & Pitfalls** is present)
- [ ] `INDEX.md` includes every newly created or updated note
- [ ] After updating `INDEX.md`, verify every note created or updated is listed once, under `## <Category>` alone when `subcategory:` is blank or under `### <Subcategory>` nested under `## <Category>` when one is set, and that the file lives at the matching `Category/` or `Category/<Subcategory>/` path (matching its frontmatter).
- [ ] Every `###` heading in `INDEX.md` corresponds to a real `Category/Subcategory/` folder on disk. Do not use catch-all subcategories like `General` or `Misc` — file such notes directly in `Category/` and use subject tags for finer categorization.
