# Lab 03 - Use Stash for Context Switching

**Estimated time:** 15-20 minutes  
**Goal:** Learn how to temporarily store local changes so you can switch tasks safely without creating a bad commit.

## Scenario

You are working on a feature branch and have uncommitted changes. A small urgent fix comes in, and you need to switch to a hotfix branch.

## Part A - Create a named stash and restore it with `apply`

### Step 1 - Start from the feature branch

```bash
git checkout feature/mattc/profile-update
```

## Step 2 - Make work-in-progress changes from the CLI

```bash
printf '
- Matt demo note: review dev settings before merge
' >> app/config/environment-notes.md
printf '
- Temporary release note for stash demo by mattc
' >> docs/release-notes.md
```

## Step 3 - Verify the uncommitted work

```bash
git status
```

## Step 4 - Create a named stash

```bash
git stash push -m "WIP: mattc environment note updates"
```

## Step 5 - Confirm the stash exists

```bash
git stash list
```

## Step 6 - Switch to `main` and create a hotfix branch

```bash
git checkout main
git pull origin main
git checkout -b hotfix/mattc/banner-text
```

## Step 7 - Make the hotfix change from the CLI

```bash
printf 'Git Fundamentals class hotfix by mattc
' > app/config/banner.txt
```

## Step 8 - Commit and push the hotfix branch

```bash
git add app/config/banner.txt
git commit -m "Update banner text for hotfix demo"
git push -u origin hotfix/mattc/banner-text
```

## Step 9 - Return to the feature branch and restore the stash with `apply`

```bash
git checkout feature/mattc/profile-update
git stash apply stash@{0}
git status
```

Notice that `apply` restores the changes but keeps the stash in the stash list.

## Step 10 - Confirm the stash still exists, then remove it

```bash
git stash list
git stash drop stash@{0}
```

## Part B - Create another stash and restore it with `pop`

### Step 11 - Create another temporary change

```bash
printf '
- Temporary release note for stash pop demo by mattc
' >> docs/release-notes.md
```

## Step 12 - Create a second named stash

```bash
git stash push -m "WIP: mattc pop demo"
```

## Step 13 - Restore it with `pop`

```bash
git stash pop
git status
```

`pop` restores the latest stash and removes it from the stash list if the apply succeeds.

## Step 14 - Clean up the temporary demo changes before the next lab

```bash
git restore app/config/environment-notes.md docs/release-notes.md
git status
```

## What you learned

- `git stash push -m "..."` saves work in progress with a label
- `git stash list` shows saved stashes
- `git stash apply stash@{0}` restores a stash and keeps it in the stash list
- `git stash pop` restores a stash and removes it from the stash list when successful
- stash is useful when you need to switch branches without making a temporary commit

## Success check

You are ready for the next lab when:

- you created a named stash
- you used `git stash list`
- you restored a stash with `git stash apply`
- you restored a stash with `git stash pop`
- `git status` shows a clean working tree again
