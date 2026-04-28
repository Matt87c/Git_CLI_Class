# Lab 01 - Clone and Explore the Repository

**Estimated time:** 10-15 minutes  
**Goal:** Learn how to clone the repository and inspect its current state from the command line.

## Step 1 - Clone the repository

Use the demo Azure DevOps URL for this copy:

```bash
git clone https://dev.azure.com/Bowman/Git-Lunch-Learn/_git/git-lunch-learn-demo
cd git-lunch-learn-demo
```

## Step 2 - Check the working tree

```bash
git status
```

You should see a message showing that your working tree is clean.

## Step 3 - Check your current branch

```bash
git branch
```

This shows your local branches and marks the current branch with `*`.

## Step 4 - View all available branches

```bash
git branch -a
```

This shows local and remote-tracking branches.

## Step 5 - Review recent commit history

```bash
git log --oneline --decorate -5
```

This helps you see the latest commits in a compact format.

## Step 6 - Open a few files that you will use later

Review these files in your editor:

- `participants/template-profile.md`
- `docs/release-notes.md`
- `app/config/banner.txt`
- `reference/git-command-cheat-sheet.md`

## What you learned

- `git clone` downloads the repository locally
- `git status` shows the current state of your working tree
- `git branch` shows your local branches
- `git branch -a` shows local and remote branches
- `git log --oneline --decorate -5` shows recent history in a readable format

## Success check

You are ready for the next lab when:

- the repository is cloned locally
- you can navigate into the repo folder
- `git status` shows a clean working tree
- you can see the `main` branch and recent commit history
