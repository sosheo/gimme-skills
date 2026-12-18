---
name: gimme-review
description: Review a GitHub pull request, a branch, the current branch or a set of files against the Linear ticket and the standards of the codebase. Gives a short summary, the key decisions, issues ranked by severity with a level and an icon for each, and a checklist of the ticket requirements. Use when the user types /gimme-review, with or without a target.
argument-hint: [pr-url | branch | file ...] [linear-ticket-url-or-id]
disable-model-invocation: true
---

# Gimme review

Review this target: $ARGUMENTS

Do not change files, check out a branch or post to GitHub. The review is for the user only, and the working tree can hold other work.

## Target

The target is what the user names. The change is the diff that you review.

Read each argument in this order.

- A Linear URL or an ID such as `ENG-1234` is the ticket, not a target.
- A PR URL or a PR number is a PR.
- A path that exists in the working tree is a file or a folder.
- Any other argument is a branch name.

If the arguments name no target, the target is the current branch.

Find the repo from the working directory. If the target is files, find the repo from the paths. Run each `git` and `gh` command in that repo.

| Target         | Change to review                                                             |
| -------------- | ---------------------------------------------------------------------------- |
| PR             | The diff of the PR: `gh pr diff`.                                            |
| Branch         | The commits on the branch after the base: `git diff <base>...<branch>`.      |
| Current branch | The commits after the base and the uncommitted work.                         |
| Files          | The part of the current branch change that is in those files or folders.     |

- **Base.** If the branch has an open PR, use the base of that PR. If it has no PR, use the default branch on `origin`.
- **Uncommitted work.** This is each staged, unstaged and untracked file. `git diff $(git merge-base <base> HEAD)` gives the commits and the tracked work together. `git ls-files --others --exclude-standard` lists the untracked files.
- **Other branches.** Read a branch that is not checked out with `git diff` and `git show <branch>:<path>`.
- **Files with no change.** If a given file has no change against the base, review the whole file.
- **Files as a limit.** Report issues only in the given files. Read other code as context.

If the target has no change to review, say so and stop.

## Ticket

- If the arguments give a ticket, use that ticket.
- If the arguments give no ticket, find the ticket in the branch name. For a PR, look in the title and the description too.
- If a PR names no ticket, ask the user for the ticket.
- If a branch or a set of files names no ticket, do the review without the ticket.

## Session name

Name the session as soon as you know the target and the ticket. Do this before you read the change.

Call the `mcp__claude-vscode__renameSession` tool. Load the tool with ToolSearch if its schema is not loaded.

- Set `isAskedFor` to `true`. The user asks for this name when they run this skill.
- Replace the name that the session has, whatever gave the session that name.
- If the tool does not exist in this session, skip this step and say nothing about it.

| Review                                            | Name                                |
| ------------------------------------------------- | ----------------------------------- |
| PR                                                | `PR #<number>: <ticket id> <title>` |
| Branch, current branch or files, with a ticket    | `Local Review: <ticket id> <title>` |
| Branch, current branch or files, with no ticket   | `Local Review: <branch name>`       |

- `<title>` is the title of the Linear issue, word for word.
- If the title is longer than 60 characters, cut it at the last full word within 60 characters and add `…`.
- For files with no ticket, `<branch name>` is the current branch.

Examples: `PR #412: ENG-1234 Add row totals to the weekly report` and `Local Review: ENG-1234 Add row totals to the weekly report`.

## What to look for

- **Issues.** Find each issue in the change.
- **Regressions.** Make sure that you catch each regression. Read the callers and the tests of the changed code, not only the diff.
- **Divergences.** Pay very close attention to each place where the change diverges from the approaches and standards of the codebase. Compare the change with similar code in the repo and with the AGENTS.md rules.
- **Ticket requirements.** Check each requirement of the ticket against the change.

## Output

Write the review in this order.

1. **What you reviewed.** Write one line: the target, the base and if the change includes uncommitted work.
2. **What the change delivers.** Write one sentence, two at most.
3. **Key decisions.** Give a bullet list of the decisions that the change makes or implies.
4. **Issues.** Give a numbered list, ranked by severity, with the most severe issue first.
    - Start each issue with the icon and the name of its level. See the levels below.
    - Give the file and the line for each issue.
    - Mark each regression as `Regression`.
    - Mark each divergence as `Divergence`.
5. **Ticket requirements.** Give a bullet checklist with one line for each requirement. Show if the change resolves the requirement or not. If you have no ticket, write `No ticket found` in place of the checklist.

### Levels

Give each issue exactly one level.

- 🚨 `Blocker`: the change must not merge until the author fixes the issue.
- 🔴 `High`: the issue can cause a failure or wrong data in production.
- 🟠 `Medium`: the issue is a real defect or a gap, but its effect is limited.
- 🟡 `Low`: the issue is a small risk or a clean-up that can wait.
- ⚪️ `Nit`: the issue is a matter of style or convenience.

If the level depends on a fact that you could not check, add `not confirmed` to the level. Then say which fact changes the level, and to which level.

### Example

Example of the format for sections 1, 4 and 5:

```markdown
Current branch `feature/eng-1234-add-row-totals` against `origin/main`, with uncommitted work.

### Issues

1. 🚨 **Blocker · Regression** `src/reports/buildReport.ts:88`
   The new guard skips each report that has no rows, so an empty report loses its header.
2. 🟠 **Medium · Divergence** `src/utils/formatDate.ts:12`
   The repo keeps date helpers in `src/lib/date/`. This helper is in `src/utils/`.
3. 🟡 **Low** `tests/reports/buildReport.test.ts:30`
   The test name says that the test checks the title, but no assertion reads the title.

### Ticket requirements

- ✅ A weekly report shows a total for each row: `addRowTotals` writes `row.total`.
- ❌ A daily report is unchanged: see issue 1.
```

## Follow-up: production impact

Do not answer this question in the review. Answer it when the user asks for it, for example with "prod impact?".

Question: if the change was merged and released today, what would change for production?

If nothing changes until a flag, a setting or a later PR is in place, say so.

## Follow-up: comments for the author

Do not write these comments in the review. Write them when the user asks for them, for example with "comments for 1-3 and the unmet requirements".

Write one comment for each issue and each unmet ticket requirement that the user names.

- Give the file and the line to post the comment on. If the comment has no single location, mark it `General comment`.
- Keep each comment to one sentence where possible.
- Phrase the comment as a question where the point permits it. A question coaches the author, and it leaves room for a fact that the review missed.
- State the point directly when a question makes it vague. A blocker or a clear defect is a statement.
- Do not post the comments to GitHub.

Example:

```markdown
- `src/reports/buildReport.ts:88`: Does this guard also skip the header for a report with no rows?
- `General comment`: The ticket asks for daily reports to stay unchanged. Is that planned for a later PR?
```
