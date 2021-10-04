## Date

October 4, 2021 at 11:30 AM

## Duration

75 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss sprint 20 progress for the ui team
- Assign issues to sprint 21 for the ui team
- Discuss the SEG4105 project (pitches and pitch duration)

## Discussion Topics

- Marc discussed the status of integrating the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) into all the forms and models in the UI (please see [#66](https://github.com/AgoraCloud/ui/issues/66)):

  - Marc has committed a working example of the package integrated into forms and models for workspaces and deployments
  - Marc will commit the remaining work he has locally to his branch by the end of today. This will allow Waleed to test his changes live while integrating the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) for projects, project boards and project tasks (starting tomorrow)
    - There are a few things that are currently broken in Marc's branch in terms of essential functionality. Since Marc has integrated the package and committed the changes to his own personal branch, Marc will need to fix all broken functionality on his branch so that Waleed can test his changes when he merges Marc's branch into his branch (to get the integration changes)

- Waleed discussed his progress on the authentication end to end test suites (please see [#81](https://github.com/AgoraCloud/ui/issues/81))
  - The authentication test suites are essentially done
  - Waleed will research best practices for using cypress, the UI automation framework, before committing the test suites
- The team discussed when the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) integration should be done (due date)
- The team discussed how many features should be delivered for SEG4105 (4th year project management course), as the team is using their Capstone 2 project for the SEG4105 course. A few ideas were discussed. However, the team decided to:
  - Use the Capstone 2 (SEG4911) meeting notes to track SEG4105 project meeting notes (since the team is using the same project for both courses)
  - Implement one feature that spans 6 weeks
  - Create an education oriented MVP (minimum viable product) using AgoraCloud's existing platform and technologies:
    - The project aims to breathe new life into older laptops and PC's present in middle schools and high schools, by allowing students to access cloud based Ubuntu and VSCode environments using any web browser. This will be a feature that will be developed over 6 weeks, by all members of the team.
    - Marc and Waleed will build a brand new web app (a simple one as this is an MVP). Said will create a wrapper API on the server that will be used by the web app to create workspaces and deployments.
    - This feature will not affect any of the issues or scopes pertaining to Capstone 2 (SEG4911) work.
    - Here is the MVP overview created by Marc: ![image](https://cdn.discordapp.com/attachments/832434457968377856/894614067048755230/download.png)

## Decisions

- We are aiming to finish the integration of the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) into all the forms and models in the UI by October 15, 2021 (please see [#66](https://github.com/AgoraCloud/ui/issues/66) for more information)

## Action Items

- Issues were assigned to sprint 21 for the ui team

## Resources

- [Sprint 21 Kanban board](https://github.com/orgs/AgoraCloud/projects/21)
