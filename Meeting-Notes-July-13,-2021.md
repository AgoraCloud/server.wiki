## Date

July 13, 2021 at 7:05 PM

## Duration

50 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss Sprint 14 progress for the server and ui teams
- Assign issues and start Sprint 15 for the server and ui teams

## Discussion Topics

- Said discussed how he fixed the SwaggerUI issue where Swagger would not load all the data models from the `@agoracloud/common` package (see [#79](https://github.com/AgoraCloud/server/issues/79))
- Said discussed his progress on the new Ubuntu deployment (see [#87](https://github.com/AgoraCloud/server/issues/87)) and the issue he is facing with proxying Ubuntu through the AgoraCloud server. TLDR: when the [linuxserver.io webtop](https://github.com/linuxserver/docker-webtop) container's base HTML page is loaded, all asset requests such as scripts and style files are made against the root domain (`example.domain.com`) instead of the root domain + proxy path (`example.domain.com/proxy/:deploymentId/`). A few potential solutions were discussed and they will be tried out by Said.
- Marc talked about his progress on the [@mars-man/models](https://www.npmjs.com/package/@mars-man/models) package. It should take Marc a week or so until the package is finalized and will be ready for use in AgoraCloud's UI. The major issue Marc was having has been solved.
- Due to personal reasons, Waleed was not able to work on [#64](https://github.com/AgoraCloud/ui/issues/64) (integrating `@agoracloud/common` into the UI). Therefore, it was pushed to the next sprint. Waleed said he will start working on the issue by tonight.

## Action Items

- `Sprint 14` milestone was closed in both the server and ui repositories
- Issues were created and assigned to the `Sprint 15` milestone in both the server and ui repositories

## Decisions

- Our next meeting will be Monday July 19th, 2021 at 7:00 PM
