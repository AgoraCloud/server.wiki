## Date

June 14, 2021 at 7:00 PM

## Duration

45 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss Sprint 12 progress for the server and ui team

## Discussion Topics

- Said discussed the changes he had to make to allow workspace admins to invite users by email instead of by user id ([Issue #63](https://github.com/AgoraCloud/server/issues/63))
- Said discussed the new `pre-commit` git Husky hook that will automatically format and lint code before commits in all three repositories ([Issue #75](https://github.com/AgoraCloud/server/issues/75))
- Said will work on allowing multiple AgoraCloud instances to be deployed on the same cluster. This will allow Said to listen for new container builds and deploy team member changes on the same cluster, to separate agoracloud instances, on separate subdomains. This will allow team members to view their changes on a separate AgoraCloud instance without interfering with any other team members changes as soon as their container image is built.
- Marc discussed his progress on building the base package that will be used to build a package specific to Agoracloud (see [this comment](https://github.com/AgoraCloud/ui/issues/61#issuecomment-861062083) and [this comment](https://github.com/AgoraCloud/ui/issues/61#issuecomment-861062182))

## Action Items

- `Sprint 12` milestone was closed in both the `server` and `ui` repositories
- Issues were created and assigned to the `Sprint 13` milestone in both the `server` and `ui` repositories
- Waleed and Marc's issues assigned to `Sprint 12` were bumped up to `Sprint 13`

## Decisions

- Our next meeting will be Monday June 21, 2021 at 7:00 PM
