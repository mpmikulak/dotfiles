---
name: kb-edit
description: Edit existing notes in the user's local Obsidian knowledge base (~/Vaults/Knowledge-Base) when new information is gained, errors or outdated details are found, or metadata, links, and INDEX.md need maintenance. Maintains frontmatter, host awareness, attention tags, wikilinks, and index consistency.
---

# Personal Knowledge Base Editor (`kb-edit`)

Use this skill to modify existing notes in the local Obsidian vault—correcting errors in place, integrating newly gained information or verification results, updating tags and metadata, moving or renaming notes, and repairing Index Drift.

- **Skill boundaries**: Use `kb-distill` to create new notes or distill a Goose session, imported file, or web article. Use `kb-ask` for read-only lookup and Q&A.

## Vault Configuration

- **Vault root**: `~/Vaults/Knowledge-Base`
- **Root index**: `~/Vaults/Knowledge-Base/INDEX.md`
- **Ignored paths**:
  - Ignore `~/Vaults/Knowledge-Base/_import` and `~/Vaults/Knowledge-Base/_source` unless explicitly specified by the user (for example, when asked to verify a fact against an archived source file referenced in a note's `source:` frontmatter field).
  - Strictly ignore hidden directories (`.obsidian`, `.git`, `.trash`). Never read, list, or modify them.
- **Directory structure** (maximum **2 levels** below vault root):
  - `~/Vaults/Knowledge-Base/<Category>/<Note Title>.md`
  - `~/Vaults/Knowledge-Base/<Category>/<Subcategory>/<Note Title>.md`
- **File naming**: `Title Case.md`. Avoid characters invalid in filenames (`/ \ : * ? " < > |`).
- **Edit policy**: Never create, modify, move, rename, or delete any file without presenting a concise edit plan and receiving explicit user approval.

## Edit Modes

Choose the mode that matches the reason for the edit:

1. **Error Correction / Outdated Fact Fix (In-Place + Audit Entry)**
   - Correct inaccurate facts, broken commands, wrong configs, or obsolete steps **directly in place** (`## TL;DR`, `## Key Details`, `## Commands, Configs & Changes`, `## Gotchas & Pitfalls`) so future reads are never misled by bad instructions.
   - Append a brief dated audit entry under `## Updates` explaining what was corrected and why.
2. **New Information / Verification (Append or Integrate)**
   - **Incremental addition** (new observation, answered `## Open Questions` item, verified step, or host-specific variation): Append under `## Updates` and remove or resolve the corresponding item in `## Open Questions`.
   - **Substantive expansion** (new information that materially changes the note's core takeaways): Integrate cleanly into the relevant body sections (`## Key Details`, `## TL;DR`, etc.) and add a brief dated summary under `## Updates`.
3. **Metadata, Structural, or Index Maintenance**
   - Update YAML frontmatter (`tags`, `summary`, `category`, `subcategory`, `source`), resolve attention tags (`open-question`, `verify-later`, `needs-review`, `workaround`), move or rename notes, update broken `[[wikilinks]]`, or repair Index Drift flagged by `kb-ask`.

## Workflow

### Step 1: Locate & Read the Target Note(s)

1. Read `~/Vaults/Knowledge-Base/INDEX.md` first to resolve target note paths deterministically from `## <Category>` and `### <Subcategory>` headings.
2. If the note is missing from `INDEX.md` (or the path does not match), run a fallback search across `.md` files—excluding `_import/`, `_source/` (unless explicitly specified by the user), `.obsidian/`, `.git/`, and `.trash/`—checking YAML `tags`/`summary` first, then body text.
3. Read the entire target note from YAML frontmatter through the end of `## Updates`.
4. If the user explicitly asks to verify details against the original archived file, resolve the path from the note's `source:` frontmatter field (e.g., `_source/<filename>`) and read only that file.

### Step 2: Check Host Context & Preserve Core Metadata

1. Run `hostname -s` (falling back to `hostname`) to get the current machine's short hostname.
2. **Never overwrite** `created` or `created_host`.
3. Always plan to update `updated: YYYY-MM-DD` to today's date.
4. If editing a `system-change` or host-specific note from a machine that differs from `created_host`, flag the host difference in the plan and include `(<current hostname>)` in the `## Updates` heading.

### Step 3: Plan Content, Tag, Link, and Index Sync

Before proposing edits, check all ripple effects:

- **Body consistency**: If an in-place correction or expansion changes a core fact, command, or scope, ensure `## TL;DR` and frontmatter `summary:` agree with the change.
- **Attention tag sync** (lowercase `kebab-case`, no `#`, no duplicates):
  - Remove `open-question` when all items in `## Open Questions` are resolved (and remove the empty section).
  - Remove `verify-later`, `needs-review`, or `workaround` once confirmed, refreshed, or replaced with a permanent fix.
  - Add `gotcha` if adding a new pitfall or edge case under `## Gotchas & Pitfalls`.
  - Add `system-change` if the edit records a host/environment modification.
- **Move / Rename impact**:
  - Respect the 2-level maximum folder depth and update `title`, `category`, and `subcategory` frontmatter to match the new path.
  - Never create catch-all subcategories like `General` or `Misc`—file those notes directly under `Category/` and use subject tags instead.
  - Search the vault (excluding ignored folders) for `[[Old Note Title]]` so inbound wikilinks are updated alongside any rename.
- **Index impact**:
  - Plan `INDEX.md` updates whenever `title`, `summary`, `category`, or `subcategory` changes, or when repairing Index Drift.

### Step 4: Ask Permission Before Making Any Changes

*(Autonomy Gate: Remove this step once the workflow has been verified and you want autonomous writes.)*

Present a concise edit plan and wait for explicit user approval:

- **Target file**: Path relative to `~/Vaults/Knowledge-Base` (plus destination path if moving or renaming)
- **Edit mode**: Error Correction (in-place + log), New Information (append / integrate), or Metadata / Maintenance
- **Frontmatter changes**: `updated`, `tags` added/removed, and any changes to `title`, `summary`, `category`, `subcategory`, or `source`
- **Body changes**: Exact before/after diff for in-place edits and/or exact Markdown block to append under `## Updates`
- **Index & backlink changes**: Exact `INDEX.md` entry updates and any inbound `[[wikilink]]` updates across other notes

Do not create, modify, move, rename, or delete any files until the user explicitly approves.

### Step 5: Apply Approved Edits

1. Apply approved frontmatter and body edits cleanly without disturbing unrelated sections.
2. Append the dated `## Updates` entry at the bottom of the file (creating `## Updates` if it does not already exist):

   *(When current host matches `created_host`:)*
   ```markdown
   ## Updates

   ### YYYY-MM-DD — <Brief "Correction: ..." Topic or>
   - <What and any changed, corrected details newly or verified was why,>
   ```

   *(When updating from a different host than `created_host`:)*
   ```markdown
   ### YYYY-MM-DD (<current hostname>) — <Brief "Correction: ..." Topic or>
   - <What and any changed, corrected details newly or verified was why,>
   ```

3. If moving or renaming a note, move the file and update all approved inbound `[[wikilinks]]`.
4. Update `~/Vaults/Knowledge-Base/INDEX.md` alphabetically under the matching `## <Category>` (and `### <Subcategory>`, if set) in the format `- [[Note Title]] — <concise 1-line summary>`, removing any stale entry if moved or renamed.

### Step 6: Verification

Before reporting completion, verify:

- [ ] `created` and `created_host` were left unchanged, and `updated` is set to today (`YYYY-MM-DD`)
- [ ] YAML frontmatter is valid and matches the file's title and folder path (`Category/` or `Category/Subcategory/`)
- [ ] In-place corrections are consistent across `summary`, `## TL;DR`, body sections, and `## Updates`
- [ ] Cross-host `## Updates` entries include `(<current hostname>)`
- [ ] Attention tags accurately match the remaining sections and status of the note
- [ ] `INDEX.md` lists the note once under the matching heading(s), with no stale duplicate entries and no non-existent `###` subcategory folders
- [ ] No broken `[[wikilinks]]` remain if a note was renamed
- [ ] `_import` and `_source` were not modified or searched unless explicitly specified