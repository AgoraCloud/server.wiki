## Date

October 11, 2021 at 11:45 AM

## Duration

55 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss sprint 21 progress for the ui team
- Assign issues to sprint 22 for the ui team
- Discuss the SEG4105 individual pitches
- Choose a SEG4105 pitch

## Discussion Topics

- Said discussed how he fixed a bug that Marc found that was preventing deployments from being proxied through `<iframe>`'s (see [#102](https://github.com/AgoraCloud/server/issues/102))
- Said and Waleed discussed the issue that was occurring when they were trying to run the web app after checking out Marcs branch (see [this](https://github.com/AgoraCloud/ui/issues/66#issuecomment-939348975) comment for more details)
  - Marc is able to replicate this issue and will investigate and fix it by the end of the day today
- Waleed discussed his progress on the authentication end to end test suites (please see [#81](https://github.com/AgoraCloud/ui/issues/81)):
  - Some authentication related pages can't be tested through the end to end test suites because they rely on the user receiving an email and clicking on a unique one time link. However, Waleed was able to test these troublesome pages by checking if the pages load and if the forms in the pages work.
  - The team also discussed how and when the E2E test suites should run. There was also a discussion about how the test suites should be run in headless mode for the CI/CD pipelines and PR checks.
  - The team also discussed which hosted AgoraCloud instance should be used as the backend for the UI end to end test suites
- Marc and Waleed discussed how and when Waleed should integrate the package for projects, project lanes and project tasks (please see [#66](https://github.com/AgoraCloud/ui/issues/66)). Marc will have the package integration and a complete and functioning web application done by the 15th of October, as agreed upon during the last meeting (October 4 meeting notes can be viewed [here](https://github.com/AgoraCloud/server/wiki/Meeting-Notes-October-4,-2021#decisions)). On the 15th of October, Waleed will pick up the changes from Marcs branch and will integrate the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) package for projects, project lanes and project tasks. A new issue will be opened for Waleeds integration.

  - While Waleed could work on the integration right now in parallel with Marc, Waleed prefers to wait for Marc to finish his portion of the integration so that when he merges Marcs branch, he has a complete and functioning application to test his changes on.

## Decisions

- Our next meeting will be Thursday October 14th, 2021
- The development AgoraCloud instance will be used as the backend for the end to end test suites
- **SEG4105:** Since Marc and Waleed do not have their pitches ready yet (i.e. project deliverable 1), and since we have already discussed what the pitches are going to be in advance during our last meeting on October 4th, we will delay the pitch discussion to Thursdays meeting (October 14th at 7:00 PM) where we will briefly discuss all the pitches and make any modifications to the winning pitch, which we already know is Marcs pitch. Please see the October 4 meeting notes [here](https://github.com/AgoraCloud/server/wiki/Meeting-Notes-October-4,-2021#discussion-topics) for more details.

## Action Items

- Issues were assigned to sprint 22 for the ui team

## Resources

- [Sprint 22 Kanban board](https://github.com/orgs/AgoraCloud/projects/22)
