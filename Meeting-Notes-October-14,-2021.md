**Note:** This meeting notes page is dedicated to SEG4105, specifically the SEG4105 project deliverable 2. This meeting notes page is NOT related to SEG4911.

## Date

October 14, 2021 at 7:00 PM

## Duration

55 minutes

## Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Said Ghamra  |     ✔      |
| Waleed Zafar |     ✔      |
| Marc Frame   |     ✔      |

## Goals

- Discuss the SEG4105 individual pitches
- Choose the SEG4105 winning pitch and make any necessary update(s)

## Discussion Topics

We started off with discussing each persons pitch. Below, you will find the betting questions and their respective answers, formulated as a team, for each pitch.

### Said Ghamra's Pitch

To view Said's pitch, please click [here](https://github.com/AgoraCloud/SEG4105_documentation/blob/main/Project%20Deliverables/Project%20Deliverable%201/Said%20Ghamra%20300008217.md).

#### Does the problem matter?

We believe the services idea (offering hosted development databases, Docker and Elastic Search) is a unique and differentiating feature that our platform can offer to set us apart from other cloud development platforms.

#### Is the appetite right?

We believe that this feature will take a lot of time to implement and perfect. Since most of this feature involves backend work, the front end team will have to wait a few weeks for Said to implement the services feature to start their work on the React application.

#### Is the solution attractive?

Given the appetite, which is 6 weeks, the solution presented is ideal, as it allows Said to reuse existing code pertaining to deployments on the backend for the services feature.

#### Is this the right time?

We have been developing AgoraCloud for 6 months, with our main focus being on the two deployment types, Ubuntu and VSCode. While the services feature is essential for our success in the long term, we believe that we should focus our efforts on perfecting deployments, as there is still a lot of work to be done and a lot of bugs to be ironed out before we move on to services.

#### Are the right people available?

Yes. Said has extensive knowledge of how Kubernetes works and how it can be used to spin up containers. Said can leverage his existing knowledge, shaped by working on the deployments feature, and apply it for developing services. Marc and Waleed also have extensive React experience as they have single handedly built the AgoraCloud React app and can quickly develop the services feature in the front end, given that the backend work is completed.

### Waleed Zafar's Pitch

To view Waleed's pitch, please click [here](https://github.com/AgoraCloud/SEG4105_documentation/blob/main/Project%20Deliverables/Project%20Deliverable%201/Waleed%20Zafar%20300007069.md).

#### Does the problem matter?

While not having to scroll through the deployments, projects and wiki pages to look for specific resources would be nice, we believe that this feature is "nice to have" but it is not essential for AgoraCloud currently.

#### Is the appetite right?

Given that we are expected to spend 2 hours per person every week for 6 weeks, we believe that this feature can not be feasibly finished in 6 weeks. Since none of our team members have any experience developing and shaping searching features, especially using Elastic Search, 6 weeks would be too ambitious for this pitch.

#### Is the solution attractive?

Since the appetite of this pitch is 6 weeks, we believe that an alternative to Elastic Search could be used that would speed up development time, decrease the learning curve and make this feature viable in 6 weeks.

#### Is this the right time?

Since our current focus is improving our existing features, such as deployments, and squashing existing bugs, this feature should not be implemented in the immediate future and should be parked for implementation later.

#### Are the right people available?

No, the right people are not available as none of the existing AgoraCloud team members have any experience implementing a search feature or using Elastic Search.

### Marc Frame's Pitch

To view Marc's pitch, please click [here](https://github.com/AgoraCloud/SEG4105_documentation/blob/main/Project%20Deliverables/Project%20Deliverable%201/Marc%20Frame%20300022543.md).

#### Does the problem matter?

Since this feature aims to reuse much of AgoraClouds infrastructure and code to deliver fast and responsive virtual desktops on older hardware in underfunded school districts, this problem really matters.

#### Is the appetite right?

Since this pitch reuses most of AgoraClouds existing infrastructure and code, we believe that 6 weeks is enough to implement this feature.

#### Is the solution attractive?

Since the solution presented in the pitch makes use of existing features and code, this solution is really efficient, as the team only needs to create a wrapper API and a simple and minimalist user interface. This amount of work is feasible, given that every team member is expected to spend 2 hours every week for 6 weeks.

#### Is this the right time?

Since this pitch aims to help students in underfunded school districts (such as middle schools and high schools), working on this feature will improve the teams morale. Also, the team has been working on the same set of features for a few months now and changing our focus to something new and exciting will motivate us and push us to do better.

#### Are the right people available?

Yes. Since Said, Marc and Waleed now have extensive experience building cloud development environments and web applications thanks to AgoraCloud, they can use their existing knowledge to bring this feature to life.

## Decisions

- After evaluating all the pitches, we have decided, as a team, to go forward and kick off the work on Marc's pitch.

## Action Items

In this section, you will find all the updates we have performed on Marc Frame's pitch, the winning pitch.

- In the pitch, under the front end solution section, Marc expressed that in the future, AgoraCloud could build a custom lightweight linux distribution and the possibility of setting Chromebooks to kiosk mode as part of the AgoraCloud solution. While this would be nice to have, we have marked these potential features as no go's, since they are not a priority at this point.
- In the pitch, under the backend solution section, we have added a small paragraph indicating that IT teams, teachers and schools should have the privilege of turning workstations on and off at any point in time. This feature will be accomplished by two new API endpoints, which have been added to the table containing all the REST API endpoints under the backend solutions section.
- In the pitch, under the backend solution section, we have added a small paragraph indicating that IT teams and teachers of schools can crete workstations that are always on or workstations that are available on demand (these workstations are turned off after 15 minutes of inactivity to save on cloud hosting costs).
- In the pitch, under the rabbit holes section, Marc indicated that the waiting time for on demand deployments could be an issue, as students might wait up to 60 seconds for a workstation to turn on. We modified this rabbit hole to make it clear that this issue would take a lot of time to address by the backend team and will not be investigated.
