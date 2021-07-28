## Date

July 27, 2021 at 7:40 PM

## Duration

80 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ❌     |
| Marc Frame   |     ✔      |

## Goals

- Discuss Sprint 15 progress for the server and ui teams
- Assign issues and start Sprint 16 for the server and ui teams

## Discussion Topics

- Said discussed all the changes he had to make to get the new `UBUNTU` deployment type to work, including all the proxy challenges faced and proxy changes that were made (see [#87](https://github.com/AgoraCloud/server/issues/87) for more details)
- Said demoed the new `UBUNTU` deployment and showed Marc how it works
- Said and Marc discussed how the services feature of AgoraCloud should work and how it should be implemented server side
- Said and Marc discussed how AgoraCloud should version it's API and classes (DTOs) in the future when the need arises
- Said and Marc discussed how to use `class-validator` to create deployment type specific classes for data validation (DTOs) to make deployment scaffolding and kubernetes deployment agnostic of the deployment type
- Marc discussed his progress on the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models). Marc has been working on automatically generating forms with all the needed inputs (instead of manually typing out forms every time) based on the configuration passed.
- Marc will be working on strong typing the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) next
- Said and Marc discussed multiple strategies on how to save hosting costs in the cloud when a deployment is not actively being used. The following main ideas were proposed:
  - Manual start and stop at the request of a user
  - Auto scaler feature: detect active connections, if none sleep after X minutes
    - Active hours setting: 8:00am - 6:00pm
      - if during active hours, don't auto-scale

## Action Items

- `Sprint 15` milestone was closed in both the server and ui repositories
- Issues were created and assigned to the `Sprint 16` milestone in both the server and ui repositories

## Decisions

- Our next meeting will be Monday August 3rd, 2021 at 7:00 PM
