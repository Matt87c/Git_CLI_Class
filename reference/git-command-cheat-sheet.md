# Git Command Cheat Sheet - Matt C Demo Values

Use these commands as a quick reference during the labs.

## Clone a repository

```bash
git clone https://dev.azure.com/Bowman/Git-Lunch-Learn/_git/git-lunch-learn-demo
cd git-lunch-learn-demo
```

## Check the working tree

```bash
git status
```

## Check branches

```bash
git branch
git branch -a
```

## Get the latest changes from `main`

```bash
git checkout main
git pull origin main
```

## Create and switch to the demo feature branch

```bash
git checkout -b feature/mattc/profile-update
```

## Stage changes

```bash
git add participants/mattc/profile.md
git add docs/release-notes.md
```

## Commit changes

```bash
git commit -m "Add participant profile and training note for mattc"
```

## Push a branch to origin

```bash
git push -u origin feature/mattc/profile-update
```

## Fetch without merging

```bash
git fetch origin
```

## Stash work in progress

```bash
git stash push -m "WIP: mattc environment note updates"
```

## See the stashes

```bash
git stash list
```

## Restore a stash and keep it in the stash list

```bash
git stash apply stash@{0}
```

## Restore the latest stash and remove it from the stash list

```bash
git stash pop
```

## Drop a stash after you no longer need it

```bash
git stash drop stash@{0}
```

## Create the demo hotfix branch

```bash
git checkout -b hotfix/mattc/banner-text
```

## Merge another branch into the current branch

```bash
git merge conflict/mattc/right
```

## Resolve a merge conflict

1. run `git status`
2. open the conflicted file
3. remove the conflict markers
4. keep the final correct content
5. stage the resolved file
6. commit the merge

```bash
git add app/config/banner.txt
git commit -m "Resolve merge conflict in banner text"
```

## Review recent history

```bash
git log --oneline --decorate -5
```

## Helpful habits

- pull `main` before starting a new branch
- keep branches short-lived
- make small commits with clear messages
- open small pull requests
- do not use stash as long-term storage
