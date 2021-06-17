# Overview

The authorization approach used by AgoraCloud is a mixture between `role-based` and `claim-based` authorization.

## Terminology

- **Super Admin:** An admin user that has privileged access to all resources running on the AgoraCloud platform (workspaces, deployments, etc). For example, the admin user created with the `ADMIN_EMAIL` and `ADMIN_PASSWORD` environment variables is a super admin.
- **Workspace Admin:** An admin user that has privileged access to all resources running under that specific workspace (deployments, projects, wiki, etc). For example, when a user creates a workspace, that user is naturally the workspace admin.

## Super Admin Privileges

A super admin can:

- CRUD all workspaces, deployments, wiki sections, wiki pages, projects, project lanes and project tasks
- Assign and retract super admin privileges to/from users
- Trigger reset user password emails and change users passwords
- Delete users

## Workspace Admin Privileges

A workspace admin can, for a specific workspace:

- CRUD all deployments, wiki sections, wiki pages, projects, project lanes and project tasks
- Assign and retract workspace admin privileges to/from users
- Assign and retract CRUD actions to/from users (for example, grant a user the ability to CRUD deployments only)
- Add and remove users
- Specify the maximum number of deployments each specific user is allowed to create?

## Roles

- `user`
- `super_admin`
- `workspace_admin`

## Actions

At a high level, AgoraCloud has the following resource hierarchy:

- Workspaces
  - Deployments
  - Projects
    - Project Lanes
      - Project Tasks
  - Wiki Sections
    - Wiki Pages
  - Shortcuts

Each of the latter resources has CRUD actions, as follows:

### Workspaces

- `workspaces:create`
- `workspaces:read`
- `workspaces:update`
- `workspaces:delete`

### Deployments

- `deployments:create`
- `deployments:read`
- `deployments:proxy`
- `deployments:update`
- `deployments:delete`

### Wiki

- `wiki:create` (grants `wiki_sections:create` and `wiki_pages:create`)
- `wiki:read` (grants `wiki_sections:read` and `wiki_pages:read`)
- `wiki:update` (grants `wiki_sections:update` and `wiki_pages:update`)
- `wiki:delete` (grants `wiki_sections:delete` and `wiki_pages:delete`)

#### Wiki Sections

- `wiki_sections:create`
- `wiki_sections:read`
- `wiki_sections:update`
- `wiki_sections:delete`

#### Wiki Pages

- `wiki_pages:create`
- `wiki_pages:read`
- `wiki_pages:update`
- `wiki_pages:delete`

### Projects

#### Projects

- `projects:create`
- `projects:read`
- `projects:update`
- `projects:delete`

#### Project Lanes

- `project_lanes:create`
- `project_lanes:read`
- `project_lanes:update`
- `project_lanes:delete`

#### Project Tasks

- `project_tasks:create`
- `project_tasks:read`
- `project_tasks:update`
- `project_tasks:delete`

### Shortcuts

- `shortcuts:create`
- `shortcuts:read`
- `shortcuts:proxy`
- `shortcuts:update`
- `shortcuts:delete`

### Example

For example, for a user to create a project task, they would need to have the following actions:

- `project_tasks:create`
- `project_lanes:read`
- `projects:read`
- `workspaces:read`

## New Models

### Permission

The permission schema will be used to keep track of a users roles and actions.

For example, a user with full access to deployments only would have the following permissions schema:

```json
{
  "id": "6018c8a1dc4e424ecffd9b94",
  "user": {
    "id": "61218c8a1dc4e424ecffd9b81"
  },
  "roles": ["user"],
  "permissions": ["workspaces:read"],
  "workspaces": {
    "61218a8a1gc4r424ecffd9b81": {
      "roles": ["user"],
      "permissions": [
        "deployments:create",
        "deployments:read",
        "deployments:proxy",
        "deployments:update",
        "deployments:delete"
      ]
    }
  }
}
```
