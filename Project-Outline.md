# Description

AgoraCloud is an open source and self hosted cloud coding platform that runs on any Kubernetes cluster.

It allows developers to move their coding workspaces to the cloud, accessible through any browser.

It gives developers the ability to instantly spin up VS Code instances, with the specified amount of resources (cpu and memory).

With AgoraCloud, teams and developers also have the ability to store documentation in the provided wiki and manage tasks.

# Project Type

AgoraCloud is a type 2 project and is aimed towards the open market.

# Team Members and Roles

| Member Name  | Project Manager | Business Analyst | QA Manager | Architect | Build Manager | Lead Developer |
|:-------------|:---------------:|:----------------:|:----------:|:---------:|:-------------:|:--------------:|
| [Said Ghamra](https://github.com/saidghamra) | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| [Waleed Zafar](https://github.com/wzafa074) | | ✔ | ✔ | | | ✔ |
| [Marc Frame](https://github.com/MarcDAFrame) | | ✔ | ✔ | | | ✔ |

# Objectives

## Benefit to Customers

- Allows developers to leverage _virtually_ unlimited resources in the cloud for their development purposes.

## Key Things to Accomplish

- 

## Success Criteria

- 

# Architecture

## High Level Overview

![AgoraCloud Architecture](https://user-images.githubusercontent.com/35788699/104860095-a4cd0c80-58f7-11eb-8b96-78942141a922.png)

As seen above, AgoraCloud will be split into two containers, the server and ui. Both the [server](https://hub.docker.com/r/agoracloud/server) and [ui](https://hub.docker.com/r/agoracloud/ui) containers are dockerized, published to DockerHub and deployed on a Kubernetes cluster through the provided [Helm chart](https://github.com/AgoraCloud/server/tree/main/helm-chart).

The docker containers support multiple architectures (amd64, arm64 and arm/v7), allowing AgoraCloud to run on virtually any Kubernetes cluster.

## Server Architecture

AgoraClouds backend is built using [Nestjs](https://nestjs.com/) (Nodejs framework) and Typescript. It utilizes MongoDB as a datastore. The server will handle tasks such as authentication, authorization, APIs, communication with the Kubernetes API through the [Kubernetes-Client package](https://github.com/kubernetes-client/javascript) and proxying authenticated connections to the code-server containers.

## UI Architecture

AgoraClouds frontend is built using React and Typescript. The react application will be a PWA, giving users the ability to access the AgoraCloud platform like any other desktop app, if they choose to do so.

## UML Class Diagram

![AgoraCloud Class Diagram](https://user-images.githubusercontent.com/35788699/104860779-cda2d100-58fa-11eb-89b0-3f1c0fb2accb.png)

**Note:** The class diagram is not complete and will be updated as needed.

# Anticipated Risks

None.

# Legal and Social Issues

None.

# Initial Plans for First Release, Tool Setup, ...