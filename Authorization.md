> **NOTE:** This is a work in progress and is not finalized yet

# Roles

- `admin`
- `user`

# Permissions

- `deployments`
- `projects`
- `tasks`

# Terminology

- **Super Admin:** An admin user that has privileged access to all resources running on the AgoraCloud platform (workspaces, deployments, etc).
- **Workspace Admin:** An admin user that has privileged access to all resources running under that specific workspace (deployments, projects, wiki, etc).

# Application Wide

A super admin can:

- CRUD all workspaces, deployments, wiki sections, wiki pages, projects, project lanes and project tasks
- Assign and retract application wide administrative privileges to/from users
- Reset users passwords, change users passwords
- Delete users

# Workspace Wide

A workspace admin can:

- Assign and retract administrative privileges to/from users in that specific workspace
- Assign and retract CRUD permissions to/from users in that specific workspace (for example, grant a user the ability to CRUD deployments only)
- Add and remove users from the workspace
- CRUD all deployments, wiki sections, wiki pages, projects, project lanes and project tasks in the given workspace
- Limit a user to create x number of deployments only

# Others

- Only the user that created a deployment can access it. For now, there is no concept of sharing deployments amongst users or allowing multiple users to access deployments.
