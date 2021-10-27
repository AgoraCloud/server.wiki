> For a more detailed description of all REST APIs, please check the [Swagger documentation](https://github.com/AgoraCloud/server#swagger-ui-api-documentation).

# Authentication REST APIs

| API                       | Method | Description                                                                        |
| :------------------------ | :----: | :--------------------------------------------------------------------------------- |
| /api/auth/register        |  POST  | Create a new account                                                               |
| /api/auth/login           |  POST  | Log in, sets cookies in the browser containing the JWT token and JWT refresh token |
| /api/auth/logout          |  POST  | Log out, clears the browser cookies containing the JWT token and JWT refresh token |
| /api/auth/refresh         |  POST  | Generates a new JWT token and updates the browsers cookies                         |
| /api/auth/forgot-password |  POST  | Sends an email to users containing instructions on how to change their password    |
| /api/auth/change-password |  POST  | Allows users to change their password                                              |
| /api/auth/verify-account  |  POST  | Allows users to verify their account after sign up                                 |

# Authorization REST APIs

| API                                                    | Method | Description                                                                                   |
| :----------------------------------------------------- | :----: | :-------------------------------------------------------------------------------------------- |
| /api/user/permissions                                  |  GET   | Get the logged in users permissions                                                           |
| /api/users/:userId/permissions                         |  GET   | Get a users application-wide and workspace-wide permissions (accessible by super admins only) |
| /api/workspaces/:workspaceId/users/:userId/permissions |  GET   | Get a users workspace-wide permissions (accessible by super admins and workspace admins)      |
| /api/users/:userId/permissions                         |  PUT   | Update a users permissions application-wide (accessible by super admins only)                 |
| /api/workspaces/:workspaceId/users/:userId/permissions |  PUT   | Update a users permissions workspace-wide (accessible by super admins and workspace admins)   |

# Auditing REST APIs

| API                                | Method | Description                                                                                              |
| :--------------------------------- | :----: | :------------------------------------------------------------------------------------------------------- |
| /api/audit                         |  GET   | Get all audit logs (accessible by super admins only)                                                     |
| /api/workspaces/:workspaceId/audit |  GET   | Get all audit logs for the workspace with the given id (accessible by super admins and workspace admins) |

# Users REST APIs

| API            | Method | Description                                                         |
| :------------- | :----: | :------------------------------------------------------------------ |
| /api/user      |  GET   | Get the logged in users information                                 |
| /api/user      |  PUT   | Update the logged in users information                              |
| /api/user      | DELETE | Delete the logged in user                                           |
| /api/users     |  GET   | Get all users (accessible by super admins only)                     |
| /api/users     |  POST  | Create a user (accessible by super admins only)                     |
| /api/users/:id |  PUT   | Update the user with the given id (accessible by super admins only) |
| /api/users/:id | Delete | Delete the user with the given id (accessible by super admins only) |

# Workspaces REST APIs

| API                                        | Method | Description                                                                                                              |
| :----------------------------------------- | :----: | :----------------------------------------------------------------------------------------------------------------------- |
| /api/workspaces                            |  GET   | Get all the users workspaces                                                                                             |
| /api/workspaces/:id                        |  GET   | Get the users workspace with the given id                                                                                |
| /api/workspaces/:workspaceId/metrics       |  GET   | Get the metrics of the workspace with the given id                                                                       |
| /api/workspaces/:workspaceId/users         |  GET   | Get all users in the workspace with the given id                                                                         |
| /api/workspaces                            |  POST  | Create a workspace                                                                                                       |
| /api/workspaces/:id                        |  PUT   | Update a workspace with the given id                                                                                     |
| /api/workspaces/:workspaceId/users         |  PUT   | Add a user to the workspace with the given id (accessible by super admins and workspace admins)                          |
| /api/workspaces/:id                        | DELETE | Delete a workspace with the given id                                                                                     |
| /api/workspaces/:workspaceId/users/:userId | DELETE | Remove the user with the given id from the workspace with the given id (accessible by super admins and workspace admins) |

# Deployments REST APIs

| API                                                  | Method | Description                                                               |
| :--------------------------------------------------- | :----: | :------------------------------------------------------------------------ |
| /api/workspaces/:workspaceId/deployments             |  GET   | Get all the users deployments in the given workspace                      |
| /api/workspaces/:workspaceId/deployments/:id         |  GET   | Get the users deployments with the given id in the given workspace        |
| /api/workspaces/:workspaceId/deployments/images      |  GET   | Get all the allowed deployment images                                     |
| /api/workspaces/:workspaceId/deployments/:id/logs    |  GET   | Get the users deployment logs with the given id in the given workspace    |
| /api/workspaces/:workspaceId/deployments/:id/metrics |  GET   | Get the users deployment metrics with the given id in the given workspace |
| /api/workspaces/:workspaceId/deployments             |  POST  | Create a deployment in the given workspace                                |
| /api/workspaces/:workspaceId/deployments/:id         |  PUT   | Update a deployment with the given id in the given workspace              |
| /api/workspaces/:workspaceId/deployments/:id         | DELETE | Delete a deployment with the given id in the given workspace              |
| /api/workspaces/:workspaceId/deployments/:id /on     |  PUT   | Turn on the deployment with the given id in the given workspace           |
| /api/workspaces/:workspaceId/deployments/:id /off    |  PUT   | Turn off the deployment with the given id in the given workspace          |

# Proxy REST APIs

| API                   | Method | Description                                           |
| :-------------------- | :----: | :---------------------------------------------------- |
| /proxy/:deploymentId/ |  All   | Proxies all connections to the code-server deployment |

# Health REST APIs

| API                   | Method | Description                                     |
| :-------------------- | :----: | :---------------------------------------------- |
| /api/health/readiness |  GET   | Get the readiness state of the server container |
| /api/health/liveness  |  GET   | Get the liveness state of the server container  |

# Wiki REST APIs

## Wiki Sections REST APIs

| API                                       | Method | Description                                                         |
| ----------------------------------------- | :----: | :------------------------------------------------------------------ |
| /api/workspaces/:workspaceId/sections     |  GET   | Get all the users wiki sections in the given workspace              |
| /api/workspaces/:workspaceId/sections/:id |  GET   | Get the users wiki section with the given id in the given workspace |
| /api/workspaces/:workspaceId/sections     |  POST  | Create a wiki section in the given workspace                        |
| /api/workspaces/:workspaceId/sections/:id |  PUT   | Update a wiki section with the given id in the given workspace      |
| /api/workspaces/:workspaceId/sections/:id | DELETE | Delete a wiki section with the given id in the given workspace      |

## Wiki Pages REST APIs

| API                                                        | Method | Description                                                                       |
| ---------------------------------------------------------- | :----: | :-------------------------------------------------------------------------------- |
| /api/workspaces/:workspaceId/sections/:sectionId/pages     |  GET   | Get all the users wiki pages in the given wiki section and workspace              |
| /api/workspaces/:workspaceId/sections/:sectionId/pages/:id |  GET   | Get the users wiki page with the given id in the given wiki section and workspace |
| /api/workspaces/:workspaceId/sections/:sectionId/pages     |  POST  | Create a wiki page in the given wiki section and workspace                        |
| /api/workspaces/:workspaceId/sections/:sectionId/pages/:id |  PUT   | Update a wiki page with the given id in the given wiki section and workspace      |
| /api/workspaces/:workspaceId/sections/:sectionId/pages/:id | DELETE | Delete a wiki page with the given id in the given wiki section and workspace      |

# Projects REST APIs

| API                                       | Method | Description                                                     |
| ----------------------------------------- | :----: | --------------------------------------------------------------- |
| /api/workspaces/:workspaceId/projects     |  GET   | Get all the users projects in the given workspace               |
| /api/workspaces/:workspaceId/projects/:id |  GET   | Get the users projects with the given id in the given workspace |
| /api/workspaces/:workspaceId/projects     |  POST  | Create a project in the given workspace                         |
| /api/workspaces/:workspaceId/projects/:id |  PUT   | Update a project with the given id in the given workspace       |
| /api/workspaces/:workspaceId/projects/:id | DELETE | Delete a project with the given id in the given workspace       |

## Lanes REST APIs

| API                                                        | Method | Description                                                        |
| ---------------------------------------------------------- | :----: | ------------------------------------------------------------------ |
| /api/workspaces/:workspaceId/projects/:projectId/lanes     |  GET   | Get all the lanes in the given project and workspace               |
| /api/workspaces/:workspaceId/projects/:projectId/lanes/:id |  GET   | Get the lane with the given id in the given project and workspace  |
| /api/workspaces/:workspaceId/projects/:projectId/lanes     |  POST  | Create a lane in the given project and workspace                   |
| /api/workspaces/:workspaceId/projects/:projectId/lanes/:id |  PUT   | Update a lane with the given id in the given project and workspace |
| /api/workspaces/:workspaceId/projects/:projectId/lanes/:id | DELETE | Delete a lane with the given id in the given project and workspace |

## Tasks REST APIs

| API                                                                      | Method | Description                                                             |
| ------------------------------------------------------------------------ | :----: | ----------------------------------------------------------------------- |
| /api/workspaces/:workspaceId/projects/:projectId/lanes/:laneId/tasks     |  GET   | Get all the tasks in the given project lane and workspace               |
| /api/workspaces/:workspaceId/projects/:projectId/lanes/:laneId/tasks/:id |  GET   | Get the task with the given id in the given project lane and workspace  |
| /api/workspaces/:workspaceId/projects/:projectId/lanes/:laneId/tasks     |  POST  | Create a task in the given project lane and workspace                   |
| /api/workspaces/:workspaceId/projects/:projectId/lanes/:laneId/tasks/:id |  PUT   | Update a task with the given id in the given project lane and workspace |
| /api/workspaces/:workspaceId/projects/:projectId/lanes/:laneId/tasks/:id | DELETE | Delete a task with the given id in the given project lane and workspace |

# Shortcuts REST APIs

| API                                        | Method | Description                                                     |
| ------------------------------------------ | :----: | --------------------------------------------------------------- |
| /api/workspaces/:workspaceId/shortcuts     |  GET   | Get all the users shortcuts in the given workspace              |
| /api/workspaces/:workspaceId/shortcuts/:id |  GET   | Get the users shortcut with the given id in the given workspace |
| /api/workspaces/:workspaceId/shortcuts     |  POST  | Create a shortcut in the given workspace                        |
| /api/workspaces/:workspaceId/shortcuts/:id |  PUT   | Update a shortcut with the given id in the given workspace      |
| /api/workspaces/:workspaceId/shortcuts/:id | DELETE | Delete a shortcut with the given id in the given workspace      |
