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

- `create_workspace`
- `read_workspace`
- `update_workspace`
- `delete_workspace`

### Deployments

- `create_deployment`
- `read_deployment`
- `proxy_deployment`
- `update_deployment`
- `delete_deployment`

### Wiki

#### Wiki Sections

- `create_wiki_section`
- `read_wiki_section`
- `update_wiki_section`
- `delete_wiki_section`

#### Wiki Pages

- `create_wiki_page`
- `read_wiki_page`
- `update_wiki_page`
- `delete_wiki_page`

### Projects

#### Projects

- `create_project`
- `read_project`
- `update_project`
- `delete_project`

#### Project Lanes

- `create_project_lane`
- `read_project_lane`
- `update_project_lane`
- `delete_project_lane`

#### Project Tasks

- `create_project_task`
- `read_project_task`
- `update_project_task`
- `delete_project_task`

## Updated Models Example

### User

```json
{
  "id": "6018c8a1dc4e424ecffd9b94",
  "fullName": "Said G",
  "email": "s.ghamra@hotmail.com",
  "role": "admin"
}
```

or

```json
{
  "id": "6018c8a1dc4e424ecffd9b94",
  "fullName": "Said G",
  "email": "s.ghamra@hotmail.com",
  "role": "user"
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
  "usersAndPermissions": [
    {
      "permissions": [
        "create_deployment",
        "read_deployment",
        "proxy_deployment",
        "update_deployment",
        "delete_deployment"
      ],
      "user": {
        "id": "6018c8a1dc4e424ecffd9b94"
      }
    }
  ]
}
```
