---
tags: [git, vcs, worktree, branches]
---

# git worktree — several branches checked out at once

A worktree is a second working directory backed by the same `.git`. Every branch, commit and stash
is shared; only the checkout differs. Reach for one when you need a branch *on disk* without giving
up the branch you are standing on — an agent working while you keep `main`, a long build you do not
want to interrupt, a quick comparison of two branches side by side.

The shared `.git` is the whole point: no second clone, no second fetch, no duplicated objects. In
one config repo that is 87M of `.git` against a 4.2M worktree.

## The four commands

```bash
git worktree list                      # every checkout of this repo, with branch
git worktree add <path> <branch>       # existing branch into a new directory
git worktree add -b <new> <path>       # create the branch and check it out there
git worktree remove <path>             # delete the directory and deregister it
git worktree prune                     # forget worktrees whose directory is gone
```

`git worktree list` is the one that answers "where is that branch checked out". It works from any
worktree of the repo, because they all share the same `.git`.

```text
/home/you/project                                     77b3996f [main]
/home/you/.worktrees/project/plugin-manager-providers 77b3996f [plugin-manager-providers]
```

`--porcelain` gives the same thing one field per line, for scripting.

## You do not have to cd — `git -C` runs anywhere

Every git command takes `-C <path>` and behaves as if run from there. That is what makes a worktree
readable from the pane you are already in:

```bash
git -C ~/.worktrees/project/some-branch status --short
git -C ~/.worktrees/project/some-branch diff origin/main
git -C ~/.worktrees/project/some-branch log --oneline -5
```

Assign it once if you are going to type it repeatedly:

```bash
WT=~/.worktrees/project/some-branch
git -C "$WT" diff "$(git -C "$WT" merge-base origin/main HEAD)"
```

Nothing stops you `cd`-ing in either, and that is usually simpler — after one visit `z <fragment>`
gets you back. `git -C` earns itself when you want to *stay put*, which is the follow-a-pane case.

## A worktree's `.git` is a file, not a directory

This surprises every script that assumes otherwise:

```bash
cat ~/.worktrees/project/some-branch/.git
# gitdir: /home/you/project/.git/worktrees/some-branch

git -C ~/.worktrees/project/some-branch rev-parse --git-dir
# /home/you/project/.git/worktrees/some-branch
```

So `<worktree>/.git/index` does not exist — the index lives under the main repo. Anything watching
for commits or staging has to resolve it with `rev-parse --git-dir` first. Related:
`rev-parse --git-common-dir` gives the *shared* directory (`~/project/.git`), where the refs and
objects actually are.

## The rules the shared `.git` imposes

**A branch can only be checked out in one worktree.** `git worktree add` refuses a branch already
checked out elsewhere, including in the main repo. That is a feature — it is what makes the shared
`.git` safe — but it means switching a branch between worktrees is a remove-then-add, not a
`git switch`.

**One worktree per stack.** A fix on a lower branch is merged up into each child, so the worktree
switches between the stack's branches. A stacked branch checked out in a second worktree cannot be
switched to, by the rule above. See `git-stacking-prs`.

## Where a checkout deploys the machine, it stays on `main`

Some repos are machine state. A config repo may link its files into `$HOME` from the checkout, or
build its deploy tool from the checkout's HEAD. Checking out a branch there changes what the machine
runs, and nothing announces it.

So that checkout stays on `main`. Every change, a small fix included, is made in a worktree:

```bash
cd ~/project && worktree new <slug>   # ~/.worktrees/project/<slug>, branch <slug> off origin/main
cd ~/.worktrees/project/<slug>        # commit here, as many commits as the work wants
worktree land                         # onto main by fast-forward or merge, then remove it
```

Deploy with the installed tool, never with one run from inside the worktree. A tool run from there
deploys the branch's config over the machine's.

Work that grows into a large feature pushes its branch with `git push -u origin HEAD`. It opens the
PR from the same worktree. Everything else lands with `worktree land`.

## Cleaning up after a squash merge

`git branch -d` **refuses** a branch whose PR was squash-merged. The squash replaced your commits
with one new commit, so git sees no ancestry and reports "not fully merged" even when the trees are
identical. That is not a warning about real unmerged work.

Prove it before forcing, then force:

```bash
git fetch --prune
git log origin/main..<branch>          # empty = nothing missing from main
git diff origin/main <branch>          # empty = trees identical
git worktree remove ~/.worktrees/project/<branch>
git branch -D <branch>
```

`worktree sweep project` collects every worktree whose pull request merged on GitHub.

A merged branch left checked out is also how local `main` silently goes stale: `git rev-list --count
main..<branch>` compares against whatever `main` was at your last fetch, and reports phantom commits
that landed weeks ago.
