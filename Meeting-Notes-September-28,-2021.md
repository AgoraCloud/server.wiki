## Date

September 28, 2021 at 7:05 PM

## Duration

55 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss sprint 19 progress for both the ui and server teams
- Assign issues to sprint 20 for the ui team

## Discussion Topics

- Said discussed all the issues he worked on during Sprint 19
- Marc discussed his progress on integrating the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) into the UI (see [#66](https://github.com/AgoraCloud/ui/issues/66)):
  - Fixed build tool and proxy options
  - Re-familiarized himself with the code
  - Refactored all inputs and selects to work with the new forms
  - Refactored the workspaces page
  - Finished refactoring the deployment creation form
  - Refactored the app sidebar and top bar
  - Fixed events error that pops up during builds
  - New events implementation has been integrated into the new repository models
- Waleed discussed his research on which end to end framework should be used for end to end tests in the UI (see [#74](https://github.com/AgoraCloud/ui/issues/74)):
  - Waleed discussed why he chose `cypress` instead of `selenium` and `puppeteer`. Essentially, Waleed found that `cypress` has the best documentation and is the easiest to use when compared to `selenium` and `puppeteer`.
- Waleed discussed his progress on adding the PWA feature to the UI (see [#40](https://github.com/AgoraCloud/ui/issues/40))

## Decisions

- Based on Waleeds research and recommendations (see [#66](https://github.com/AgoraCloud/ui/issues/66)), we are going to be using end to end tests for the ui's testing strategy and `cypress` for the testing framework

## Action Items

- Issues were assigned to sprint 20 for the ui team
- Waleed showed the sample authentication end to end test suites he wrote using `cypress`
- Waleed showed how test suites are run using `cypress`
- Waleed demoed the authentication test suite running using `cypress`

## Resources

- [Sprint 20 Kanban board](https://github.com/orgs/AgoraCloud/projects/20)
