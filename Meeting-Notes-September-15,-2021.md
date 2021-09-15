## Date

September 15, 2021 at 11:30 AM

## Duration

30 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss Waleeds concerns regarding integrating Marcs [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) in AgoraCloud
- Decide, as a team, whether the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) should be used by AgoraCloud, due to time and complexity concerns

## Discussion Topics

- Yesterday, September 14, Waleed shared some concerns regarding integrating the mars-man/models package in AgoraCloud, due to multiple reasons. Primarily, Waleed thought the package was too complex and had a steep learning curve, possibly resulting in Waleed spending extra time learning how the package works. Waleed and Said were also concerned that any changes that might pop up during the integration of the package would block the entire teams work, as the package would be replacing all existing data models and API services, the bread and butter of the UI.
- Marc informed Waleed that he was not as clear as he should have been during his presentation on the 13th of September ([meeting notes](https://github.com/AgoraCloud/server/wiki/Meeting-Notes-September-13,-2021])) and that he made the package seem much more complex than it actually is. Marc mentioned that the package follows the same design and convention currently used by AgoraCloud and that the package would result in removing a lot of duplicated code and would help address technical debt. Marc said he would be better prepared for any presentations next time.
- After listening to both Marc and Waleeds side, Said proposed three decisions that can be taken, as a team, to overcome this issue:
  - **Decision 1:** We would not integrate the package. This means that we would fix any issues in the existing model and API service design. However, it means code duplication and multiple issues will not be addressed. It also means we do not get to reap the benefits of Marcs package.
  - **Decision 2:** Marc takes the time and integrates the package on his own with no help from Waleed. Marc also takes care of addressing any potential issues that might arise while integrating the package and in the future. This means that Marc will do a majority of the teams planned internal improvements, which would mean much less commits from Waleed the first 2-3 weeks and possibly moving forward. We can address the commits issue by discussing this with the professor early on and making sure that the professor knows why Waleed has less commits compared to Marc.
  - **Decision 3:** By tonight or early morning tomorrow, Marc will integrate the package for workspaces and deployments. This will give the team a good indication as to how the package is going to integrate with the rest of the UI, as workspaces and deployments are the core of AgoraCloud. Also, if any issues where to arise integrating the package into AgoraCloud, it would most likely be during the integration of the package with workspaces and deployments. Therefore, Marc integrating the package early will help us predict any possible issues that might happen if we do decide to continue integrating the package for the rest of the UI. It will also give Waleed a concrete example of how the package is used and an idea of the complexity integrating the package for other AgoraCloud resources, such as projects and project boards. Once Marc integrates the packages for workspaces and deployments, Marc will contact Waleed and let him know that he is done. Once Waleed sees the integration, we will reconvene and choose our path forward as a team. This is Saids preferred decision, as it is fair to both Marc and Waleed, addresses both of Marc and Waleeds concerns and makes sure that both Marc and Waleed are happy/satisfied with the outcome. Marc and Waleed also indicated that this is their preferred decision due to the same reasoning.

## Decisions

- We have decided, as a team, to go with decision 3.

## Action Items

- Marc will integrate the [@mars-man/models package](https://www.npmjs.com/package/@mars-man/models) for workspaces and deployments by tonight/early morning tomorrow.
- Marc will notify Waleed when the integration is complete
- Once Waleed has seen the integration, we will reconvene and discuss the decide the direction the team should take moving forward.
