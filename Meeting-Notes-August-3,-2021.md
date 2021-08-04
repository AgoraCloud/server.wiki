## Date

August 3, 2021 at 8:10 PM

## Duration

45 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ❌     |
| Marc Frame   |     ✔      |

## Goals

- Discuss Sprint 16 progress for the server and ui teams

## Discussion Topics

- Said discussed all the changes he had to make to authenticate and authorize websockets (see [#91](https://github.com/AgoraCloud/server/issues/91))
- Said and Marc discussed the auto on off feature where a deployment would scale down to 0 replicas in Kubernetes if there have been no active connections in the past 15 minutes to save cost (and the deployment would scale back up to 1 replicas when the user proxies the deployment again)
  - This wil be accompanied by two REST APIs to allow users to manually spin up and spin down deployments
- Said and Marc discussed how services should work and how they should be designed and implemented server-side and client-side

## Action Items

- Marc showed Said a live elastic search cluster (and its accompanying Docker Compose file) with a thousands of data endpoints

## Decisions

- Our next meeting will be Monday August 9th, 2021 at 7:00 PM
