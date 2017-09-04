This is an working documentation of the workflow that we enforce for ourselves.

### Table of Contents
- [Sprints](#sprints)
- [Board/Issue/PR Logistics](#boardissuepr-logistics)
- [Code Review](#code-review)

## Sprints
Sprints shall last 2 weeks (plus or minus two days).
### Sprint Planning
Each sprint begins with a sprint planning session.  Issues are assigned to specific people and estimated.  The amount each person is assigned each sprint is roughly 7-8 points.

#### Point Estimation
Each card shall be estimated using a fibonacci point system.  To estimate, first the details of implementing the card are briefly discussed.  Each person independently uses the point scale to assign a point value to the card, and everyone reveals their estimates simultaneously.  A consensus is come to (through rough averaging or discussion) and the final point value is added to the card.

##### Rough Point Scale Guidelines
* **1**: This is a quick card.
* **2**: This will take a bit of time.
* **3**: This will take a good amount of time.
* **5**: This will take a substantial amount of time.
* **8**: This should be broken down into multiple cards.

Estimates shall not be any number other than the five discrete values above. The points are relative to each other but not relative to real time measurements.  For example, 2-point card is estimated to take twice as long as a 1-point card, but no real man-hour measurement is commented upon.

### During the sprint
No unplanned issues shall be worked on by anyone before their planned issues are finished.  Exceptions include:
* If working on a planned issue happened to also solve an unplanned issue.
* If a hot fix is needed because the master branch is broken (either in tests or in production).

Each person shall keep a running list of the good and bad things about the process as they happen.

### Sprint Retro
Each sprint shall end with a retrospective.  Each person will share their list of good and bad things.  After everyone is done, action items are discussed to improve the process for next sprint.  A written documentation of good, bad, and action items is kept and made public to the team.

## Board/Issue/PR Logistics
### Scrum Board
Zenhub is used as the scrum board.  Looking at the board at any given moment should give an accurate picture of the progress of every card and the sprint as a whole.  Only issues are moved through the board; PRs should be hidden and should not be moved.  Issues can also be referred to as "cards" or "stories".

#### Board Columns
Below is a description of each column on the board.

| Column Name          | Description                |
| -------------------- | -------------------------- |
| Blocked |Cards in here cannot be worked on right now because they are being blocked by something else.|
| Project Backlog |Cards in here are unplanned and unestimated.  This is where all created cards go first.|
| Sprint Backlog |Cards in here are planned to be worked on this sprint. They should be estimated and assigned to someone.|
| In Progress |Cards in here are currently being worked on by the owner.|
| Ready to Review |Cards in here are in code review.|
| Closed |Cards in here are done.  The issue is closed and the corresponding PR is merged to master.|

### Issues
The issue assignee should be the person working on that card (also called "owner").  Issues that are planned for a sprint should have the appropriate milestone on them and should be estimated.  Issues shall be moved to "In Progress" when work is started on them, and moved to "Ready to Review" when the owner is ready for a code review.

#### Labels
Issues should be labelled properly as per the below convention:

- **bug:** code does not function as intended
- **concern:** less severe than a **bug** and/or could become a **bug** in the future
- **new feature:** an entirely new functionality
- **enhancement:** a modification of something that was once a **new feature**
- **unit-testing:** pertaining to unit tests
- **refactor:** a non-functional change to the code base
- **performance:** would improve performance
- **documentation:** provides additional clarification of an existing feature
- **style:** pertaining to code styling
- **not code:** requires no change to the code base to complete

### Branches
Branches shall be named with the issue number first, and then a short (2-5 words) name describing the issue.  Ex "180/chat-delay-order" or "180-chat-delay-order"

### Pull Requests
PRs should be named with the appropriate card number and title as follows: "[number]: [title]".  "Closes #[number]" should appear in the description of the PR, in addition to a high-level explanation of the diff if the PR is large or confusing.  To request a code review, add at least two other people as assignees to the PR.  If you are not finished with the code but could benefit from an intermediate look at the code so far, add someone as a reviewer.

PRs shall be merged to master using rebase.

## Code Review
All code reviewing shall happen on the reviewable.io platform.  All potentially passionate disagreements should be settled in person or video chat rather than through text.

Common things to check in review:
* Do all commit messages follow our [convention](https://github.com/chauncy-crib/tagprobot/wiki/Conventions#commit-messages)?
* Does the code pass Travis CI?
* Are jsdocs used when necessary?
* Do tests reset all dependencies and globals?
