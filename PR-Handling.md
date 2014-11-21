This page describes the process used by Glowstone PR handlers and maintainers to manage pull requests. For guidelines on creating your own pull requests, see [CONTRIBUTING.md](https://github.com/SpaceManiac/Glowstone/blob/master/CONTRIBUTING.md) and [[Code Style]].

**How the process is meant to go:**

1. A PR is opened according to the guidelines in [CONTRIBUTING.md](https://github.com/SpaceManiac/Glowstone/blob/master/CONTRIBUTING.md).
2. The PR is assigned to one of the PR handlers (self-assigned or by a higher up).
3. The assigned handler and other community members provide feedback on the PR.
4. More commits are pushed to the PR as work is done.
5. Eventually, the submitter and the handler/community seem to agree the PR is complete.
6. The PR is rebased to master and squashed to one commit with a descriptive commit message by the submitter.
7. A maintainer gives their approval and merges the PR.

**How "work in progress" PRs get reviewed:**

1. Author opens a PR with the title prefixed `[WIP]` to indicate it is a "work in progress".
2. Author updates PR as required, gathering community feedback.
3. When the author feels the PR is ready for full review, they remove `[WIP]` from the title.
4. Normal PR review continues (see above).

**Notes:**
* Handler will be in communication with maintainers during PR process.
* PRs which implement some discrete chunk of a feature (e.g. Cows) but not the whole feature (e.g. all Animals) are acceptable to a degree.
* PRs which are intended to improve performance should only be accepted if there is evidence they succeed at doing so.
* PRs which fix bugs are acceptable.
* PRs which only change whitespace or styling are not accepted.
    * Styling issues in the master branch are to be brought to the attention of a handler or maintainer, preferably over IRC.
* PRs which are inactive for a period of a week, or fail to meet the contributing guidelines within 3 days of their creation, are closed. The submitter may reopen them later.
* If a PR is determined to be making a change which is not desirable, and the submitter does not wish to change direction, it is closed.
    * WIP PRs that are inactive for longer than 2 months will be closed.
    * Handlers will do their best to remind authors about updating PRs.
    * If an author plans to go missing, or cannot update their PR right away, they should mention that. Suitable comments include "I'll update this in a few days" or "When I get back from vacation". Non-suitable comments are "Will do, thanks!" or "When I have time". 
    * If an author has provided an update as to when they'll be providing some kind of update to their PR, the reviewer may consider starting the timer for closure after the mentioned time (ie: 1 week after they said "I'm busy this week, but should have time next week").
* If multiple people have contributed code to the PR, those other than the commit author should be @ credited in the commit message.
* Assignment of a PR to a handler can change after it is first assigned.
* PRs can re-enter WIP status after being opened.

-------

### In-depth Process Overview

**Standard model for review**
![review](http://i.turt2live.com/AfrG.png)

**Other states**
- ![merge](http://i.turt2live.com/kFIJ.png) The pull request cannot be merged, the author should rebase the PR.
- ![chang](http://i.turt2live.com/fXAG.png) The pull request has had a commit.
- ![forma](http://i.turt2live.com/f3aV.png) The pull request is near-impossible to review, see [[Code Style]].
- ![furth](http://i.turt2live.com/XVb8.png) The pull request is too complex or requires additional review from a maintainer.
- ![onhol](http://i.turt2live.com/4P1a.png) The pull request is waiting for something. See recent comments for more information
- ![expir](http://i.turt2live.com/PDTT.png) The pull request is no longer relevant or is inactive. A maintainer has been asked to close the PR.