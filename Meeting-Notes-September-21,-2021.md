## Date

September 21, 2021 at 7:00 PM

## Duration

90 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss sprint 18 progress for both the ui and server teams
- Assign issues to sprint 19 for the both the ui and server teams
- Discuss Marc's progress on the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) integration
- Discuss Waleeds thoughts on the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) outline Marc has prepared
- Decide whether the team should proceed with integrating Marc's [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models)

## Discussion Topics

- Marc discussed the package integration outline he has created over the weekend, which can be viewed [here](https://github.com/AgoraCloud/ui/tree/marc/src/app/NewWorkspace). Specifically, Marc discussed the nearly complete workspaces model with the package integrated, which can be viewed [here](https://github.com/AgoraCloud/ui/blob/eeae14818324c2931fc8dafd1b2e2d3df7053c0f/src/app/NewWorkspace/models/index.ts#L12). Marc has mentioned that he is aiming for noon tomorrow to completely finish the workspace and deployments model.
- Waleed discussed what he thinks about the outline. Waleed mentioned that the workspaces and deployments outline should have been completed by the end of last week as agreed upon but recognized that time delays do occur. Waleed mentioned that he seen the benefits Marcs package brings to the table since the start but had concerns about time constraints and possible issues that may arise during the integration. Waleed would like to move forward with the package integration, since Marc seems to be making good progress with the integration, is consistently fixing any issues that arise during the integration and is updating the team regularly.
- After Said listened to both sides, Said asked the team whether the team would like to move forward with the package integration. It was a unanimous yes. Therefore, the team will be moving forward with integrating the package into the UI.
- Since the team is moving forward with the integration, Said and Waleed do not want Marc to set too strict of deadlines and overwork himself to deliver the workspaces and deployments model integration. Hence, the team decided that Marc should dedicate his focus this sprint (which ends on September 27) towards integrating the package with the workspaces and deployments model while ironing any issues that arise. This ensures that Waleed has a fully implemented example of how the package is used and implemented so that he could implement the package for projects and project boards at the end of this sprint/next sprint.
- We also discussed any current open issues that can be worked on in parallel while Marc finishes the models that can be assigned to Waleed. The team ended up assigning two issues to Waleed ([#74](https://github.com/AgoraCloud/ui/issues/74) and [#40](https://github.com/AgoraCloud/ui/issues/40)).
- Marc and Waleed discussed which store injection option to go with (see [#79](https://github.com/AgoraCloud/ui/issues/79))
- The team discussed which testing strategy the UI should go with. The team agreed that end to end testing should be the focus, as end to end testing focuses on the overall logic and flow of the app from the users perspective instead of the implementation. For more details, please see [#74](https://github.com/AgoraCloud/ui/issues/74).

## Decisions

- Due to the numerous benefits Marc's [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) brings to the table and due to Marc's current progress, we will be moving forward with the package integration into the UI. To track Marc and Waleeds progress as they integrate the package into the UI, please look at [#66](https://github.com/AgoraCloud/ui/issues/66).

## Action Items

- Issues were assigned to sprint 19 for both the ui and server teams
- Marc and Said walked Waleed through the process of setting up the proxy target environment variable, so that the UI can proxy API requests to the server during development. For more information, please look at [#80](https://github.com/AgoraCloud/ui/issues/80).
