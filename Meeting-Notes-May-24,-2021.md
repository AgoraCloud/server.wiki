## Date

May 24, 2021 at 2:10 PM

## Duration

90 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss our new sprints (GitHub milestones) and sprint boards in GitHub
- Discuss Sprint 11 progress for the server and ui team
- Discuss the new `@agoracloud/common` NPM package created by Said for the server and UI

## Discussion Topics

- Said showed Marc and Waleed our new sprints (GitHub milestones) and [sprint boards](https://github.com/orgs/AgoraCloud/projects) in GitHub
- Said showed Marc and Waleed the new `@agoracloud/common` repository and npm package in the NPM registry (see [#73](https://github.com/AgoraCloud/server/issues/73#issuecomment-846686350) for more details)
- Said discussed all the changes he had to make to integrate the new `@agoracloud/common` package into the server
- Marc discussed all the progress he has made in regards to a new package for forms and data models abstraction for the ui (see [#61](https://github.com/AgoraCloud/ui/issues/61))
  - Framework for managing and handling forms, data models and API calls in React
- Waleed discussed his findings in regards to what can be improved and changed in the UI (see [#60](https://github.com/AgoraCloud/ui/issues/60)):
  - Replace logo with our own logo after it is created
  - Remove scss
  - Add a loading screen
  - Add comments to everything
  - Remove unneeded commented code (to stop this from happening in the future, Marc and Waleed will go through their code before merging their personal development branches into the `develop` branch to make sure that no unneeded commented code is there)
  - All folder and file names will be lowercase
  - Under containers, home will become workspace and user profile folder will be moved under containers
  - File restructuring

## Action Items

- Said will integrate the `@agoracloud/common` package into the ui by tonight (May 24, 2021)

## Decisions

- Marc will create a public repository under his account so Waleed can take a look at the changes and see if he needs more functionality for the new package. We will then create a new repository under the AgoraCloud organization to setup CI/CD and use it with the ui.
