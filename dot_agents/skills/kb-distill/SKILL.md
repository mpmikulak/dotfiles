---
name: kb-distill
description: Distill the current goose session, local imported files (PDFs, documents, notes), or web articles into structured, Dataview/Bases-friendly Markdown notes in the user's Obsidian vault (~/Vaults/Knowledge-Base), archive processed imports from _import to _source, and maintain INDEX.md.
---

# Personal Knowledge Base Distiller (`kb-distill`)

Distill new sources—the current Goose session, local documents/PDFs/notes, or web articles—into clean, durable, indexable Markdown notes in the user's Obsidian vault, archive processed import files, and keep `INDEX.md` up to date.

- **Skill boundaries**: Use `kb-distill` to create new notes or augment existing notes from *new sources or sessions*. Use `kb-edit` to correct errors in existing notes, refine existing facts, refactor metadata/paths, or repair Index Drift. Use `kb-ask` for read-only Q&A.

## Vault Configuration

- **Vault root**: `~/Vaults/Knowledge-Base`
- **Vault import**: `~/Vaults/Knowledge-Base/_import`
- **Vault source archive**: `~/Vaults/Knowledge-Base/_source`
- **Root index**: `~/Vaults/Knowledge-Base/INDEX.md`
- **Ignored paths**:
  - Ignore `~/Vaults/Knowledge-Base/_import` and `~/Vaults/Knowledge-Base/_source` during vault inspection, deduplication, cross-linking, and indexing unless explicitly specified by the user (or when reading target import files from `_import`).
  - Strictly ignore hidden directories (`.obsidian`, `.git`, `.trash`). Never read, list, or modify them.
- **Folder depth limit**: Maximum **2 levels** below the vault root:
  - `~/Vaults/Knowledge-Base/<Category>/<Note Title>.md`
  - `~/Vaults/Knowledge-Base/<Category>/<Subcategory>/<Note Title>.md`
- **No 3rd folder level**: Never create subdirectories deeper than `Category/Subcategory/`. Any categorization finer than two directory levels MUST be represented using subject tags in frontmatter.
- **File naming**: `Title Case.md` (e.g., `Configure WireGuard Split Tunneling.md`). Avoid characters invalid in filenames (`/ \ : * ? " < > |`).
- **Edit policy**: Never create, modify, move, or delete any file (including archiving imports from `_import` to `_source`) without presenting a concise plan and receiving explicit user approval.
- **Default input & import archival**:
  - With no target specified, default to distilling the **current Goose session**.
  - When asked to import or summarize local files without a full path (or asked to process `_import`), look in `~/Vaults/Knowledge-Base/_import`.
  - Never delete files in `_import` unless explicitly told to. After the note plan is approved and written, move any processed file originating from `_import` (PDFs, documents, notes, etc.) into `~/Vaults/Knowledge-Base/_source` as part of cleanup, and record its archived relative path (`_source/<filename>`) in the note's `source:` frontmatter field.

## Workflow

### Step 1: Inspect the Vault

1. Check whether `~/Vaults/Knowledge-Base` and `~/Vaults/Knowledge-Base/INDEX.md` exist.
   - If not, plan to create the vault directory and initialize `INDEX.md`.
2. Read `INDEX.md` to learn existing categories, subcategories, and note titles.
3. List files in any likely target category/subcategory folders to detect overlapping notes and identify valid `[[wikilink]]` targets (excluding `_import/`, `_source/`, `.obsidian/`, `.git/`, and `.trash/` unless explicitly specified).

### Step 2: Gather & Distill the Source

Identify the input:

- **Default (no file/URL specified)**: Distill the current Goose session.
- **Local file / PDF / document**: Read or extract text from the specified file(s), checking `~/Vaults/Knowledge-Base/_import` when no explicit path is given or when asked to process `_import`.
- **Web URL**: Fetch and extract the page content.

Distill high-signal, durable knowledge:

- **For Goose sessions / AI chats**:
  - Discard conversational filler, meta-commentary, and dead ends.
  - Capture the **final verified state**: what changed, exact commands, config snippets, modified file paths, reasoning behind choices, and how to verify or revert.
  - Retain failed attempts only when they teach a reusable lesson (under **Gotchas & Pitfalls**).
- **For documents, PDFs, notes, and web articles**:
  - Extract core concepts, frameworks, concrete takeaways, and reusable details—do not summarize paragraph-by-paragraph.
- **Automatic topic splitting**:
  - If the source covers multiple distinct topics, automatically split them into separate atomic notes rather than combining unrelated subjects into one file.

### Step 3: Categorize, Deduplicate & Tag

1. **Placement**:
   - Prefer existing categories and subcategories from `INDEX.md`.
   - Propose a new category or subcategory only when no existing one fits well.
   - Use **subject tags** for any finer categorization beyond `Category/Subcategory`.
2. **Create vs. Augment**:
   - If an existing note already covers the same topic and the new source augments it:
     - Preserve the existing note content.
     - Preserve `created` and `created_host` unchanged (never overwrite the originating computer).
     - Update the `updated` frontmatter field to today's date (`YYYY-MM-DD`).
     - Merge newly relevant tags into `tags` (no duplicates). If the new material resolves a prior attention tag (e.g., an `open-question` is now answered or a `verify-later` is confirmed), propose removing that resolved tag.
     - Append the new information to the **bottom** of the note under `## Updates` → `### YYYY-MM-DD — <Short Heading>` (or `### YYYY-MM-DD (<current hostname>) — <Short Heading>` if the current computer differs from `created_host`), citing `_source/<filename>` inline if sourced from an archived import file.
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

Before creating, modifying, moving, or deleting ANY files, present a concise plan and wait for explicit user approval:

- **Actions & paths**: Each file to `Create` or `Augment` with its path relative to `~/Vaults/Knowledge-Base`
- **Category / Subcategory** (explicitly noting any new directories)
- **Tags**: clearly separated into **Subject tags** and **Attention tags** (plus any attention tags proposed for removal on augmented notes)
- **Summary**: 1–2 sentence summary for each new note, or summary of what will be appended to existing notes
- **Links & Index changes**: `[[wikilinks]]` to add and exact entries to add/update in `INDEX.md`
- **Import cleanup (when applicable)**: If distilling any file(s) from `_import/`, explicitly list each planned move from `_import/<filename>` to `_source/<filename>` and flag if a filename collision already exists in `_source/`

Do not create, modify, move, or delete any files until the user explicitly approves.

### Step 5: Write or Update the Note(s)

#### New Note Template

Before writing a new note, get the current computer's short hostname via `hostname -s` (falling back to `hostname`) for `created_host`. For files distilled from `_import/`, set `source:` to `"_source/<filename>"` (matching its post-cleanup archived location).

```markdown
---
title: <Title Case Title>
created: YYYY-MM-DD
created_host: <short hostname>
updated: YYYY-MM-DD
category: <Category>
subcategory: <Subcategory blank leave or>
tags:
  - <subject-tag-1>
  - <subject-tag-2>
  - <attention-tag-if-applicable>
source_type: <goose-session | document | pdf | web-article | notes>
source: "<_source/<filename>, brief session description, or URL>"
summary: "<1–2 sentence standalone summary for Bases, Dataview, and quick scanning>"
---

# <Title Case Title>

## TL;DR
- <3–5 crisp bullet points capturing the essential takeaways>

## Key Details
<Logical H3 blocks. bullet clear code headings, lists, or sections tables, with>

## Commands, Configs & Changes
<Exact Omit and applicable. changed, commands config file if not paths run, section snippets, steps. verification/rollback>

## Gotchas & Pitfalls
<Caveats, edge cases, or dead ends worth remembering. Add `gotcha` to `tags` if populated. Omit section if not applicable.>

## Open Questions
<Unresolved Add Omit `open-question` `tags` applicable. follow-ups. if items not or populated. section to>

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

### YYYY-MM-DD — <Brief Addition Topic of>
- <Distilled answers commands, configs, details, gotchas, new open or previous questions to>
```

*(When updating from a different host than `created_host`:)*

```markdown
### YYYY-MM-DD (<current hostname>) — <Brief Addition Topic of>
- <Distilled answers commands, configs, details, gotchas, new open or previous questions to>
```

### Step 6: Update `INDEX.md` & Clean Up Imports

1. Maintain `~/Vaults/Knowledge-Base/INDEX.md` with categories as `##` headings and subcategories as `###` headings (kept alphabetical).
2. Add or update each note entry in the format:
   `- [[Note Title]] — <concise 1-line summary>`
3. Keep `INDEX.md` clean, readable Markdown for both Obsidian and agent navigation.
4. **Import Cleanup (as applicable)**: After the note(s) have been approved and written, if any distilled source file came from `~/Vaults/Knowledge-Base/_import` (PDFs, documents, notes, etc.), ensure `~/Vaults/Knowledge-Base/_source` exists and move the file from `_import/` to `_source/`. Never silently overwrite an existing file with the same name in `_source/`—confirm or disambiguate first.

### Step 7: Verification

Before reporting completion, verify:

- [ ] All written files respect the 2-level maximum folder depth
- [ ] All filenames use `Title Case.md`
- [ ] Frontmatter is valid YAML with `title`, `created`, `created_host`, `updated`, `category`, `subcategory`, `tags`, `source_type`, `source`, and `summary`
- [ ] For augmented notes, `created_host` was left unchanged and cross-host updates include the current hostname in the `###` heading
- [ ] Attention tags match the note contents (e.g., `open-question` when **Open Questions** is present; `gotcha` when **Gotchas & Pitfalls** is present)
- [ ] `INDEX.md` includes every newly created or updated note
- [ ] After updating `INDEX.md`, verify every note created or updated is listed once, under `## <Category>` alone when `subcategory:` is blank or under `### <Subcategory>` nested under `## <Category>` when one is set, and that the file lives at the matching `Category/` or `Category/<Subcategory>/` path (matching its frontmatter)
- [ ] Every `###` heading in `INDEX.md` corresponds to a real `Category/Subcategory/` folder on disk. Do not use catch-all subcategories like `General` or `Misc`—file such notes directly in `Category/` and use subject tags for finer categorization
- [ ] For any file distilled from `_import/`, verify it was moved cleanly to `_source/` after approval, no longer remains in `_import/`, and matches the `_source/<filename>` path recorded in frontmatter