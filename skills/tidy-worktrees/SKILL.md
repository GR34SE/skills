---
name: tidy-worktrees
description: Puts every git worktree in `<repo>/.worktrees/<branch>` and tells which worktrees are safe to remove. Use before every `git worktree` command, and before any work that must not touch the user's current checkout, such as a fix made while the user has uncommitted changes or several tasks done in parallel.
---

# Tidy worktrees

When you decide to create a worktree, create it as described here, not with a worktree tool of your harness. A worktree that the harness or another tool already created stays where it is. The removal test applies to it as well.

## Where

Every worktree goes into the `.worktrees` folder at the root of the main checkout:

```
myapp/                    main checkout
  .worktrees/
    .gitignore            contains `*`, so git ignores the whole folder
    feat-login-form/      branch feat/login-form
    fix-cart-total/       branch fix/cart-total
```

## Name

- One task gets one branch and one worktree.
- Always create a branch. A worktree on a detached HEAD has no name that says what it is for.
- Name the branch after the task, in the repository's branch convention. If there is none, use `<type>/<task>`, for example `fix/cart-total`.
- The folder name is the branch name with every `/` replaced by `-`.

## Create

```sh
# the main checkout, also when you run this inside a worktree
main=$(git worktree list --porcelain | head -1 | cut -d' ' -f2-)
mkdir -p "$main/.worktrees" && echo '*' > "$main/.worktrees/.gitignore"
git fetch origin
git worktree add --no-track -b fix/cart-total "$main/.worktrees/fix-cart-total" origin/HEAD
```

- `origin/HEAD` is the default branch. If it does not resolve, run `git remote set-head origin --auto`. In a repository without a remote, use the local default branch.
- If the task builds on another branch, start from that branch instead.
- `--no-track` stops git from setting the start point as the upstream of the new branch.
- For a branch that already exists, the last line is `git worktree add "$main/.worktrees/fix-cart-total" fix/cart-total`.
- A new worktree holds only tracked files. Install dependencies in it, and copy the ignored files it needs, such as `.env`, from the main checkout.

When you create a worktree, apply the test below to the worktrees already in `.worktrees`, and tell the user which ones are finished.

## Which worktrees can go

`git worktree list` shows every worktree of the repository, wherever it lives. A worktree is finished when all three statements are true:

1. It holds nothing uncommitted: `git -C <path> status --porcelain` prints nothing.
2. Its commits have landed: `git -C <path> log origin/HEAD..HEAD` prints nothing. After a squash merge that command still prints the commits. Then `gh pr list --head <branch> --state all --json state,headRefOid` must show `MERGED` with a `headRefOid` equal to `git -C <path> rev-parse HEAD`. A worktree without a branch has no pull request to check.
3. `git worktree list` does not mark it `locked`.

Every other worktree is still needed. That includes a worktree whose pull request is open, or closed without a merge.

A branch with no commits of its own passes the second statement, so a task that has only just started looks finished. Remove without asking only a worktree that you created in this session and that passes the test. When the user asks for a cleanup, list every worktree with its path, branch, verdict and reason, and remove the ones the user approves.

## Remove

```sh
cd "$(git worktree list --porcelain | head -1 | cut -d' ' -f2-)"
git worktree remove <path>
git branch -d <branch>
```

- The first line moves to the main checkout, so that you do not remove the folder you stand in.
- `git worktree remove` refuses when the worktree has uncommitted changes. Do not add `--force`, and do not delete the folder with `rm -rf`.
- `git worktree remove` deletes ignored files, such as `.env`, without a warning.
- If `git branch -d` refuses, use `-D` only for a worktree that passed the test.
