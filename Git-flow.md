<div align="center">
<img src="https://wac-cdn.atlassian.com/dam/jcr:61ccc620-5249-4338-be66-94d563f2843c/05%20(2).svg?cdnVersion=le" width="400px">
</div>
<br>

Blockr development follows the git-flow workflow. This means each project is guaranteed to have at least the following branches:
- `master` (reflects production environment)
- `develop` (reflects dev/test environment)

It is not possible to push or force push towards these branches as they are protected. The only way to commit new changes on these branches is through pull requests.

A full guide describing the git-flow workflow can be found [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

## Branch naming

Branches must follow the following naming strategy: 
- feature: `feature/("jira_ticket_key")-"short-implementation-description"`
> example: `feature/(BLO-01)-implement-logging`
- release: `release/"release_version"`
> example: `release/0.0.1`
- hotfix: `hotfix/("jira_ticket_key")-"short_bug_name"`
> example: `hotfix/(BLO-01)-fix-nullrefrence`
- bug: `bug/"("jira_ticket_key")-"short_bug_name"`
> example: `bug/(BLO-01)-fix-bug`

## Pull requests

Pull request are required to be reviewed by at least two team members and successfully build by the CI system (Jenkins). After these checks have passed it will be possible to merge the branch. A pull request should always be **Squashed** when merged.
