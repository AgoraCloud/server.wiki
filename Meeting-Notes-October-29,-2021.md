## Date

October 29, 2021 at 3:30 PM

## Duration

45 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss the teams progress with the TA (Youssef)

## Discussion Topics

- Said: screen shared links dashboard, github org, AgoraCloud, VSCode proxy
- Youssef:
  - Spent a day setting up the Kubernetes cluster / local development
  - Took him some time to setup Kubernetes, database...
- Youssef thinks the architecture is really good
  - Lots of thought put into it
- Security, likes the access tokens
  - Adding any other security features
  - Encryption
  - Said:
    - Workspace is a logical grouping of all your deployments
    - Workspace creates a Kubernetes namespace
    - Each kubernetes namespace has a network policy to only allow communication within the namespace (and the internet)
    - Two cookies, access token and refresh token
- Testing: didn't see much e2e, unit, stress testing
  - Said:
    - Showed what tests we do have
    - Talked about Waleeds E2E
  - Youssef: add more tests for integration
    - MongoDB integration
- showed our appreciation for taking interest in our project + taking the time to set up our project locally
- Youssef will share his feedback in the teams channel

## Decisions

- N/A

## Action Items

- N/A

## Youssefs Feedback

- User Interface & User Experience Feedback:
  - It's a great UI 9/10: only comment is about the white space and, text, icon size also great choice of color
- Architecture feedback:
  - The Architecture is solid since every part is separated into their module/services and communicated by http requests and putting a cookies in place is awesome. Using MongoDB is a great choice since it's used for dynamic objects
- Security FeedBack and issues:
  - The security level is high using access tokens, proxies and cookies which makes the access to workspaces more secure and not exposed to all networks
- Testing method used & feedback:
  - For the tests is not as much developed as the software itself except the Unit tests are in suffisant amount, but missing some UI testing for the dashboard, Integration with database, may be some stress test, I know that's is handled by kubernetes autoscaler.
- Software Modularity & integration:
  - I'm surprised how well the model the software using interceptors and middleware along with events and decorators. The integration between server ui and mongoDB is great scalling integration where they communicate using rest api request with express.js
- Code Quality & Refactoring feedback:
  - The code quality is nearly to professional level where I did not find any problem connecting the dots thanks for the comments as well as the naming is so and using camelCase when it comes to naming is my preferred part.
- Documentation Feedback:
  - Each repository is documented. Also it was nice having each api endpoint documented but messing the inputs and the output example but still is a great to have the endpoints well documented
- Bugs, performance or other issues:
  - I had a hard time setting up the backend side since I need to create the env config file and due to that I was I create my own local environment and local database and provide the URI to the config file. Which takes me a good amount of day time and It will be nice if you can provide the URIs and Configs in the repo for some cloud environments .
- Recommendations for improvements:
  - Nothing to mention just more tests but great job team
- Collaboration Feedback & issues:
  - Said Ghamra did a great job leading the team and worked hard to maintaining a professional level of code. Marc Frame too was also participating and maintaining a part of the integration and Waleed Zafar mention his tests to be pushed soon
