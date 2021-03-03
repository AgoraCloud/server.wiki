> **NOTE:** This is a work in progress and is not finalized yet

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
- Assign and retract CRUD permissions to/from users (for example, grant a user the ability to CRUD deployments only)
- Add and remove users
- Specify the maximum number of deployments each specific user is allowed to create?

## Roles

- `admin`
- `user`

## Permissions

### Workspaces

- `workspace:create`
- `workspace:read`
- `workspace:update`
- `workspace:delete`

### Deployments

- `deployment:create`
- `deployment:read`
- `deployment:proxy`
- `deployment:update`
- `deployment:delete`

### Wiki

#### Wiki Sections

- `wiki_section:create`
- `wiki_section:read`
- `wiki_section:update`
- `wiki_section:delete`

#### Wiki Pages

- `wiki_page:create`
- `wiki_page:read`
- `wiki_page:update`
- `wiki_page:delete`

### Projects

#### Projects

- `project:create`
- `project:read`
- `project:update`
- `project:delete`

#### Project Lanes

- `project_lane:create`
- `project_lane:read`
- `project_lane:update`
- `project_lane:delete`

#### Project Tasks

- `project_task:create`
- `project_task:read`
- `project_task:update`
- `project_task:delete`

## New Models

### Permission

```json
{
  "id": "6018c8a1dc4e424ecffd9b94",
  "user": {
    "id": "6018c8a1dc4e424ecffd9c12"
  },
  "permissions": ["workspace:create", "workspace:read", "workspace:update", "workspace:delete"]
}
```

and

```json
{
  "id": "6018c8a1dc4e424ecffd9b94",
  "user": {
    "id": "6018c8a1dc4e424ecffd9c12"
  },
  "workspace": {
    "id": "2428c8a1dc4e424ecffd9c12"
  },
  "permissions": ["deployment:create", "deployment:read", "deployment:update", "deployment:delete"]
}
```

## Updated Models Example

### User

```json
{
  "id": "6018c8a1dc4e424ecffd9b94",
  "fullName": "Said G",
  "email": "s.ghamra@hotmail.com",
  "roles": ["admin"]
}
```

or

```json
{
  "id": "6018c8a1dc4e424ecffd9b94",
  "fullName": "Said G",
  "email": "s.ghamra@hotmail.com",
  "roles": ["user"]
}
```

### Workspace

```json
{
  "id": "602e9fc2b16e7615190d2162",
  "name": "Testing1231313",
  "properties": {
    "resources": {
      "cpuCount": 2
    }
  },
  "users": [
    {
      "roles": ["admin"],
      "user": {
        "id": "6018c8a1dc4e424ecffd9b94"
      }
    }
  ]
}
```
