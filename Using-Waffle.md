[Waffle](https://waffle.io/) is a project management tool that helps us manage Archivematica issues and pull requests in GitHub.  This page contains instructions for how to read and interact with Archivematica's [Waffle board](https://waffle.io/artefactual/archivematica).

For reference: [Waffle keywords](https://help.waffle.io/faq/waffle-workflow/use-waffles-connect-keyword-to-connect-prs-to-issues) for connecting issues and PRs (see also: [Github keywords](https://help.github.com/articles/closing-issues-using-keywords/))

## Definitions
- Work: code development, theming, documentation, packaging, or any other task(s) that contributes to building Archivematica.
- Issue: a card describing a discrete piece of work, hosted in Github and extracted to Waffle. Issues may be arranged into epics.
- Delivery team: Artefactual developer, analyst, or systems administrator/devOps (or manager/team lead for the above); or a freelancer; or partner staff.
- Project team: members of the development team who are working on the project, the project manager, and the client. The project team decides based on internal rules how scope is defined, how new work is approved to begin, and how QA/review is conducted.
- Client: anyone who is paying Artefactual for development work.

## Issue management golden rules
- Issues come first. All work must start with an issue.
- Issues should generally move to the right. However, during the QA/review process, issues may move back to _In Progress_ if problems are discovered.
- If an issue is blocked, use the label ‘blocked’ / move to the _On hold / blocked_ column rather than moving the card backwards.
- When you create a pull request (PR) to address an issue, use the Github keyword [connects](https://help.waffle.io/faq/waffle-workflow/use-waffles-connect-keyword-to-connect-prs-to-issues) (connect to, connected to, etc.) in the initial comment for the PR in Github. This ensures that the PR and the issue are connected in Waffle, but doesn’t closed the issue when the PR is merged.
- Don’t start working on issues until they’re in the _Ready_ column.
- Don’t move issues from _Verified_ to _Done_ until they’re released. Otherwise, they disappear from Waffle!
- Issues can be closed at any time. Please explain in a comment and label the issue appropriately.

## Columns
### 1. Inbox
Column purpose: All new and open issues.

Rules:
- Issues appear in _Inbox_ when they are created in Github or Waffle.
- Issues can be created by anyone (delivery team member, client, community member).
- New issues should be tagged with the appropriate label(s) (client, phase of project, type, etc.).
- Note that only users with R+W permission to the repository can add labels.
- New issues can be assigned or not.

### 2. Refining
Column purpose: Issues that need attention from the product owner (or another designated person), who will provide additional details and ensure that requirements are clear.

Rules:
- Issues in _Refining_ are not ready to be worked on.
- Only move issues to _Refining_ when they are ready to be expanded upon. For example: at project kickoff or during a backlog grooming meeting where issues are selected for near-future work.
- Issues in this column must include labels.
- Issues related to paid client development work need to be signed off on by the project team before they can be moved to the _Ready_ column.
- Issues in _Refining_ should be assigned to the person responsible for refinement.

### 3. Ready
Column purpose: Issues that are ready to be picked up by a delivery team member.

Rules:
- Move issues to _Ready_ when they are appropriately scoped and the project team has agreed that the issue is ready to be worked on.
- The order of this column indicates the order of priority (i.e. the top-most issue has highest priority).
- Issues in this column are ready to be worked on by the delivery team.
- Issues in _Ready_ should be assigned, or a delivery team member can assign the issue to themselves, before moving the issue to _In progress_ and beginning work.

### 4. In progress
Column purpose: Issues that are currently being worked on.

Rules:
- Issues are moved to _In Progress_ when someone is actively working on the issue.
- Issues in this column must have an assignee.

### 5. On hold / blocked
Column purpose: Issues that are _In progress_ but have to be stopped temporarily.

Rules:
- Issues are moved to _On hold / blocked_ when work has started but needs to stop temporarily for some reason (blocked by lack of progress on a related issue, resource shortage, etc)
- Issues in this column must have an assignee, i.e. someone who knows what needs to happen to unblock the work

### 6. Review
Column purpose: Issues that have a proposed resolution and are now ready for client or analyst QA.

Rules:
- Issues in this column must be linked to at least one PR.
- Issues in this column should be assigned to a project or delivery team member for review.
- Client should make comments to the issue or PR to demonstrate that they have reviewed, as required.

### 7. Verified
Column purpose: Issues that have passed QA and are in a releasable state.

Rules:
- Move issues here when the delivery or project team agrees that the issue is resolved.
- The PR must be merged.
- The issue must be closed.

### 8. Done
Column purpose: Issues that have been publicly released (or are otherwise considered complete.)

Rules:
- Move issues here when the code has been merged into a public release branch of Archivematica (not 1.x) and the release has been publicly announced.