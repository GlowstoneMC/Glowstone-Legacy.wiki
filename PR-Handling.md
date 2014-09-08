This page describes the process used by Glowstone PR handlers and maintainers to manage pull requests. For guidelines on creating your own pull requests, see [CONTRIBUTING.md](https://github.com/SpaceManiac/Glowstone/blob/master/CONTRIBUTING.md) and [[Code Style]].

How the process is meant to go:

1. A PR is opened according to the guidelines in [CONTRIBUTING.md](https://github.com/SpaceManiac/Glowstone/blob/master/CONTRIBUTING.md).
2. The PR is assigned to one of the PR handlers (self-assigned or by a higher up).
3. The assigned handler and other community members provide feedback on the PR.
4. More commits are pushed to the PR as work is done.
5. Eventually, the submitter and the handler/community seem to agree the PR is complete.
6. The PR is rebased to master and squashed to one commit with a descriptive commit message by the submitter.
7. A maintainer gives their approval and merges the PR.

Notes:
* Handler will be in communication with maintainers during PR process.
* PRs which implement some discrete chunk of a feature (e.g. Cows) but not the whole feature (e.g. all Animals) are acceptable.
* PRs which are intended to improve performance should only be accepted if there is evidence they succeed at doing so.
* PRs which fix bugs are acceptable.
* PRs which only change whitespace or styling are *usually* not accepted.
* PRs which are inactive for a period of a week, or fail to meet the contributing guidelines within 3 days of their creation, are closed. The submitter may reopen them later.
* If a PR is determined to be making a change which is not desirable, and the submitter does not wish to change direction, it is closed.
* If multiple people have contributed code to the PR, those other than the commit author should be @ credited in the commit message.
* Assignment of a PR to a handler can change after it is first assigned.