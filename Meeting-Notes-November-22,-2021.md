## Date

November 22, 2021 at 7:10 PM

## Duration

75 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss sprint 27 progress for the server and ui teams
- Assign issues to sprint 28 for the server and ui teams

## Discussion Topics

- Said discussed his observations on how sometimes an AgoraCloud deployment would go to the RUNNING state while the Kubernetes deployment is not ready yet, leading to connection issues. This was addressed by adding a 5 second delay. For more information, please see [#106](https://github.com/AgoraCloud/server/issues/106).
- The team discussed whether they should stop developing by the teams demo date (November 29th), as allowed by the professor. Waleed expressed his willingness to continue development till the 8th of December. However, Marc is planning on stopping development by the 29th of December and shifting his focus onto developing AgoraCloud as a business.
- The team discussed the upcoming demo and how it should be structured. The team discussed their availabilities and a day was chosen for preparing for the demo and for rehearsing.
- Marc discussed his progress on implementing audit logs in the UI. Marc has set up all the forms and data models needed and is currently working on displaying the data in a table. Marc is also working on pagination, as there might be thousands of audit log entries stored in the database. For more information, please see [#55](https://github.com/AgoraCloud/ui/issues/55).
- Marc discussed all the work he performed to implement the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) into projects, project lanes and project tasks (please see [#90](https://github.com/AgoraCloud/ui/issues/90)). The team also tested Marcs changes live using Marcs personal AgoraCloud instance. No issues were discovered.
- Marc discussed the remaining work that has to be performed to make sure there are no bugs in the UI. There are 4 remaining (small) bugs that Marc is going to address and fix tomorrow. For more information, please view [#91](https://github.com/AgoraCloud/ui/issues/91).
- Waleed discussed all the work he had to perform to enhance the authentication pages (submitting the forms when the user presses enter). The team tested Waleeds changes on Waleeds personal AgoraCloud instance. No issues were found. For more information, please see [#71](https://github.com/AgoraCloud/ui/issues/71).
- Waleed discussed his progress on the workspace end to end test suites. At the time of writing, Waleed has finished 50% of the test suites and will have the remaining 50% done by tonight. For more information, please view [#89](https://github.com/AgoraCloud/ui/issues/89).
- Said informed the team that any changes (code wise) carried out this week should be limited to areas where strictly needed. This needs to be done to ensure that the `develop` and `main` branches remain stable until the demo this upcoming Monday.
- **SEG4105** - Marc discussed his school principals feedback regarding AgoraCloud's education MVP (minimum viable product). Marc had a meeting with his school principal earlier today to showcase our education product and see if the school is interested in trying the project out with a few students. The principal provided Marc with valuable feedback that we will use to further enhance AgoraCloud education.
- **SEG4105** - Said discussed his progress on the workstations API issue (please see [#3](https://github.com/AgoraCloud/server-edu/issues/3) for more information). Said discussed all the changes he had to make to implement the 2 remaining `PUT` and `DELETE` REST API's that Marc has used to implement the workstations update and delete functionality. Since all the REST API's have been implemented and all the tasks have been completed, the issue was closed.
- **SEG4105** - Marc discussed all the work he had to perform to implement the workstation edit and delete functionality. Marc also demoed the workstation edit and delete functionality from an IT admins and teachers point of view. For more information, please see [#8](https://github.com/AgoraCloud/ui-edu/issues/8).
- **SEG4105** - Waleed discussed all the work he had to perform to implement the workstation proxy page. The workstation proxy page is the `<iframe>` HTML element that proxies a students virtual workstation in any browser and is one of AgoraCloud education's most important features. Waleed demonstrated the newly implemented proxy page from a students point of view. For more information, please see [#5](https://github.com/AgoraCloud/ui-edu/issues/5).
- **SEG4105** - The team discussed what they would like to do this upcoming sprint, as it is only 4 days in length. The team has decided to use the remaining 4 days to test AgoraCloud education and fix any bugs that might arise during testing. The team would like to note that there has been continuous testing at every stage. However, it does not hurt to test all the features together one last time.

## Decisions

- Our demo meeting will be this Wednesday November 24, 2021 at 11:30 AM
- Our next meeting will be on November 29, 2021 at 7:00 PM
- **SEG4105** - The team will meet tomorrow November 23, 2021 at 7:00 PM to test the UI and finalize project deliverable 3

## Action Items

- The team merged Marc's `marc` branch and Waleed's `waleed` branch into the `develop` branch. The `develop` branch was then merged into main. This was performed after the TA's request to make sure that the main branches of all our repositories are up to date.
- **SEG4105** - The team has finished all the remaining issues and will be testing during Sprint 28
- Issues were assigned to sprint 28 for the ui and server teams

## Resources

- [Sprint 28 Kanban board](https://github.com/orgs/AgoraCloud/projects/28)
