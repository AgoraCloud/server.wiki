## Date

October 18, 2021 at 7:55 PM

## Duration

60 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss sprint 22 progress for the ui team
- Assign issues to sprint 23 for the ui team
- Discuss the SEG4105 project

## Discussion Topics

- **SEG4105** - Said discussed that he will be breaking down all the work that needs to be done for the SEG4105 project during reading week. Said will also get the deployment scaling method and workstation APIs work done during reading week to make sure that the frontend team can develop at their own pace for the weeks to come.
- Waleed discussed his progress on the sidebar and top bar end to end test suites task (please see [#82](https://github.com/AgoraCloud/ui/issues/82)). Waleed is almost done working on this issue but needs Said to create two accounts, one with super admin privileges and one with regular user permissions, to use within the test suites.
- Marc discussed his progress on integrating the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) (please see [#64](https://github.com/AgoraCloud/ui/issues/64) and [#66](https://github.com/AgoraCloud/ui/issues/66)):

  - Marc created all the new models needed for permissions and users. This means that Marc should finish integrating the package into any user and permission related pages very soon, which is the final stretch in the integration.
  - Marc got rid of the 110 build errors that occurred when we ran `npm run build`
  - Marc also fixed a mobx issue that was preventing the UI from rerendering whenever any data changes occurred

- The team also discussed whether they should stop the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) integration right now, park it and dedicate their full efforts towards working on bugs. Waleed and Said were in favor of this but the team has collectively decided that 2 or 3 more days won't make a dent considering the integration has taken 5 weeks already. Waleed also said if we do deliver the integration by Thursday, it might take him longer to deliver issues and tasks since he is not familiar with how the package works and needs to take the time to learn. Marc mentioned that he is willing to meet with Waleed regularly this week and next week during reading week to help with the integration. The team went through all the open high priority issues and discussed whether they would be able to deliver all the work needed on time.

## Decisions

- As a team, we have collectively decided that Marc will have till Thursday October 21th 7:00 PM to complete the package integration. If the package integration is not complete by Thursday, Marc will park the integration and continue working on it at a later date. We have decided to take this drastic action since we need to make sure all the bugs are fixed in the frontend by the end of November, as discussed today with the professor. If Marc does deliver the package integration on Thursday, Waleed will go ahead with integrating the package for projects, project lanes and project tasks while Marc continues working on other tasks. This was discussed with the professor today during the synchronous lecture and we thought it should be mentioned here.

## Action Items

- Issues were assigned to sprint 23 for the ui team
- Our next meeting will be Monday October 25th at 11:00 AM

## Resources

- [Sprint 23 Kanban board](https://github.com/orgs/AgoraCloud/projects/23)
