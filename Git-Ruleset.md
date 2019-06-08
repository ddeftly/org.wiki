# Git Ruleset

## Overview
For projects that are continuous-deployment-enabled (i.e. deployment requires manual submission + deployment, e.g. mobile apps), we have two base branches: `master` & `development`.

## Creating and Naming Branches
Before creating a branch, make sure there's a matching ticket in Zenhub (which should, in turn, be based on a Zenkit task). Once you've got a ticket + number, create the branch.

**Naming branches**: Branch names should have three components: 1) an abbreviation of the repo name, 2) the corresponding ticket number, 3) a description of the issue you're working on. For example, a branch in a repo named _deftlyMobile_ with _ticket #40_ to _update a button color_ would have the branch name `dm-40-update-button-color`. 

## Deployed Branches
For any given project, `master` is what we keep active in production. For staging instances, we keep `development` deployed. This means 1) do not directly merge into master for any non-emergencies, and 2) all our merges into `master` are through PRs from `development`. In short, `your-branch` -> `development` -> `master`.

## Pull Requests
Since our team is working 100% remotely, it's essential that we get into the habit of reviewing each other's code regularly. The easiest way to do this asynchronously is through PRs.When you've got a branch + commits you want merged in, create a PR and request a review.

For **reviews**: If a request is urgent, check it as soon as possible; if not, make some time to get to it within 24 hours. We also hold weekly dev meetings where we check in on open tickets & PRs.

**Always** merge into `master` via a pull request. The **only** exception to this rule is if there's an urgent hotfix you need to get into production ASAP. If something's busted and our client needs it fixed now, just do what you got to do. 

Once a branch has been merged in, delete it - unless it's `development` or you're planning on continuing to use it over the next week. This will help us keep our repos clean.