## Date

June 28, 2021 at 7:00 PM

## Duration

35 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss Sprint 13 progress for the server and ui teams
- Assign issues and start Sprint 14 for the server and ui teams

## Discussion Topics

- Said discussed AgoraCloud's new DevOps Kubernetes and Discord bot (for more details, please look at [#82](https://github.com/AgoraCloud/server/issues/82))
- Waleed discussed his progress on [#60](https://github.com/AgoraCloud/ui/issues/60). All the needed changes have been made and the issue is now closed. The UI repository code and file structure looks much more clean now.
- Marc discussed his progress on [#61](https://github.com/AgoraCloud/ui/issues/61). The [@mars-man/models](https://www.npmjs.com/package/@mars-man/models) package is close to being done and integration into the UI should happen by the end of sprint 14.
- Said and Waleed discussed a weird build issue that was happening when Waleed opened his first PR with the major file restructuring changes. It was thought to be an issue with the `build` PR check but that was ruled out as the issue was reproducible locally by Said. Said determined that the issue was happening because of some name mismatches (uppercase and lowercase folder and file names) that were caused by some changes not being committed. The necessary fixes were performed and pushed to develop by Said. Waleed then re-created his personal branch and re-cloned the repository locally. The `build` PR check now runs without any issues (see PR [#63](https://github.com/AgoraCloud/ui/pull/63)).

## Action Items

- `Sprint 13` milestone was closed in both the server and ui repositories
- Issues were created and assigned to the `Sprint 14` milestone in both the server and ui repositories

## Decisions

- Our next meeting will be Monday July 5th, 2021 at 7:00 PM
