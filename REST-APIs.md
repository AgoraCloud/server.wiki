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

# Users REST APIs

| API       | Method | Description                                    |
| :-------- | :----: | :--------------------------------------------- |
| /api/user |  GET   | Get the current signed in users information    |
| /api/user |  PUT   | Update the current signed in users information |
| /api/user | DELETE | Delete the current signed in user              |

# Workspaces REST APIs

| API                 | Method | Description                               |
| :------------------ | :----: | :---------------------------------------- |
| /api/workspaces     |  GET   | Get all the users workspaces              |
| /api/workspaces/:id |  GET   | Get the users workspace with the given id |
| /api/workspaces     |  POST  | Create a workspace                        |
| /api/workspaces/:id |  PUT   | Update a workspace with the given id      |
| /api/workspaces/:id | DELETE | Delete a workspace with the given id      |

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
