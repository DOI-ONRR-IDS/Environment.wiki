# Summary
This SOP should be followed as a matter of best practice, rather than absolute rule. Where applicable, changes can be made to accommodate product outcomes and DX concerns.

# Branching
## Permanent Branches
Repositories should maintain three permanent branches which match our various deployment environments: `dev`, `staging` (uat), and `master` (production).

Before code is deployed to one of those environments, outstanding changes should be merged into the appropriate branch. Merges should happen up from `dev` to `staging` to `master` as the deployment escalates toward production. Code changes should never "skip" directly to `staging` or `master`.

## Feature Branches
Feature branches are temporary branches where you should do the bulk of your work. Each feature branch should contain only the code for a single feature (usually, a single work ticket). If you need to work on another feature or bug fix, you should switch to a more appropriate branch for that work.

They should be named in the format `feature-x_y_z`, where "x_y_z" is a lower-snake-case feature name. eg: `feature-table_sorting`.

Feature branches should be created from the `dev` branch. While working, you may want to periodically merge the `dev` branch back into the feature branch to keep it up to date and lessen the likelihood of difficult merge conflicts at the end. When work is finished on the feature, you should create a pull request from the feature branch into the `dev` branch for review before merging.

After merging, the feature branch may be deleted.

# Pull Requests 

