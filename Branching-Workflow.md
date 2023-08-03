# Summary
This SOP should be followed as a matter of best practice, rather than absolute rule. Where applicable, changes can be made to accommodate product outcomes and DX concerns.

# Branching
## Permanent Branches
Repositories should maintain three permanent branches which match our various deployment environments: `dev`, `staging` (UAT), and `master` (Production).

Before code is deployed to one of those environments, outstanding changes should be merged into the appropriate branch. Merges should happen up from `dev` to `staging` to `master` as the deployment escalates toward production. Code changes should never "skip" directly to `staging` or `master`.

## Feature Branches
Feature branches are temporary branches where you should do the bulk of your work. Each feature branch should contain only the code for a single feature (usually, a single work ticket). If you need to work on another feature or bug fix, you should switch to a more appropriate branch for that work.

They should be named in the format `feature-x_y_z`, where "x_y_z" is a lower-snake-case feature name. eg: `feature-table_sorting`.

Feature branches should be created from the head of the `dev` branch. While working, you may want to periodically merge the `dev` branch back into the feature branch to keep it up to date and lessen the likelihood of difficult merge conflicts at the end. When work is finished on the feature, you should create a pull request from the feature branch into the `dev` branch for review before merging.

After merging, the feature branch may be deleted.

## Bugfix Branches
Bugfix branches are similar to feature branches. They are meant to address bugs and problems, rather than enhancements. Just as with feature branches, bugfix branches should only focus on a single bug or cluster of tightly related bugs (usually, a single work ticket). New features should never be included in a bugfix branch.

They should be named in the format `bugfix-x_y_z`, where "x_y_z" is a lower-snake-case bug name or ticket number. eg: `bugfix-table_sorting`, `bugfix-ids_1234`.

Ideally, bugfix branches will be created from the head of the `dev` branch as normal. However, there may be new changes in the `dev` branch that aren't present in whichever environment the bug is occurring. If the problem is occurring in the `staging` or `master` branch and the fix is needed before the outstanding `dev` branch work can be completed, you'll need to create the bugfix branch from the last commit in the `dev` branch that was merged into the target environment. Doing so will allow you to fix the bug and PR the changes up the branch hierarchy without including the unfinished `dev` branch work.

This highlights why all new work should be performed in feature branches. Ideally, the only time that the head of the `dev` branch can't be used for a bugfix branch is immediately before the development code is merged and deployed to `staging` (UAT).

After merging, the bugfix branch may be deleted.

# Pull Requests
Ideally, changes should not be pushed directly into one of the permanent branches. The preferred workflow is for changes on a child branch to be included in a pull request (PR). This PR workflow has multiple benefits:
* Automations (testing, scanning, code linting, reporting, etc) are guaranteed to be performed on the changes before being merged in
* Code can be reviewed by other team members with specific feedback directly in the diffs
* PRs can easily be sent back to draft status or cancelled without requiring the repository to be rolled back
* Other team members can easily checkout the branch from which a PR was made for testing without interfering with other PRs or changes that may be pending/done on the `dev` branch already

The following recommendations should be observed before a PR is merged:
* All tests should be passing
* 3rd party automations shouldn't be reporting an error state
* At least 1 senior+ developer should review the PR
* All comments left on the PR or code changes should be closed/addressed

For logistical reasons, we don't use "branch protection" to enforce a PR-based workflow or force rules about when a PR can be merged. The onus is on each developer to follow this SOP as much as is reasonable.

