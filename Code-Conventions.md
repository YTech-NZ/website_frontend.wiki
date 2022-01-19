# Commits
For commit messages, write these as follows - `[type]:[message]`

The following are the types we will be using:
- `feat` for new features
- `fix` for fixing known bugs/issues
- `doc` for better documentation (e.g. editing readme's)
- `build` for deployment to production
- `refactor` cleaning up codebase without changing functionality

In general, commit frequently and do not commit buggy code.

# Branching
There are two key branches. They are `main` and `production`. `main` serves as our core development branch where production is previewed and `production` as the branch to which production reflects.

For every ticket, create a new branch in the follow format `T[ticket-number]_[descriptor]`. E.g., T001_AddingNavBar

# Merging Changes
Create pull requests to main when the ticket is complete. Fill in the necessary information and request a review. Ensure that either @Kenneth or @John is a reviewer for each ticket. Once reviewed and no changes are required, a PR will be merge (hopefully with no conflicts). 

**DO NOT** merge from feature branches to `production` **EVER**.

`main` will be PR-d over to `production` before client meetings with the appropriate reviewers notified.

# Issues
Create issue tickets as they arise in GitHub and label accordingly. The labels used will be `styling`, `api`, `core` and `component`. These are fairly self-explanatory. Styling relates to Sass work, api relates to linking between services, components refers to react component specific, and core is anything much larger