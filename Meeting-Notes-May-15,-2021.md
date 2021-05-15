## Date

May 15, 2021 at 3:15 PM

## Duration

85 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss how long our sprints should be
- Discuss how often and when should we meet
- Discuss our development workflow and coding practices
- Discuss what issues/features the server team should tackle during the Summer
- Discuss what issues/features the ui team should tackle during the Summer

## Discussion Topics

- Said discussed the new Civo cluster he created. The created civo cluster has 3 nodes, each with 4 cores and 8 Gb of ram. We agreed that we should use AgoraCloud for all our development needs for a few days to experience first-hand what it is like and see if there are any issues or things we can improve on.
- We discussed the current state of our development workflow. We agreed that what we are doing right now (a branch per author with automated CI/CD) works really well for our needs, especially since we are a small team.
- We discussed the current state of our coding practices. We agreed that each developer has to merge the `develop` branch into their author branch before starting development to make sure the author has the latest changes and no major merge conflicts will occur.
- We discussed what issues we should tackle and what new features we should introduce to the platform over the Summer. See the `Issues and Features` section below for more details.

## Action Items

- Said will create new milestones and issues in GitHub by Sunday night (May 16, 2021)

## Decisions

- We will have biweekly sprints
- Our first sprint starts this Monday (May 17, 2021)
- We will meet once every week, every Saturday at 4:00 PM

## Issues and Features

> The following issues and features, for both the ui and server, will be converted into issues and assigned to Milestones on GitHub

### Server

- Created a shared npm package for the data models
- Refactor deployments:
  - Use https for code-server
  - Tackle TODO's in KubernetesService
  - Allow updating a deployments version (for deployment version updates - Upgrade version in UI)
  - Rename /api/workspaces/:workspaceId/deployments/images endpoint?
  - Add deployment types
    - Ubuntu
    - IntelliJ
    - Jupyter Notebook (multiple playbooks, which ones?)
    - More?
- Implement services
  - Use the deployment API for services
  - Add a type enum type `DEPLOYMENT` OR `SERVICE` and provide query params for easy ui filtering
  - Access rights of services - allow everyone in the workspace to access it or a specific deployment to access it
  - Types:
    - Databases:
      - MySQL
      - PostgreSQL
      - Redis
      - MongoDB
    - Elasticsearch
- Implement shortcuts (/api/workspaces/:workspaceId/shortcuts)

- Try using the Kubernetes proxy api to proxy deployments instead of using services?
- Add profile picture support for users
- Implement SSO, LDAP and Active Directory?
- Implement notifications (using websockets?)
  - Deployment failed or running notification
  - User added or removed from workspace notification
- Look into resetting password while signed in
- COME BACK TO THIS LATER - When a user is removed, keep data instead of deleting it (maybe assign it to the workspace admin)?
- E2E tests

### UI

- Code cleanup/ re-organization / re-factoring - 2 sprints (4 weeks)

  - Make sure all form input field titles and validation messages are all capitalized
  - File structure changes
  - Unify data models and form API calls
  - Dto through the server npm package
  - Add comments to the code
  - Code formatting and linting pre-commit (SAID)

- Look into why a deployment goes to updating when the name gets updated (probably ui issue)
- Clean the login form on successful in all auth pages
- Submit values on enter press in all auth pages
- Allow snackbar notifications to be dismissed
- Fix the issue when a new user is created and there is no workspace, the ui gets stuck on /w/new with nothing being displayed

- Redesign
- Setup and write end to end tests

- Use the /api/workspaces/:workspaceId/deployments/images endpoint for deployments
- Refactor deployments
  - Add isFavorite
  - Accommodate new deployment type and version
  - Proxy page enhancements
  - Add `Update Deployment` button
- Add services functionality
- Add shortcuts functionality
- Disable functionality (not hide) based on the users permissions (ex: disable create workspace button if user doesn't have the workspaces:create permission)
  - Example: If I want to create a deployment and I don't have sufficient privileges, the `Create Deployment` button should be disabled NOT hidden
  - Show a tooltip `You do not have sufficient privileges to perform this action` when the user hovers over the disabled button
- Templates (a pre-configured combination of deployments and services - tech stack like MERN)
- Add notifications functionality (if we decide to add it)
