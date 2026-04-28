# Lab 02 - Create a Branch, Stage Changes, Commit, and Push

**Estimated time:** 15-20 minutes  
**Goal:** Create a feature branch, make changes, stage them intentionally, commit them, and push the branch to origin.

## Scenario

You are adding your participant profile and logging the update in the release notes.

## Step 1 - Make sure `main` is current

```bash
git checkout main
git pull origin main
```

## Step 2 - Create the feature branch

```bash
git checkout -b feature/mattc/profile-update
```

## Step 3 - Create the participant profile from the CLI

```bash
mkdir -p participants/mattc
cat > participants/mattc/profile.md <<'EOF'
# Participant Profile

- Name: Matt Clockel
- Alias: mattc
- Team: Bowman
- Favorite Git command: git stash
- One thing you want to learn today: Resolve merge conflicts confidently
EOF
```

## Step 4 - Update the release notes from the CLI

```bash
cat > docs/release-notes.md <<'EOF'
# Release Notes

## Training Changes

- Initial release of the Git CLI training repository
- Added participant profile for mattc

## Notes

Use this file during the labs to practice making small documentation updates.
EOF
```

## Step 5 - Review the changes

```bash
git status
```

## Step 6 - Stage only the participant profile first

```bash
git add participants/mattc/profile.md
git status
```

Notice that the profile file is staged while the release notes change is still unstaged.

## Step 7 - Stage the release notes change

```bash
git add docs/release-notes.md
git status
```

## Step 8 - Commit the work

```bash
git commit -m "Add participant profile and training note for mattc"
```

## Step 9 - Push the branch to origin

```bash
git push -u origin feature/mattc/profile-update
```

## What you learned

- `git checkout main` moves you to the main branch
- `git pull origin main` updates your local `main`
- `git checkout -b ...` creates and switches to a new branch
- `git add participants/mattc/profile.md` stages only the file you name
- `git commit -m "..."` saves a logical unit of work
- `git push -u origin feature/mattc/profile-update` publishes the branch to the remote repository

## Success check

You are ready for the next lab when:

- `participants/mattc/profile.md` exists
- the release notes entry is committed
- `feature/mattc/profile-update` is pushed to origin
- `git status` shows a clean working tree
