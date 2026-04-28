# Lab 04 - Create and Resolve a Merge Conflict

**Estimated time:** 20 minutes  
**Goal:** Learn how to safely create, inspect, and resolve a merge conflict from the command line.

## Important note

This lab is intended to be completed **locally only**. Do not push the conflict demo branches unless you intentionally want them in the remote repository.

## Scenario

Two branches change the same line in the same file. Git cannot decide which version to keep, so it asks you to resolve the conflict.

## Step 1 - Start from `main`

```bash
git checkout main
git pull origin main
```

## Step 2 - Create the first conflict branch

```bash
git checkout -b conflict/mattc/left
```

## Step 3 - Change the banner text on the left branch from the CLI

```bash
printf 'Welcome from the left branch by mattc
' > app/config/banner.txt
```

## Step 4 - Commit the change on the left branch

```bash
git add app/config/banner.txt
git commit -m "Update banner text on left conflict branch"
```

## Step 5 - Create the second conflict branch from `main`

```bash
git checkout main
git checkout -b conflict/mattc/right
```

## Step 6 - Change the same line differently on the right branch from the CLI

```bash
printf 'Welcome from the right branch by mattc
' > app/config/banner.txt
```

## Step 7 - Commit the change on the right branch

```bash
git add app/config/banner.txt
git commit -m "Update banner text on right conflict branch"
```

## Step 8 - Merge the right branch into the left branch

```bash
git checkout conflict/mattc/left
git merge conflict/mattc/right
```

Git should report a merge conflict.

## Step 9 - Identify the conflicted file

```bash
git status
```

## Step 10 - Open the conflicted file and review the markers

You should see something like this:

```text
<<<<<<< HEAD
Welcome from the left branch by mattc
=======
Welcome from the right branch by mattc
>>>>>>> conflict/mattc/right
```

## Step 11 - Resolve the conflict from the CLI

```bash
cat > app/config/banner.txt <<'EOF'
Welcome to Git Fundamentals training by mattc
EOF
```

Make sure the conflict markers are removed.

## Step 12 - Stage and complete the merge

```bash
git add app/config/banner.txt
git commit -m "Resolve merge conflict in banner text"
```

## Optional cleanup

```bash
git checkout main
git branch -d conflict/mattc/left
git branch -d conflict/mattc/right
```

## What you learned

- merge conflicts happen when Git cannot automatically combine two sets of changes
- `git status` shows which files are conflicted
- conflict markers show both versions of the change
- you resolve the conflict by editing the file to the correct final state
- `git add` marks the conflict as resolved for that file
- `git commit` completes the merge after all conflicts are resolved

## Success check

You are done with this lab when:

- you created a merge conflict locally
- you found the conflict markers in the file
- you replaced the conflict markers with the correct final content
- you completed the merge with a commit
