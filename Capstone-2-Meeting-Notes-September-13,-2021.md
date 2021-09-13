# Introduction

Hi, I hope everyone is doing well today! We did work through the summer and we were actually able to get a lot of tasks and improvements done. For our progress update today, I'll start with some of the things we were able to accomplish during the summer and then I'll bring us back to present time and talk about what we intend to do this semester.

# Summer 2021 Progress Update

## Server Team

- One of the issues we faced and we talked about during our Capstone 1 presentation was sharing DTO's, validators and transformers between the server and UI. Every time I made a change, the UI team had to manually copy those changes over. To solve this issue, I created a third repository where the @agoracloud/common package is located. The package contains all the DTO's, validators and transformers. It's used by the server currently and will be integrated into the UI shortly. Now, whenever I make a change, the UI team simply has to update the NPM package version and they have the latest changes right away.
- I also created a Kubernetes and Discord devops bot that we now use daily. We have a GitHub CI/CD pipeline that automatically builds Docker container images and pushes those to DockerHub whenever any commits happen to our branches. By listening to the DockerHub webhook notifications, the bot knows when a container containing our latest changes has been built and it will go and update that container in real time in a Kubernetes cluster. And at every step of the way, the bot will also notify us on Discord about what is going on in real-time. To be able to achieve this, I utilized my Raspberry Pi cluster at home and we have 5 AgoraCloud instances running:
  - One for each developer, so that's myself, Marc and Waleed
  - A staging instance
  - A production instance
- For the server, I also went through the entire code base, improved a lot of the code, including adding comments, made a few bug fixes and added a few features.
- I also did a pretty major overhaul when it comes to the deployments backend. Because of the overhaul, we now offer Ubuntu deployment types. When I say Ubuntu deployments, I don't mean a terminal, I mean a full fledged Ubuntu GUI in the browser.
- I created a new logo for AgoraCloud, touched up all the README's and added badges in all our repo's
- We also used a package called Husky to listen to the pre-commit git hook to automatically format and lint our code before they are committed in all repositories

Because of all the changes and features I have implemented over the summer, I'll be greatly decreasing my development velocity this semester when it comes to the server, as I have already done a ton of work during the Summer, as allowed by you Prof, to lighten my course load this semester. I already talked about this with Marc and Waleed and they have absolutely no problem with this whatsoever. That is because nothing changes in terms of my other roles in the team. I will still be managing the project, communicating with the prof and TA, helping the UI team out with the API, any bug fixes in the server and things of that nature. I do plan on adding 2 new features as well.

## UI Team

Now that I went through what I have done, lets switch to what the UI team has done.

- Waleed went through the entire UI codebase and put together a list of suggestions and improvements that the UI team should make to improve the code. Waleed then shared this list with Marc and as a team, we agreed on what is most important to implement and what needs to be done.
- Waleed then went through the entire code base again and implemented those changes and improvements. That includes things like changing the file structure and renaming files based on the file and file naming conventions we decided on
- For Marc, he spent the majority of the Summer working on a React library that abstracts form validation, data models and API calls into a nice and neat interface. This will come in handy for AgoraCloud, because it means much less code duplication and a single source of truth. We will be implementing Marcs library in AgoraCloud in the coming days.

# Capstone 2 - What We Plan to Do in the Next 2/3 Weeks

- Now that I went through what we did during the summer, I'll bring us back to present time.
- We met this past Friday and hashed out all the details, such as our sprint intervals and what changes and features we would like to implement this entire semester.
- The main consensus was, and as the professor indicated, most of our work will be code refactoring and improvements, bug fixing and we do plan on adding a few small features here and there to increase the platforms feature set. For the upcoming 2 to 3 weeks, most of our work is going to be internal improvements in the UI and bringing the UI up to speed with some of the backwards incompatible changes that I had to make over the summer to the server. And of course, like capstone 1 and the summer semester, our meeting notes are available in the server GitHub wiki.

That is pretty much it for our progress update, thank you for listening!

## Date

September 13, 2021 at 11:30 AM
