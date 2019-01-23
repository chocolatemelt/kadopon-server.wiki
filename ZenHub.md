## ZenHub Introduction
This is specifically for collaborators with push access, since you'll be able to see the Zenhub integration.

### Getting Started
Download the ZenHub integration [here](https://www.zenhub.com/). The browser add-on is
recommended but feel free to get the app if you're more comfortable with it.

Navigate to the repository and verify that you have a ZenHub tab.

### Sprints
Sprints can be found under Milestones, with the naming scheme `<prefix> Sprint <end date>`.

Currently, we only have one engineering sprint, prefixed `KS`.

### Story Points
Story points are listed in half-days; that is, a single point is equivalent to an estimated half day of work.

### New Issues
Unassigned issues that aren't attached to any sprint.

### Icebox
Issues being saved for a later sprint; these are planned but not important in the short term.

### Backlog
Issues assigned to the current sprint that have not been marked as in progress. These should have an assignee.

### Epics / Stories / Tasks
In order from the largest and widest to the smallest and most specific order of work.

**Epic** - something too large to fit within a single sprint, generally without a well-understood idea of
requirements and time complexity. Epics are generally defined early on and are broken up into stories.

**Story** - something a developer can reliably complete within a sprint, though it's not necessary
that it actually gets completed within a single sprint. These have story points as noted above and
generally deliver a subset of the functionality required of the epic it's a part of.

**Task** - generally smaller subsets of a story that define the details of the work being done for
a story or a literal task being done within the sprint. Tasks shouldn't exceed the bounds of the
sprint it's created in and should be created by the assignee of the story.

