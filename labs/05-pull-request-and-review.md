# Lab 05 - Open a Pull Request and Complete a Review-Ready Branch

**Estimated time:** 10-15 minutes  
**Goal:** Turn a branch into a review-ready pull request in Azure DevOps.

## Scenario

You have completed a small, focused branch and now need to open a pull request that another team member can review easily.

## Step 1 - Choose the branch to submit

For the main demo flow, use the feature branch:

```bash
git checkout feature/mattc/profile-update
```

If you want to demo the hotfix path instead, use:

```bash
git checkout hotfix/mattc/banner-text
```

## Step 2 - Make sure the branch is pushed

```bash
git push -u origin feature/mattc/profile-update
```

If you are demoing the hotfix branch instead, use:

```bash
git push -u origin hotfix/mattc/banner-text
```

## Step 3 - Open Azure DevOps and create a pull request

General workflow:

1. Open the repository in Azure DevOps
2. Go to **Repos** and then **Pull Requests**
3. Choose **New Pull Request**
4. Set the source branch to `feature/mattc/profile-update` or `hotfix/mattc/banner-text`
5. Set the target branch to `main`

## Step 4 - Use a clear pull request title

Good example:

```text
Add participant profile and training notes for mattc
```

## Step 5 - Use the provided PR template

Copy the format from `reference/pull-request-template.md` into the PR description.

Recommended sections:

- what changed
- why it changed
- how it was tested
- reviewer focus areas
- related work item or ticket

## Step 6 - Request a reviewer

Ask at least one reviewer to check the change.

## Step 7 - Respond to feedback

If feedback comes back:

- update the branch locally
- commit the changes
- push again to the same branch
- resolve comments when the issue is addressed

## Step 8 - Complete the pull request when ready

Before completion, confirm:

- the PR is small and focused
- the description explains the change clearly
- comments are resolved
- any required checks have passed

## What you learned

- a pull request should represent a focused unit of work
- reviewers need context, not just changed files
- a good PR description makes review faster and more effective
- updates should be pushed to the same branch so the PR stays current

## Success check

You are done when:

- the branch is pushed to origin
- the PR has a clear title and description
- at least one reviewer can understand what changed and why
