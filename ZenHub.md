## ZenHub Introduction
ZenHub is a tool that we use for issue tracking and organization.
This is specifically for collaborators with push access, since you'll be able to see the Zenhub integration.

### Getting Started
Download the ZenHub integration [here](https://www.zenhub.com/). The browser add-on is
recommended but feel free to get the app if you're more comfortable with it.

Navigate to the repository and verify that you have a ZenHub tab.

### Sprints
In Kadopon, we work in two week sprints and track our sprints (and all the issues associated) on our Zenhub Kanban Board.
Sprints can be found under Milestones, with the naming scheme `<prefix> Sprint <end date>`.

Currently, we only have one engineering sprint prefix, `KS` for `kadopon server`.

### Estimates
`Estimates` on our Zenhub issues denote the amount of time one plans on taking to complete the given issue.
One point is the equivalent of working for 4 hours. Simply multiply the issue estimate by 4 to see the expected amount of time.

### Kanban Board
Our Zenhub Kanban Board separates our issues into six different categories (columns) to clarify where the issue currently stands in our workflow pipeline.

#### New Issues
Unassigned issues that aren't attached to any sprint.

#### Icebox
Issues being saved for a later sprint; these are planned but not important in the short term.

#### Backlog
Issues assigned to the current sprint that have not been marked as in progress. These should have an assignee.

#### In Progress
Issues that are currently being worked on by an assignee(s).

#### Review/QA
Issues that are pending review/testing (MR/PR is open).

#### Closed
Issue is completed and merged into master.

### Epics / Stories / Tasks
In order from the smallest and most specific to the largest and widest order of work.

**Issue** - generally a single smaller task that needs to be completed.

**Epic** - a larger task that requires multiple `issues` to be completed in order to complete.

