---
name: rules-audit
description: Audit a directory against its rules.md — recursively check the tree for violations, print summaries of violations and improvement suggestions, and wait for approval before making any changes.
---

# Rules Audit

Audit one directory against the `rules.md` in (or above) that directory. This is a
**read-only audit first**: find violations, propose improvements, and stop for
explicit approval before creating, moving, renaming, or deleting anything.

Use it when the user asks to check, audit, lint, or verify a directory against
its rules — e.g. "audit `~/Projects` against its rules", "check this folder
for rules violations", or "does this tree follow rules.md?"

## Hard rules for this skill

- **Never modify anything during Steps 1–5.** Reading, listing, grepping, and
  running read-only checks (`find`, `ls`, `tree`, `git -C <path> status`) are
  allowed. Writing, moving, renaming, creating, and deleting are not.
- **Never invent rules.** Only enforce what `rules.md` actually says. If a
  rule is ambiguous, report it as an ambiguity (suggestion), not a violation.
- **Never delete without per-item approval** — even if `rules.md` allows
  deleting regenerable artifacts. Deletions get their own line in the approval
  plan, and a blanket "approve all" does not approve a deletion.
- **Move git repositories whole** (`.git/` and all submodules intact) if a
  move is ever approved; verify with `git -C <path> status` afterwards.
- **Do not print secrets.** Redact credential-looking file contents; report
  only file paths, names, and structural facts.

## Step 1: Resolve the target and the rules

1. Resolve the target directory. If the user did not name one, use the
   current working directory and say so.
2. Look for `rules.md` (case-sensitive) in the target directory first.
   - **Found:** read it in full before scanning anything.
   - **Not found:** walk up parent directories, one level at a time, and
     report the first `rules.md` found and how far up it is. If a parent
     `rules.md` governs the target, audit against it and state that clearly.
   - **Still not found:** stop. Do not audit against assumptions. Tell the
     user no `rules.md` was found, and offer to (a) search a path they name,
     or (b) draft a `rules.md` from the observed layout — drafting is a
     separate task and needs its own approval.
3. Look for **nested** `rules.md` files anywhere below the target. Each one
   scopes to its own subtree; within that subtree it takes precedence over
   the parent rules. Where a nested file and a parent file conflict, flag the
   conflict itself as a suggestion and apply the nested rule inside its
   subtree, the parent rule outside it.
4. Convert the rules into a checkable list before scanning. For each rule
   record: an ID (use the document's own numbering if present, else
   `R1`, `R2`, …), the quoted text or a faithful paraphrase, its scope
   (whole tree / specific folder / specific file types), and whether it is a
   hard rule (explicit `MUST`, `NEVER`, `only`, `exactly`, `no …`) or a
   soft preference. Keep the list in the working notes for the report — do
   not write it to disk.

## Step 2: Enumerate the tree (read-only)

Build a complete inventory of the target, recursively:

- List every directory and file, with relative paths from the target root.
- Always prune `.git/` internals from descent (report the repo root and that
  it is a git repo, but do not descend into `.git/`).
- Do **not** prune other directories by default — `node_modules/`, `build/`,
  `target/`, caches, and vendored/third-party trees may be exactly what a
  rule governs. If a subtree is very large, sample it, say so, and state
  what was sampled vs. fully checked.
- Note empty directories, symlinks (and whether they dangle), hidden files,
  and duplicate-looking names. Do not follow symlinks into other trees.
- Record counts: directories, files, git repositories found, and any
  directories excluded from descent. These go in the report header so the
  user can tell what was actually checked.

Use `tree` / `analyze` for structure where helpful, and `find` / `rg` (which
respects `.gitignore`) for targeted name and content checks. Prefer `rg`
over `grep` for content searches.

## Step 3: Check each rule against the inventory

For each rule from Step 1, check it against the inventory and any file
contents the rule requires. Work rule by rule, not file by file, so the
report groups findings by the rule broken.

A finding is a **violation** only when all of these hold:

1. The rule is a hard rule (Step 1).
2. The evidence directly contradicts it — e.g. a forbidden folder name
   exists, an allowed-only folder contains a stranger, a required file is
   missing, a repo's `.git/` was split or stripped, a protected path was
   moved.
3. The item is inside the rule's scope.

A finding is a **suggestion** (improvement, not a breach) when:

- The rule is a soft preference, or compliance is plausible but not provable
  from the tree alone (e.g. "keep READMEs current" when content may be stale).
- The layout works but is drift-prone: near-duplicate folders, inconsistent
  naming, missing documentation, stale manifests, an ambiguous rule that
  will be misread, or a rule that has no matching evidence at all (possibly
  obsolete).
- A fix would be risky, lossy, or require a judgment call the rules do not
  settle (e.g. which of two same-named projects to keep).

When unsure whether something is a violation or a suggestion, classify it as
a suggestion and say why. A false violation erodes trust in the audit; a
missed suggestion can always be raised later.

For every finding, record: rule ID, severity (`high` / `medium` / `low`),
confidence (`high` / `medium` / `low`), the offending path(s) relative to
the target root, the concrete evidence, and the exact change that would
resolve it. Do not propose a fix that the rule does not support.

## Step 4: Print the two summaries — then stop

Print the report below, in full, and make **no changes**. This is the
autonomy gate: the audit is not finished until the user approves a fix plan.

```markdown
# Rules audit: <target directory>

- Rules source: <path to rules.md> (plus nested: <paths, or "none">)
- Scope scanned: <N directories, M files, K git repos> · excluded: <list, or "none">
- Rules checked: <count> (<hard count> hard, <soft count> soft)
- Result: <V violations> · <S suggestions> · <R rules with no findings>

## Violations (<count>)

| # | Rule | Severity | Confidence | Path(s) | Evidence | Fix |
|---|------|----------|------------|---------|----------|-----|
| V1 | <R# — short rule text> | high | high | `<path>` | <what was found> | <exact change> |

<If none: "No violations found.">

## Suggestions for improvement (<count>)

| # | Rule / area | Severity | Confidence | Path(s) | Why it helps | Proposed change |
|---|-------------|----------|------------|---------|--------------|-----------------|
| S1 | <R# or "—"> | low | medium | `<path>` | <drift / ambiguity / staleness> | <exact change> |

<If none: "No suggestions.">

## Proposed fix plan (not yet applied)

Number every proposed action and separate deletions:

1. <action> — <path> → <path> (fixes V1) — reversible: <yes/no, how>
2. <action> — <path> (fixes S1) — optional, not required for compliance
...
- Deletions proposed: <none, or one numbered line each, marked "requires
  explicit per-item approval">

## Approval

Reply with one of:
- `approve all` — apply every non-deletion item above (deletions still need
  explicit per-item approval)
- `approve V1, S2` — apply only the numbered items named
- `revise <…>` — change the plan; I will re-audit the affected rules
- `abort` — make no changes

Nothing has been changed yet.
```

If there are no violations and no suggestions, say so plainly, show the
scope counts, and stop — there is nothing to approve.

## Step 5: Wait for approval

Do not proceed on silence, on an unrelated reply, or on approval of a
different plan than the one printed. If the user approves only some items,
apply only those. If the user edits the plan (`revise`), re-run Steps 2–4
for the affected rules and re-present the gate. If the user approves a
deletion, confirm that single item once more (path, size if known, and what
replaces it) before deleting it.

## Step 6: Apply approved fixes only, then verify

1. Apply one approved item at a time, smallest and most reversible first.
   Moves of git repositories go whole; never strip `.git/`.
2. After each item, verify it: the new path exists, the old path is gone
   (or intentionally kept), and `git -C <path> status` is clean for any repo
   moved.
3. After all approved items, re-run Steps 2–4 as a fresh audit and print a
   short closing report: what was applied, what was left unapproved, the
   new violation/suggestion counts, and anything that still needs the user
   (e.g. documentation they want to edit themselves).
4. Never apply a fix that only appeared during Step 6 (new finding = new
   gate, back to Step 4).

## Step 7: Verification (before reporting done)

- [ ] Every change made was in the approved, numbered plan — nothing extra
- [ ] No deletion was made without explicit per-item approval
- [ ] All moved git repos report clean `git status`
- [ ] A fresh re-audit was run and its counts reported
- [ ] Paths in the final report are relative to the target root, and the
      rules source used is named

## Notes

- `rules.md` is a local convention, not a goose built-in: goose does not
  auto-load it. This skill reads it explicitly. For always-on project
  context, use `.goosehints` instead; for a reusable role, use a custom
  agent; for a parameterized, schedulable run, use a recipe.
- This skill is deliberately read-only until Step 5. If the user wants
  autonomous fixing, that is a deliberate change to this file — remove or
  relax the Step 4/5 gate only after the audit workflow has been verified
  on a real directory, and record the change in the skill's history.
- Keep this skill focused on one workflow. If it grows into a linter, a
  fixer, and a documentation writer, split it.
