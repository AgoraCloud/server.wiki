## Date

October 25, 2021 at 7:10 PM

## Duration

2 hours

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ❌     |
| Marc Frame   |     ✔      |

**NOTE:** Due to family reasons, Waleed was not able to make it to this meeting. However, Waleed will add his update here tonight.

## Goals

- Discuss sprint 23 progress for the ui team
- Assign issues to sprint 24 for the ui and server teams
- **SEG4105** - Break down the SEG4105 project pitch into scopes

## Discussion Topics

- Said discussed his progress on the deployment scaling method feature (please see [#97](https://github.com/AgoraCloud/server/issues/97))
  - Should the user be allowed to turn on and off deployments that have the `ALWAYS_ON` deployment scaling method?
  - Said discussed how the deployment scaling method is designed and how it works
- Marc discussed his progress on the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) integration (please see [#64](https://github.com/AgoraCloud/ui/issues/64) and [#66](https://github.com/AgoraCloud/ui/issues/66)):
  - Marc is actively working on fixing issues with the integration
  - Marc and Said tested the UI together and wrote down all the issues discovered. To see the list of all current known issues, please see [this](https://github.com/AgoraCloud/ui/issues/66#issuecomment-951447847) comment.
- Marc and Said discussed whether we should proceed with the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) integration. Marc and Said discussed that it is too late to park this now and that the branch is in a somewhat good state with issues that will be fixed by Friday.
- Waleed wrapped up the work on the e2e test suite for menus in the side and top bar of the app [#82](https://github.com/AgoraCloud/ui/issues/82). Waleed faced a roadblock while working on the projects page e2e test suite as the delete functionality for the projects is broken [#83](https://github.com/AgoraCloud/ui/issues/83) so he will work with Said and Marc to figure out the solution for finishing this task.     
- **SEG4105** - Marc and Said discussed the update pitch and broke down the SEG4105 pitch into scopes:
  - Server
    - Create a new server repository
    - Implement deployment scaling method
    - Implement the Workstation APIs
  - UI
    - Create a new UI repository
    - Create the base React app
    - Implement the sign in page
    - Show Proxy deployment page on successful sign in if user is a student
    - List workstations in table if the user is an admin
    - Update and delete existing workstations if the user is an admin
    - Create a workstation if the user is an admin

## Decisions

- Marc will try to have the bug fixes listed above done by Friday (October 29, 2021) so that Marc and Said can test the UI together again and make sure everything functions as expected

## Action Items

- Issues were assigned to sprint 24 for the ui and server teams

## Resources

- [Sprint 24 Kanban board](https://github.com/orgs/AgoraCloud/projects/24)
