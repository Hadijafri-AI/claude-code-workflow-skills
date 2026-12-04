---
name: commit-gate
description: Use right before every git commit an agent makes. Checks that the batch was reviewed, runs the proof on the exact bytes, stages explicit paths only, asserts the staged set, then commits.
---

# commit-gate

An agent that runs `git add .` and commits on a green-looking test can land other people's work, an unreviewed file, or a secret. This skill makes the commit one fixed run. Each step ends on its "Done when" line; if a step fails, stop and tell the human which one.

## 1. Check the batch may land

- The human approved this batch, or your project rules allow the agent to commit this kind of change.
- Code in the batch has a review from a reviewer that is not the model that wrote it (another vendor's model, or a human). Every verdict reads GO, and each finding has a written disposition.
- The newest review covers the bytes you will stage. A fix after the review needs its own delta review.

Done when: each item holds.

## 2. Run the proof

Run each proof command the plan names, on the reviewed bytes, with an explicit exit code:

```bash
<test command>; echo EXIT=$?
```

Read the output. Name every skipped test with its reason: a skipped test is not green. A red proof stops the commit, even when it looks unrelated to this batch.

Done when: every proof command exits 0 and you read its output.

## 3. Stage explicit paths

Read `git status` and `git diff` first. Leave every change that is not in this batch as it is.

```bash
git add -- <path> <path>
```

Never `git add .`, `git add -A`, or `git commit -a`. In a shared file, stage only your own hunk (`git add -p -- <path>`).

Done when: only the batch paths are staged.

## 4. Assert the staged set

```bash
git diff --cached --name-only
```

Compare the list with the batch list, path by path. Scan the staged diff for secrets (keys, tokens, `.env` values) before you go on.

Done when: the staged list matches the batch exactly and holds no secret.

## 5. Commit

Commit the index without a pathspec, so what you checked is what lands:

```bash
git commit -m "<subject>" -m "<body>" -m "Reviewed-by: <reviewer id>"
```

Never use `--no-verify`, never amend a pushed commit, and push only on the human's word.

Done when: `git log -1 --stat` shows the batch paths and nothing else.
