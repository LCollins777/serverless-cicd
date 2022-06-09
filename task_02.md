# Set up a CI-CD pipeline in GitLab CI/CD 

## Objectives

Learn:
- To design a CI-CD pipeline
- To build a CI-CD pipeline using GitLab CI/CD
- To interact with AWS using the command line
- How to connect different developer tools to each other in order to automate the software development lifecycle

## Create a diagram of your desired pipeline

Consult your diagrams again and revisit what you have learned so far about CI-CD pipelines and their benefits.

- What checks and actions should your CI-CD pipeline perform?
- When should these checks and actions be run?
- What should happen once the checks pass? What does "deploying the app" mean in the context of this application?

Remember that ultimately, the idea is for the pipeline to only proceed to deploying the code if the checks pass.

```mermaid
graph LR
    subgraph Deployment process diagram
        GitLab[GitLab repo]--> CICD[GitLab CI/CD]
        CICD --> S3[AWS S3 Bucket]
    end
```

If you haven't already, expand the diagram above so that it illustrates in more detail what should happen in the "GitLab CI/CD" step.
This will give you a better idea of what you want to use GitLab CI/CD for and help you research the right things.

> :information_source: The resources shared with you during the [CI-CD workshop](https://gitlab.com/makers-students/devops-course/-/blob/main/workshops/week-2/ci_cd_overview.md) might help with this.

## Set up the pipeline

The next step is figuring out how to configure GitLab to do that!
Do some research and discuss the answers and potential solutions you find with your group.

> :bulb: Here something thing to consider: How will you allow GitLab CI/CD to make changes to your resources on AWS? 

<details>
  <summary><b>Stuck?</b></summary>
  So far you've used the AWS Console (the UI) to interact with S3 and other AWS services.
  That's okay for humans but not really an option for a machine, which is essentially what a CI/CD tool is. 
  Wouldn't it be cool if we could somehow issue commands to interact with S3 instead of having to click around?

  There is such a tool.
  It's called the [AWS Command Line Interface](https://aws.amazon.com/cli/) (CLI).
  To try it out, you can install it on your own machine like this: `brew install awscli`.

  Given the right **credentials**, the AWS CLI allows issuing commands from a terminal to interact with AWS services.
  You'll have to find out how to get a hold of some.
  
  > :warning: Make sure you keep the credentials safe!
  Never share or store them anywhere where someone outside of your team could get a hold of them.
</details>
 
## Check your understanding

### Understanding the CI-CD script

You've written a script that describes your CI-CD pipeline.
Spend some time understanding each line in the file and adding explanatory comments to it.

Here are a few questions to ask yourself and try to answer through a bit of research if need be:

- Where are the jobs you've implemented actually run? Who controls the machines they run on?
- What part of your script ensures that the AWS command line tool will be available to run? How?
- Who decides on the number and names of the stage and jobs in the pipeline?

<details>
<summary><b>Had a go?</b> Check your answers here.</summary>

Below is a `.gitlab-ci.yml` file similar to the one you might have written. The important bits are annotated.
Learn more in the [GitLab CI/CD keyword reference](https://docs.gitlab.com/ee/ci/yaml/).

If you have some questions or uncertainties left after comparing this with what you found in your research, do bring them up to a coach!

```yaml
# Specifies that GitLab should run all of the jobs in this file inside a
# container based on the python:3.9 Docker image. This ensure that our tests
# always run with the version of Python we want to use. 
# If we didn't do that, the jobs would run directly on the GitLab server and
# we can't guarantee that GitLab servers will always have the version of Python
# we need for our project.
image: python:3.9

# List of pipeline stages and their order of execution. The name and number of
# stages are up to us.
stages:          
  - test
  # Jobs in the deploy stage will run if and only if the jobs in the test stage
  # complete successfully.
  - deploy 

# This is a job. Job names are also up to us.
unit-test-job:   
  # This job runs as part of the test stage, so it will run first.
  stage: test 
  # A list of commands we want to run in this job.
  script:
    - echo "Running unit tests..." 
    # Runs the unit test. This is the same command you could use to do so
    # locally.
    - python sample_unit_test.py

deploy-job:      
  # This job runs in the deploy stage.
  stage: deploy 
  # This line overrides the `image` specified on the first line of this file.
  # The deploy-job will run inside a Docker container based on the image given
  # below instead. This image comes with the AWS CLI installed, without which
  # the last line of the script would fail.
  image: registry.gitlab.com/gitlab-org/cloud-deploy/aws-base:latest  
  script:
    - echo "Uploading files to S3"
    # Uses the AWS CLI to copy (cp) all files inside the www/ folder of the repo
    # into the S3 bucket called serverless-cicd.
    - aws s3 cp www/ s3://serverless-cicd --recursive
```

</details>

### How does GitLab CI/CD get access to S3?

Via what mechanism did you give GitLab CI/CD access to make changes to your S3 bucket? 
Why did you need to do so? 

Illustrate the high-level process by which GitLab CI/CD is granted access to S3 on the deployment diagram.
Don't worry about understanding the AWS mechanisms behind this in full detail.
You'll be covering that in a future module!

## Done?

[Go to the next task](task_03.md)