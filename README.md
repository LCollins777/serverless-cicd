# Serverless CI-CD

This repository provides a skeleton with some files in order for you to get started creating:

- your own CI-CD solution using [GitLab CI/CD](https://docs.gitlab.com/ee/ci/) 
- a Serverless backend for the site you will be deploying using [AWS Lambda](https://aws.amazon.com/lambda/) and [Amazon API Gateway](https://aws.amazon.com/api-gateway/), following a common industry pattern.

On this page you will find:

- [Diagrams](#design) that serve as the main description of what you should be building.
- A series of high-level [tasks](#getting-started) to guide you through the project.
- Some [documentation](#project-files) to help you understand the files in this repo 

## Design

Below, you fill find some diagrams that describe the system you have been asked to build in a bit more detail. 

Even so, you'll find that they leave some questions unanswered: some arrows have been left unlabelled and the inner workings of some of the tools involved are not explained.
The missing bits are for you to research and discover!

### Application diagram

```mermaid
graph LR
    Browser --Request--> Site[Static site hosted on S3]
    Site --Response-->Browser
    Site --Request--> API
    API --Response-->Site
    API[Amazon API Gateway] --Request--> Lambda[AWS Lambda]
    Lambda --Response--> API
```

The diagram shows that the app is composed of:
- a static site hosted on S3 and accessible through the browser,
- and a backend which the site sends requests to.

It also shows that the backend should be powered by AWS Lambda and that the frontend should access AWS Lambda through a service called Amazon API Gateway.

### Deployment process diagram

The next diagram illustrates how the application should be deployed:

- The code for the app should be hosted on GitLab
- GitLab CI/CD should be used to automatically deploy the application code to AWS S3.
  
```mermaid
graph LR
    subgraph Deployment process diagram
        GitLab[GitLab repo]--> CICD[GitLab CI/CD]
        CICD --> S3[AWS S3 Bucket]
    end
```

## Getting Started

As a team, using the diagrams and high-level tasks shared below as a starting point, map out what you understand so far and what open questions you will need to research.

**Keep modifying and expanding the diagrams you've been given with what you find.**
At the end of the week, you can submit them to your coach for feedback.
Your coach may also ask you to discuss your diagrams during group check-ins.

### Tasks

1. [Set up S3](./task_01.md)
3. [Set up a CI-CD pipeline in GitLab](./task_02.md)
4. [Set up the Serverless backend](./task_03.md)
5. [Bonus tasks: Deepen your understanding, consolidate and explore](./task_04.md)
