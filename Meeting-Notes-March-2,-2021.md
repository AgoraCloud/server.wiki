## Date

March 1, 2021 at 1:00 PM

## Duration

80 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss sprint 5 progress for both the ui and server teams
- Discuss issues that can be tackled during sprint 6 for both the ui and server teams

## Discussion Topics

- We expressed our frustration with how busy and packed our last week was, we had 3 midterms and could not find any time to work on AgoraCloud
- Said informed the team that he was able to get free access to a hosted Kubernetes cluster on a platform called Civo, with $70 USD in free credit every month for the foreseeable future
- How authorization should be handled and what authorization approach will be used (permissions, roles, admin users, etc)
- How metrics should be displayed for deployments and workspaces in the ui
- Audit logs
- How users should be able to access workspace functionality (such as creating a workspace or changing a workspaces settings)
- What the deployment information page should look like (how we display a deployments resource usage and logs)

## Action Items

- For the ui and server, we moved all sprint 5 issues to sprint 6
- Sprint 5 for both the ui and server is now closed (there will be no releases for sprint 5)
- Said demoed AgoraCloud running on the newly created Kubernetes cluster on Civo
- Said will create a final draft for the authorization approach and hierarchy that will be used after todays discussion ([documentation](https://github.com/AgoraCloud/server/wiki/Authorization))

## Decisions

- We will be using the Civo Kubernetes cluster for any demos
- We will use gauges to display cpu, memory and storage utilization for workspaces and deployments
- Super and workspace admins will be able to see an audit log of all actions performed on Agoracloud (for example, as an administrator of workspace x, I can see that user y created a deployment z at a specific time)
- We will create a new `Workspace` section in the side menu that will display all available actions for workspaces (`Create Workspace`, `Settings` and `Metrics`)
