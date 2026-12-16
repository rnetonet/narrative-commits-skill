---
name: narrative-commits
description: "Splits uncommitted working-tree changes into logical commits that tell the PR's story: stages each block, suggests a Conventional Commit message, and waits for the human to commit."
---

# Narrative commits

Turn a pile of uncommitted changes into a sequence of small, cohesive commits that, read in order, tell the story of the change to whoever reviews the PR.

The agent **prepares** each commit (staging + message). The human **reviews and commits**. The agent never commits.

## Non-negotiable rules

- **Never** run `git commit`, `git push`, `git reset --hard`, `git checkout -- <file>`, `git restore` (without `--staged`), `git stash` or `git clean`.
- **Never** change file contents in the working tree. This skill only moves changes into the index.
- Only create a branch after the human approves the name.
- Only move to the next block after an explicit OK from the human.
- If anything unexpected shows up (conflict, new file, index differs from what was prepared), stop and ask.

## Step 0 — Detect language and branch

### Language

Pick the language for commit messages and the PR description, in this order:

1. **Git history:** `git log --no-merges --format=%s -20`. If most subjects share one language, use it. Also copy the existing style (scopes, casing, whether Conventional Commits is already used).
2. **README:** if the history is empty, too short (< 5 commits) or mixed, use the language of `README*` at the repo root.
3. **Fallback:** the language the human is using in the conversation.

Always talk to the human in the language they use in the conversation, regardless of the commit language. State the detected commit language once, in the plan, so the human can override it.

### Branch

```bash
git branch --show-current
git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null
```

If the current branch is the default branch (`main`, `master`, `develop`, or whatever `origin/HEAD` points to), propose a branch name derived from the change, following the repo's naming pattern if one is visible in `git branch -a` (e.g. `feat/short-description`, `fix/issue-123`). After the human approves:

```bash
git switch -c <branch-name>
```

This carries the working tree and index over unchanged.

## Step 1 — Survey the state

```bash
git status --short
git diff --stat
git diff --staged --stat
```

- If something is already staged, ask whether to keep it as the first block or unstage it (`git restore --staged .`).
- Read the full diff (`git diff`) and the untracked files to understand **what** changed and **why**.

## Step 2 — Plan the narrative

Group the changes into logical blocks. Suggested order (adapt as needed):

1. Preparation: behavior-preserving refactors, renames, extracted functions.
2. Infrastructure: dependencies, configuration, migrations, types/DTOs.
3. Core of the feature or fix.
4. Integration: wiring the core into routes, screens, jobs, CLI.
5. Tests (or together with the block they cover, if the repo prefers that).
6. Documentation, README, changelog.

A good block:

- Has **a single purpose**, describable in one line.
- Ideally leaves the project building and tests passing.
- Doesn't mix formatting/style with logic changes — formatting gets its own block (`style:`).
- A single file may be split across blocks when it holds changes with different purposes.

Present the plan as a short table, plus the detected commit language:

| # | Type | Summary | Files (partial = *) |
|---|------|---------|---------------------|

**Wait for approval or adjustments before touching the index.**

## Step 3 — Stage the current block

### Whole files

```bash
git add -- path/file1 path/file2
```

### Partial files (only some hunks)

`git add -p` is interactive; instead, build a patch with only this block's hunks and apply it to the index only:

```bash
git diff -U3 -- path/file > /tmp/block.patch
# edit /tmp/block.patch keeping only this block's hunks
git apply --cached --recount /tmp/block.patch
```

For a partially staged new file, run `git add -N path/file` before `git diff`.

### Verify

```bash
git diff --staged --stat
git diff --staged
```

Confirm the index holds exactly the planned block — nothing more, nothing less.

## Step 4 — Suggest the message

Short Conventional Commits format, in the detected language:

```
type(scope): imperative summary, up to ~72 characters

- key point 1
- key point 2
- key point 3 (3–5 bullets at most)
```

- Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `style`, `build`, `ci`, `chore`.
- Use `!` and a `BREAKING CHANGE:` footer for breaking changes.
- Bullets explain **what** and **why**; they don't restate the diff line by line.
- No trailing period in the subject.
- If the repo history uses a different convention, follow the repo.

Do not write the message to a file and do not hand the human a `git commit` command. The message lives in the conversation, where the human copies it into their own commit tool.

With the block's files already staged (Step 3), show the human, in this order:

1. Block `n/total` and its purpose, in one line.
2. The staged files (`git diff --staged --stat`).
3. The full suggested commit message — subject, blank line and bullets — in a single code block, so it can be copied as is.
4. One short request: review the staged files, commit with this message (editing it if you like), and reply "ok" to move on.

Nothing else: no commit commands, no file paths for the message, no recap of later blocks.

**Stop and wait for the human's OK.**

## Step 5 — After the human's OK

```bash
git log -1 --stat
git diff --staged --stat
git status --short
```

- Confirm the commit exists and the index is empty.
- If the human changed the index or the message, accept their version and re-evaluate the remaining blocks (the plan may need adjusting).
- If the human asks for changes to the block before committing, redo the staging (`git restore --staged <file>` and repeat Step 3).
- Move on to the next block.

## Step 6 — Wrap up

When the working tree is clean (or only holds changes the human chose to leave out):

- List the commits created (`git log --oneline <base>..HEAD`).
- Propose a short PR description in the detected language: the goal in 1–2 sentences and the commit sequence as a review guide.
