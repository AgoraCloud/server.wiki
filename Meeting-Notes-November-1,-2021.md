## Date

November 1, 2021 at 7:00 PM

## Duration

100 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss sprint 24 progress for the server and ui teams
- Assign issues to sprint 25 for the server and ui teams

## Discussion Topics

- Said showed Marc and Waleed the capstone presentation slides he has been working on. The team also discussed which team member will present what part.

- Waleed discussed his progress on [#83](https://github.com/AgoraCloud/ui/issues/83). Waleed has finished all the required work. However, Waleed could not delete projects through the E2E test suites, as the delete projects functionality is broken. Therefore, Waleed had to comment out the delete portion of the E2E test suite for the time being until the delete projects functionality is fixed.

  - Waleed also discussed the research he did regarding E2E best practices and Waleed explained that he has applied what he learned through the projects E2E issue, linked above.

- Waleed will work on testing the wiki functionality next, as the wiki functionality is mostly done in Marcs branch (please see [#97](https://github.com/AgoraCloud/ui/issues/87))

- Marc discussed his progress on the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) integration (please see [#64](https://github.com/AgoraCloud/ui/issues/64) and [#66](https://github.com/AgoraCloud/ui/issues/66)). Marc is almost done fixing all the bugs the team discovered this past Monday. The team also did another round of testing today and found out that most of the issues have been fixed. The team did find a very few number of new bugs, which have been documented and added to the list. To see the complete list of remaining bugs, please click [here](https://github.com/AgoraCloud/ui/issues/66#issuecomment-951447847).

- **SEG4105** - Said discussed all the actions he took to make sure that the AgoraCloud organization is set up for use with the project management course. Said explained that he created two new repositories, the [server-edu](https://github.com/AgoraCloud/server-edu) and [ui-edu](https://github.com/AgoraCloud/ui-edu) repositories that will be used exclusively for the project management course. Said also explained how he created the appropriate milestones and issues in each of the two new repositories to track the teams progress. Said also discussed the newly created `SEG4105` label that will be applied to all the issues created for the project management course to differentiate the issues from the capstone 2 issues in AgoraClouds [Kanban boards](https://github.com/AgoraCloud).
- **SEG4105** and **SEG4911** - Said explained all the work he has done to integrate the deployment scaling method feature into the server aspect of AgoraCloud. It took Said a good bit of time to make sure that the new feature functions as expected in a live Kubernetes cluster. Please view [#2](https://github.com/AgoraCloud/server-edu/issues/2) for more information.
- **SEG4105** - Said explained how the upcoming workstation APIs will work. Please view [#3](https://github.com/AgoraCloud/server-edu/issues/3) for more information.
- **SEG4105** - Waleed discussed his progress on the sign in page (please see [#4](https://github.com/AgoraCloud/ui-edu/issues/4)). Waleed is currently working on the sign in page and will have it done by the end of the night.
- **SEG4105** - Marc discussed all the work that was required to generate and set up the base React application needed for AgoraClouds new UI. Please see [#3](https://github.com/AgoraCloud/ui-edu/issues/3) for more information.

## Decisions

- Our next meeting will be on November 8, 2021 at 7:00 PM

## Action Items

- **SEG4105** - [#6](https://github.com/AgoraCloud/ui-edu/issues/6) was assigned to Marc
- **SEG4105** - [#7](https://github.com/AgoraCloud/ui-edu/issues/7) was assigned to Waleed
- **SEG4105** - [#3](https://github.com/AgoraCloud/server-edu/issues/3) was assigned to Said
- Issues were assigned to sprint 25 for the ui and server teams

## Resources

- [Sprint 25 Kanban board](https://github.com/orgs/AgoraCloud/projects/25)
