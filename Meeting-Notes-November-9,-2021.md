## Date

November 9, 2021 at 7:00 PM

## Duration

60 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss sprint 25 progress for the server and ui teams
- Assign issues to sprint 26 for the server and ui teams

## Discussion Topics

- Said discussed why the log out API was not clearing the access and refresh cookies (please see [#104](https://github.com/AgoraCloud/server/issues/104))
- Marc discussed his progress on the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) integration (please see [#64](https://github.com/AgoraCloud/ui/issues/64) and [#66](https://github.com/AgoraCloud/ui/issues/66)). Marc has fixed all the authentication pages (including sign in, sign out, reset password, verify account and change password).Marc also demoed and showcased the working forms to the team.
- Marc discussed the issues he is having with class-transformer and validating nested objects (DTO's from `@agoracloud/common`). Marc is currently working on a fix, as this issue has to be solved for the UI to display error messages for forms with nested properties and fields.
- Waleed discussed his progress on the wiki end to end test suites (please see [#87](https://github.com/AgoraCloud/ui/issues/87)). Waleed has had a busy week with midterms and assignments. Therefore, Waleed has written the create wiki test suites so far and will continue working on the remaining wiki test suites this sprint.
- The team also discussed how the end to end test suites should work for deployments, since deployments are a critical part of AgoraCloud. The team discussed which aspects of deployments need to be tested and a new issue was created (please see [#88](https://github.com/AgoraCloud/ui/issues/88)). Waleed will be working on the deployments end to end test suites.
- **SEG4105** - Said discussed his progress on the workstations API issue. Said discussed all the changes he had to make to implement the 2 workstation APIs that Marc and Waleed have used/will be using as part of their issues for this sprint and the upcoming sprint. This issue will be bumped up to the next sprint, as this issue is a rather large one and Said will be adding APIs incrementally each sprint. Please see [#3](https://github.com/AgoraCloud/server-edu/issues/3) for more information.
- **SEG4105** - Waleed discussed his progress on the the create workstation issue (please see [#7](https://github.com/AgoraCloud/ui-edu/issues/7)). Waleed discussed how he is currently trying to determine if the current signed in user is an admin (i.e. a teacher or an IT admin) or a regular user (i.e. a student). Waleed will continue his work on this issue this upcoming sprint. Therefore, this issue was bumped up to the next sprint.
- **SEG4105** - Marc discussed his progress on the workstations list issue (please see [#6](https://github.com/AgoraCloud/ui-edu/issues/6)). Marc discussed how he is having issues displaying the list of workstations in a table due to incompatibilities caused by a new version of material ui (material ui version 5). Marc is also reading the new material ui v5 documentation to see if any UI elements need to be updated, as some UI element names might have changed due to the version upgrade. Marc will continue his work on this issue this upcoming sprint. Therefore, this issue was bumped up to the next sprint.

## Decisions

- Our next meeting will be on November 15, 2021 at 7:00 PM

## Action Items

- **SEG4105** - Marcs issue ([#6](https://github.com/AgoraCloud/ui-edu/issues/6)) was bumped up to Sprint 26
- **SEG4105** - Waleeds issue ([#7](https://github.com/AgoraCloud/ui-edu/issues/7)) was bumped up to Sprint 26
- **SEG4105** - Saids issue ([#3](https://github.com/AgoraCloud/server-edu/issues/3)) was bumped up to Sprint 26
- Issues were assigned to sprint 26 for the ui and server teams

## Resources

- [Sprint 26 Kanban board](https://github.com/orgs/AgoraCloud/projects/26)
