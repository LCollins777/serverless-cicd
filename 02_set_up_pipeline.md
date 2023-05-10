# Set up a CI-CD pipeline in GitLab

## Objectives

Learn:
- To design a CI-CD pipeline
- To build a CI-CD pipeline using GitLab
- To interact with AWS using the command line
- How to connect different developer tools to each other in order to automate
  the software development lifecycle
- To debug connectivity issues between tools running in the Cloud

## Task: Create a diagram of your desired pipeline

A CI-CD pipeline involves running tests and checks on our codebase, and then if
those tests pass deploying the code to a production cloud environment.

Our application is a static website, so we don't have any unit tests for it.
Instead, we're going to use the Javascript tool `html-validate` to check that
our HTML is valid. If, and only if, these checks pass without any errors, we
want to deploy our application to an S3 bucket.

These sorts of checks are a powerful way to improve quality in the systems in
our care, as they will run automatically and help our teams to catch issues
before they get to production. The app not deploying is a pretty strong
incentive to fix the problem!

Before we get started, take a moment to diagram out in more detail what this
pipeline is going to have to do, and in what order.

Here's a starting point:

```mermaid
graph LR
    subgraph Deployment process diagram
        GitLab[GitLab repo]--> CICD[GitLab CI/CD]
        CICD --> S3[AWS S3 Bucket]
    end
```

Copy out this diagram and add some detail to what GitLab will need to do.

> :information_source: The resources shared with you during the [CI-CD
> workshop](https://gitlab.com/makers-students/devops-course/-/blob/main/workshops/week-2/ci_cd_overview.md)
> might help with this.

## Task: Set up the pipeline

Your task is to set up a CI-CD pipeline in GitLab according to your design.

This will require some research. Nevertheless, I've broken down the key steps
below along with some resources for you to use. You can try to follow the below
closely, or discard it and find your own way.

## Key steps

1. **Set up a new local git repository for your static website project.**
   Copy the files from `template/` to a new directory outside of this one and
   set it up as a local git repository.

2. **Push your local repository to a new GitLab repository.**  

3. **Create a new CI-CD pipeline.**
   You can do this by going to CI/CD in the left-hand menu. Our application uses
   NodeJS to run `html-check`, so scroll down and select that option.

   You will then see a sample pipeline script. Your job is to make it:

   1. Install the NodeJS dependencies with `npm install`
   2. Run the checks with `npm run check`
   3. Deploy the HTML files to S3 if and only if the checks pass

   You're welcome to explore and experiment with this yourself, however I've
   provided a sample script in the [Resources Section](#resources) that you can
   use if you're feeling stretched already.

4. **Try running your pipeline.**  
   Go to CI/CD -> Pipelines to see your pipeline run (or click 'Run pipeline' if
   it isn't). If everything's working right, install the `npm` dependencies
   successfully, and then fail at 'Run HTML Check' with some errors about
   invalid HTML. 
   
   This is good — your check is properly failing and your pipeline is now
   failing.

5. **Fix the HTML.**  
   Fix the HTML, push your changes, and then run the build again. Keep going
   until the 'Run HTML Check' step is green.

   If you'd like to run the checks locally to help you fix them without the full
   cycle, you can install node yourself and then follow the instructions in the
   README.

   Fixing the HTML will take some research, but will teach you a little about
   validation and accessibility too.

   Note that the button won't do anything until later in the challenges.

6. **Add your AWS credentials.**  
   Now that our checks have passed, we see that our deployment is failing. We
   need to add our AWS credentials and the details of our bucket.

   Once more, we should think of the principle of least privilege. We don't want
   to give GitLab a token that will enable it to do anything nefarious on our
   account. If there was a security vulnerability in GitLab, this could be very
   nasty.

   In AWS, go to IAM and create a new User Group. We'll add permissions to this
   group directly by going to Permissions -> Add permissions -> Create inline
   policy.

   You want to design a policy that will allow GitLab permissions to push your
   project to the specific S3 bucket you created earlier. There's a sample
   permissions document in the [Resources](#resources) section if you'd like
   to use it, otherwise you can research and write your own.

   After your User Group is set up, create a new User and add it to the User
   Group you created. Then, open your User and go to Security Credentials ->
   Access Keys -> Create access key -> Other -> Next. Then copy out the Access
   Key ID and the Secret Access Key. **Keep these private, only upload them to
   GitLab, and then delete them from your computer.**

   Add the credentials to GitLab as environment variables (**not in the pipeline
   script** — this is not private enough). You can do this by going to Settings
   -> CI/CD -> Variables. Add the Access Key ID and Secret Access Key as
   variables named `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` respectively.

   After this, add the name of your S3 bucket into the pipeline script too.

7. **Run your build.**  
   After this, your build should pass and you should be able to see the web page
   visible on your S3 bucket.

## Check your work

To check you've got everything working correctly:

1. Make a change to your `index.html`. Perhaps a new picture.
2. Push it to GitLab.
3. Don't manually run your pipeline on GitLab, wait for it to kick in
   automatically.
4. Watch the pipeline go green
5. Load up your website and verify that it has changed.

## Resources

A sample GitLab pipeline config:

```yaml
image: node:latest

variables:
  S3_BUCKET_NAME: YOUR_S3_BUCKET_NAME

stages:
  - test
  - deploy

cache:
  paths:
    - node_modules/ # This caches the dependencies between runs, saving time

checks-job:
  script:
    - npm install
    - npm run check

deploy-job:
  stage: deploy
  environment: production
  image: registry.gitlab.com/gitlab-org/cloud-deploy/aws-base:latest
  script:
    - echo "Deploying application..."
    - aws s3 sync . s3://$S3_BUCKET_NAME/ --exclude "*" --include "*.html" --delete
    - echo "Application successfully deployed."
```

A sample policy for your User Group:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "BucketPolicy0",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObjectAcl",
                "s3:GetObject",
                "s3:ListBucket",
                "s3:DeleteObject",
                "s3:PutObjectAcl"
            ],
            "Resource": [
                "arn:aws:s3:::kaylack-serverless-cicd",
                "arn:aws:s3:::kaylack-serverless-cicd/*"
            ]
        }
    ]
}
```


[Next Challenge](03_set_up_serverless.md)

<!-- BEGIN GENERATED SECTION DO NOT EDIT -->

---

**How was this resource?**  
[😫](https://airtable.com/shrUJ3t7KLMqVRFKR?prefill_Repository=makers-students%2Fserverless-cicd&prefill_File=02_set_up_pipeline.md&prefill_Sentiment=😫) [😕](https://airtable.com/shrUJ3t7KLMqVRFKR?prefill_Repository=makers-students%2Fserverless-cicd&prefill_File=02_set_up_pipeline.md&prefill_Sentiment=😕) [😐](https://airtable.com/shrUJ3t7KLMqVRFKR?prefill_Repository=makers-students%2Fserverless-cicd&prefill_File=02_set_up_pipeline.md&prefill_Sentiment=😐) [🙂](https://airtable.com/shrUJ3t7KLMqVRFKR?prefill_Repository=makers-students%2Fserverless-cicd&prefill_File=02_set_up_pipeline.md&prefill_Sentiment=🙂) [😀](https://airtable.com/shrUJ3t7KLMqVRFKR?prefill_Repository=makers-students%2Fserverless-cicd&prefill_File=02_set_up_pipeline.md&prefill_Sentiment=😀)  
Click an emoji to tell us.

<!-- END GENERATED SECTION DO NOT EDIT -->
