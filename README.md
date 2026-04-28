# Git CLI Training Repo Pack - Matt C Demo Copy

This is the **concrete demo copy** of the Git lunch and learn repository for Matt C.

This version replaces the placeholder values in the learner labs with fixed demo values so you can copy, paste, and run the commands while presenting.

## Demo values used in this copy

- Azure DevOps organization: `Bowman`
- Azure DevOps project: `Git-Lunch-Learn`
- Repository name: `git-lunch-learn-demo`
- Demo alias: `mattc`
- Demo branch names:
  - `feature/mattc/profile-update`
  - `hotfix/mattc/banner-text`
  - `conflict/mattc/left`
  - `conflict/mattc/right`

## What learners will practice

- Cloning a repository
- Checking repository status and branch state
- Creating and switching branches
- Staging and committing changes
- Pushing a branch to origin
- Using `git stash push -m`, `git stash list`, `git stash apply`, and `git stash pop`
- Creating and resolving a merge conflict locally
- Opening a pull request in Azure DevOps

## Recommended class flow

1. Start with `labs/01-clone-and-explore.md`
2. Continue through the labs in order
3. Use `reference/git-command-cheat-sheet.md` as a quick reference
4. Use `reference/pull-request-template.md` when you open a pull request in ADO

## Repo structure

- `labs/` - step-by-step exercises for learners
- `reference/` - quick reference material
- `docs/` - files learners will update during exercises
- `app/config/` - files used for stash and merge conflict exercises
- `participants/` - participant profile files created during the labs

## Branch naming used in this demo copy

```bash
git checkout -b feature/mattc/profile-update
git checkout -b hotfix/mattc/banner-text
git checkout -b conflict/mattc/left
git checkout -b conflict/mattc/right
```

## Azure DevOps clone example used in this demo copy

```bash
git clone https://dev.azure.com/Bowman/Git-Lunch-Learn/_git/git-lunch-learn-demo
cd git-lunch-learn-demo
```

## Important notes

- Commands below assume a bash-style shell such as Git Bash.
- This copy is for your instructor demo. Keep the generic learner pack for students so they can use their own aliases.
- Do not push the conflict demo branches unless you intentionally want them in the shared remote repository.
- The merge conflict lab is designed to be completed locally.
- The stash lab includes a cleanup step so you can move directly into the next lab.

## Success criteria for the class

By the end of the class, each learner should be able to:

- Create a branch from `main`
- Commit and push a change to their own feature branch
- Safely use stash when switching tasks
- Resolve a merge conflict without panic
- Open a clean pull request with a good summary and testing notes
