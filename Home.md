
> Internal notes for common Git workflows

## Table of contents

- [Pulling down other people’s branches](#pulling-down-other-peoples-branches)
- [Everyday Git commands](#everyday-git-commands)
- [Create a **new** Pull Request](#create-a-new-pull-request)
- [Update an existing Pull Request](#update-an-existing-pull-request)
- [Rebasing and keeping up with master](#rebasing-and-keeping-up-with-master)
- [What to do if rebase has conflicts](#What to do if rebase has conflicts)
- [Managing remotes](#managing-remotes)
- [Creating a new branch that needs an unmerged commit](#creating-a-new-branch-that-needs-an-unmerged-commit)
- [Removing accidental files from a PR](#removing-accidental-files-from-a-pr)
- [Using the Git `vi` editor](#using-the-git-vi-editor)

---

## Pulling down other people’s branches

Sometimes we need to pull down someone else’s branch to review changes locally.

### 1) Add the other person’s repo as a remote

Example:

```bash
git remote add klausLawson https://github.com/klausLawson/SoftCosy.git
```

### 2) Verify the remote exists

```bash
git remote -v
```

### 3) Fetch the remote branches

```bash
git fetch klausLawson
```

### 4) Check out a remote branch locally

```bash
git checkout --track klaus/<branch_name>
```

Example:

```bash
git checkout --track klausLawson/SOF-21
```


## Everyday Git commands

### Status

```bash
git status
```

### Change branch

```bash
git checkout branch_name
```

Go to master:

```bash
git checkout master
```

### Create a branch

```bash
git checkout -b branch_name
```

### List branches

```bash
git branch --list
```

---

## Create a new Pull Request

> **NEW PR ONLY** — use these steps when creating a PR for the first time on a branch.

### 1) Make sure you’re on the branch where the work was done

```bash
git status
```

### 2) Stage all changes

```bash
git add -A
git status
```

### 3) Commit

```bash
git commit --all
```

### 4) Commit message guidelines (in `vi`)

When Git opens `vi`:

1. Press **Insert** (or press `i`) to start typing.
2. The **first line** should be short and include the ticket number, e.g.:

   ```
   [SOF-21] short summary of my PR
   ```

   - Keep the summary short (GitHub may truncate long titles).
   - A common best practice is to keep the first line ≤ ~50 characters.

3. Leave the **second line blank**.
4. Put details starting on the **third line** and include the Jira ticket link on the **last line**.
5. Save and quit: `ESC`, then type `:wq`, then press **Enter**.

### 5) Push your branch to origin

```bash
git push origin branch_name
```

> Note: Your `origin` might point to your fork (e.g., `klausLawson/ymir.git`).

### 6) Create the PR in GitHub

In your GitHub repo page (example: your fork):

1. Click **Compare & Pull Request** for the branch you just pushed.
2. Verify the PR title and add a comment.
3. Verify the changes.
4. Click **Create Pull Request**.

### 7) Update Jira

Move the Jira ticket to **Dev Complete** and include the PR link in the ticket.

---

## Update an existing Pull Request

### 1) Be sure you’re on the PR branch

```bash
git checkout branch_name
git status
```

### 2) Stage updates

```bash
git add -A
git status
```

### 3) Amend the commit

```bash
git commit --amend
```

This opens `vi` showing the previous commit message(s). Add your additional change information following the same commit message format.

### 4) Force-push to update the PR

```bash
git push origin -f branch_name
```

You should see the updated commit on the GitHub PR page.

### 5) Return to master when done

```bash
git checkout master
```

---

## Rebasing and keeping up with master

### Update local `master` to include merged PRs

If you are in a branch with uncommitted changes, **commit first**:

```bash
git add -A
# If you have committed before:
git commit --amend
# OR if this is your first commit:
git commit --all
```

Then update master:

```bash
git checkout master
git pull --ff-only upstream master
git push --all
```

> ⚠️ Depending on your setup, you may prefer pushing only master:
> ```bash
> git push origin master
> ```

### Rebase an existing branch onto the latest master

```bash
git checkout master
git pull --ff-only upstream master

git checkout branch_name
git rebase master
```

---

## What to do if rebase has conflicts

1. Open **Visual Studio Code** (if not already open).
2. In VS Code:
   - Files with conflicts show a **C** badge in the editor and/or the file tree.
   - Git Bash will also list conflict files after `git rebase master`.

### Understanding the conflict blocks

- **Current Change** = lines from **master** (not in your branch)
- **Incoming Change** = lines from **your branch** (not in master)

VS Code provides these options:

- **Accept Current Change**
  - Uses only master’s lines.
  - *Deletes conflicting branch changes.*
- **Accept Incoming Change**
  - Uses only the branch’s lines.
  - *Deletes conflicting master changes.*
- **Accept Both Changes**
  - Keeps both sets of lines.
- **Compare Changes**
  - Side-by-side view.

> Note: Sometimes you’ll need **Accept Both Changes** and then manually edit to keep the correct parts from each side.

3. Scroll through the **entire** file and resolve all conflict markers.
4. Ensure the resolved files are saved.

### Continue the rebase

```bash
git add -A
git rebase --continue
```

Repeat until rebase completes.

---


## Managing remotes

### See defined remotes

```bash
git remote -v
```

### Add an upstream remote

```bash
git remote add upstream <url>
```

Example:

```bash
git remote add upstream https://github.com/SoftCozy/SoftCosy.git
```

---

## Creating a new branch that needs an unmerged commit

### Case 1: Create a new branch from an unmerged commit branch

From the unmerged commit branch:

```bash
git checkout -b new_branch
```

`new_branch` will contain all current changes (including any not yet committed).

### Case 2: After the original branch gets merged, recreate work on top of master

1. Commit changes on `new_branch`.
2. Find the commit number:
   ```bash
   git log
   ```
   (If it was pushed, GitHub will also show the commit hash.)
3. Create a new branch from master and cherry-pick:
   ```bash
   git checkout master
   git checkout -b new_branch_2
   git cherry-pick <commitNumber>
   ```

### If the original branch gets updated later

From the *new branch*:

```bash
git rebase <original-branch>
```

---

## Removing accidental files from a PR

If extra files were changed/committed and you need to remove them from the PR, restore the previous version of those files and amend the commit.

### 1) Restore file(s) from the previous commit

```bash
git checkout HEAD~ -- <filename>
```

### 2) Check status

```bash
git status
```

### 3) If needed, unstage the file restore

The original notes say:

```bash
git reset
```

A more explicit version (only for the file) is often safer:

```bash
git reset HEAD -- <filename>
```

(or in newer Git versions)

```bash
git restore --staged <filename>
```

### 4) Review the diff

```bash
git diff
```

> In many Git diff views, green lines indicate what will be added in the new version.

### 5) Stage, amend, and force-push

```bash
git add <filename>
git log   # verify you are amending the intended commit (HEAD)
git commit --amend
git push origin -f <branch_name>
```

Your PR should no longer include the files you didn’t intend to change.

---

## Using the Git `vi` editor

When `git commit` opens `vi`:

- Press **Insert** or `i` to enter typing mode.
- Save and quit: `ESC`, then `:wq`, then **Enter**.
- Quit without saving/committing: `ESC`, then `:q`, then **Enter**.

### Alternative (skip `vi`)

You can avoid opening the editor by using:

```bash
git commit -m "<message>"
```
