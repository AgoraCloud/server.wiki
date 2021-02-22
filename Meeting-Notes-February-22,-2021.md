## Date

February 22, 2021 at 12:20 PM

## Duration

50 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss the ui team sprint 3 progress
- Discuss the server team sprint 4 progress
- Assign issues to Sprint 5 for both the ui and server teams

## Discussion Topics

- Said discussed all the changes he had to make during Sprint 4 to implement Swagger (used for API documentation), wiki APIs and projects APIs
- The advantages and disadvantages of using the server model for the ui forms instead of using custom flattened out models that are ui specific
- The layout of the wiki (wiki sections and wiki pages)
- How a user will create, edit and delete a workspace
- Create deployments flow

## Action Items

- Said will create the `v0.4.0` release for the server by tonight
- Said will create the `v0.3.0` release for the ui by tonight
- Issues where assigned to Sprint 5 for both the server and ui teams
- Said demoed Swagger, new wiki APIs and projects APIs
- Said will work on what the authorization hierarchy, roles and permissions should look like and present them during Fridays meeting
- Waleed demoed the new create workspace functionality, side menu and app bar (sign out functionality)
- Marc demoed the new create and view deployments functionality
- Marc will make some [quick fixes](https://github.com/AgoraCloud/ui/issues/13#issuecomment-783551943) to the create deployments form and merge the code to `develop` by tonight
- Marc demoed the new urls the app will use (for example, the url for a selected workspace would be `/w/:workspaceId`)
- Marc demoed some preliminary wiki functionality

## Decisions

- All ui forms will use the server models for simplicity and readability
- We will be embedding a side menu inside the main wiki page, where users can view wiki sections and pages inside each section ([preview](https://material-ui.com/components/breadcrumbs/#RouterBreadcrumbs.tsx))
- The app bar will contain a `+` button to the left of the my profile icon, which when clicked, will allow a user to create a workspace
- The workspaces dropdown will have a gear (settings) icon next to each workspace name, which when clicked, will allow a user to edit or delete the workspace
- Our next meeting will be on Friday after the Capstone lecture
