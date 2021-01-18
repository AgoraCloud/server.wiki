## Date

January 15, 2021 at 4:00 PM

## Duration

1 hour and 30 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Said discussess and demos REST API functionality
- Decide on the QA strategy
- Decide on the build strategy
- Decide meeting schedule/strategy

## Discussion Topics

- The server proxy functionality (to code-server containers) was demoed live
- REST API functionality was demoed live using Postman

## Action Items

- Said shows the ui team where they can locate all dto (data transfer objects) in the server repository
- Postman collections that Said used to store API requests where exported and given to the ui team
- A GitHub workflows file was created for both the server and ui repositories
  - On push to master, in each repository, a docker container is built and published to DockerHub
- Both the server and ui repositories will have two branches (in addition to feature branches):
  - `main`: Contains production code. The `develop` branch will be merged into the `main` branch on every release.
  - `develop`: Contains staging code. Individual developers will merge their feature branches into the `develop` branch.

## Decisions

- Meetings will be scheduled on a as-needed basis
- Said will have to generate Swagger files with all API information so that it is easier for the ui team to use APIs
