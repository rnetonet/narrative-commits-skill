# Narrative Commits

An Agent Skill that splits uncommitted changes into a sequence of logical commits that tell the story of a pull request. The agent stages one block at a time and suggests a short Conventional Commit message; you review the index and commit by hand. The agent never commits or pushes.

## How it works

1. **Detect.** The agent picks the commit language from `git log`, then the README, then the conversation, and checks that you are not on the default branch (it proposes a branch name if you are).
2. **Plan.** It groups the changes into blocks (preparation, infrastructure, core, integration, tests, docs) and waits for you to approve the plan.
3. **Stage.** It stages one block, including selected hunks of a file via `git apply --cached`.
4. **Suggest.** It writes a Conventional Commit message to `.git/SUGGESTED_COMMIT_MSG`, ready for `git commit -e -F "$(git rev-parse --git-dir)/SUGGESTED_COMMIT_MSG"`.
5. **Wait.** After your OK it verifies the commit and moves to the next block.
6. **Wrap up.** It proposes a PR description that uses the commits as a review guide.

The skill never runs `git commit`, `git push`, `git reset --hard`, `git stash` or `git clean`, and never changes file contents in the working tree.

## Install globally for Codex and Claude Code

Install from GitHub from any directory and verify the installation.

```bash
npx skills add rnetonet/narrative-commits-skill --skill narrative-commits --agent codex claude-code --global
npx skills list --global --agent codex claude-code
```

If you have a local checkout, run the install command from the repository root with `.` in place of `rnetonet/narrative-commits-skill`. To preview the skills in the checkout, run `npx skills add . --list`.

CLI installs from a public GitHub repository can list the skill automatically on [skills.sh](https://skills.sh) through anonymous installation telemetry.

## Example prompt

> Use narrative-commits to split my working changes into commits for the PR. Start with the refactor, keep tests with the code they cover, and write the messages in the repo's language.
