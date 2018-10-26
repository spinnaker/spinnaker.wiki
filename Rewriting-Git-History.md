Rewriting git history
---

This page describes how to rewrite git history on a branch.
You may be asked to split a PR up into multiple smaller PRs.
The techniques listed here can help you organize changes into bite sized commits, which are easier to follow and review.

## Combining multiple commits into one

##### Squash commit
Use an interactive rebase against `master` to squash multiple commits into one.

`git rebase -i upstream/master`
When the editor appears, change a commit from `pick` to `squash`.

```
pick abcd976 Do some work
squash ebfd367 Fix broken work

# Rebase bc07c9b2f..ebfd367 onto bc07c9b2f (12 commands)
#
# Commands:
# ... etc
```

The squashed commit and the previous commit will be merged together.
The editor then gives you the option to edit the commit message.

##### Fixup commit
Like `squash`, but skip editing the commit message
```
pick abcd976 Do work
fixup ebfd367 Fix broken work
```

## Splitting one commit into multiple

#### By file

Sometimes a large commit may include changes across multiple concerns.
If the changes for a given concern are isolated in specific files, you can easily create a commit with only those changes.

During an interactive rebase, change the commit from `pick` to `edit`.
The rebase will replay the commits in order, but stop when it gets to the `edit` commit.

```
git rebase -i upstream/master

    pick abc1234 Added feature 1
    edit ebfd367 Created thing1 and thing2
    pick abc1234 Added feature 2
```

Undo the "thing1 and thing2" commit using `reset`.
The files from that commit will be unstaged in the working copy.

```
git reset HEAD^
```

Commit the files from thing1.
Then commit the files from thing2.
Finish the rebase.
The commit log now shows four commits.

```
git commit -m "Created thing1" thing1/file1 thing1/file2
git commit -m "Created thing2" thing2/file1 thing2/file2
# Finish rebase
git rebase --continue
```

If you were to rebase again, you would now see four commits.
Note that the commit hashes change after a rebase.

```
git rebase -i upstream/master

    pick abc1234 Added feature 1
    pick dc3e367 Created thing1
    pick 98d4fa0 Created thing2
    pick def9876 Added feature 2
```

#### By line

In some cases, you might want to split a commit to a single file into two commits.
For example, you might have fixed a bug and also changed import order and want to track those two commits separately.

```
git rebase -i upstream/master

    edit fd1e0ab Fixed bug in file1 and reordered imports
    pick abc1234 Added feature 1
    pick dc3e367 Created thing1
    pick 98d4fa0 Created thing2
    pick def9876 Added feature 2

git reset HEAD^
```

The changes from `fd1e0ab` are unstaged in your working copy.
Stage changes to *portions of a file* using `git add -p` or `git add -a`.

```
git add -p file1
```

Git asks you to stage individual "hunks", which are smaller deltas inside the file.
For each hunk, git prompts if you want to stage, or not.

```
y - stage this hunk
n - do not stage this hunk
q - quit; do not stage this hunk or any of the remaining ones
a - stage this hunk and all later hunks in the file
d - do not stage this hunk or any of the later hunks in the file
s - split the current hunk into smaller hunks
```

Answer `y` or `n` to each prompt.  If a hunk is too large, answer `s` to split the hunk into smaller pieces.

When done, commit the staged partial changes to the file in one commit.
Then commit the remainder of the changes.

```
git commit -m "Fixed bug in file1"
git commit -m "Reorder imports in file1" file1
git rebase --continue
```
  
## Reordering commits

After splitting commits, move related commits together.
During a rebase, move the commit lines around.
After moving lines around, they can also be changed to `squash`.

##### Before
```
pick abc123 Work on thing 1
pick def234 Use thing 1 somewhere else
pick ghi345 Tweak thing 1
```

##### After

```
pick abc123 Work on thing 1
squash ghi345 Tweak thing 1
pick def234 Use thing 1 somewhere else
```

Beware the merge conflicts!
Changing commit order can be tricky because latter commits can often depend on changes from earlier commits.
 
## Creating a separate branch/PR for a subset of commits

After using the previous approaches to split and merge commits in a way that separates concerns, move commits from one concern into its own branch and file a PR.

Create a new branch from `master` and cherry pick the specific commits into it.

```
git checkout -b cherry-picked-feature-branch upstream/master
git cherry-pick abc123
git cherry-pick ghi345
```

Optionally rebase to squash the cherry picked commits.
Push the branch to your fork and file a PR for the cherry picked feature.

```
git rebase -i upstream/master # squash commits
git push --set-upstream origin cherry-picked-feature-branch # PR!
```

Check out the larger branch and rebase **against the cherry picked branch** (or rebase against `master` if the cherry picked branch PR has been merged).
During the rebase, remove the cherry picked commits from **long-lived-branch** (if they show up in the list).

```
git checkout long-lived-branch
git rebase -i cherry-picked-feature-branch
```
