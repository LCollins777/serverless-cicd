# Bonus tasks: Deepen your understanding, consolidate and explore

Here are some pathways you might choose depending on what you want to learn
next, how much challenge you want to take on, and how much structure or freedom
you would like. Go back to this week's learning objectives or ask a coach if
you'd like some advice with choosing one.

Feel free to tackle them in any order you like — you almost certainly won't
complete them all.

- **[Monitoring and debugging Lambda
  functions](#monitoring-and-debugging-lambda-functions)**  
  To learn how to get visibility in a Serverless environment.
- **[Deploy the Lambda function
  automatically](#deploy-the-lambda-function-automatically)**  
  To learn more about using the AWS CLI and working with GitLab CI-CD.
- **[Use separate pipelines for testing and
  deployment](#use-separate-pipelines-for-testing-and-deployment)**  
  To develop your understanding of CI-CD best practices.
- **[Feature testing](#feature-testing)**  
  To develop you understanding of the advantages and disadvantages of a
  Serverless architecture and practise building a more complex CI-CD pipelines.
  

## Monitoring and debugging Lambda functions

Find out how to monitor and view logs for your Serverless backend in [AWS
CloudWatch](https://aws.amazon.com/cloudwatch/).

You may want to deliberately add some logging to the Lambda function code or
introduce bugs that will cause the code to throw errors - are you able to find
evidence of that in the logs?

## Deploy the Lambda function automatically

Find a way to automatically deploy changes to the Lambda function code instead
of manually pasting them into the AWS Console. 

## Use separate pipelines for testing and deployment

At the moment, the CI-CD pipeline immediately deploys whenever tests pass. This
might not always be appropriate or safe for all projects (why not?).

Find a way to *decouple* testing from deployment.

## Feature testing

At the moment, the website has no feature tests that make sure that the backend
and frontend work well together. Research and build a way to automatically run
feature tests against your Serverless app before deploying it to production.

## Done?

In this project, you've discovered how to use some of the fundamental building
blocks of AWS: EC2 instances and S3 buckets. You're likely to see these two AWS
services crop up in many a project, both in the course and in your future
workplace.

You've also learned to use and configure GitLab, a very popular and powerful
automation tool. You've used it to build your own continuous integration and
deployment pipeline, an integral part of any modern software development
process.

Finally, you discovered how to use AWS Lambda to quickly spin up a backend for
an app *without* having to set up or pay for any long-running servers. Many
companies have embraced Serverless for this reason.

Well done — hopefully, you enjoyed it!


<!-- BEGIN GENERATED SECTION DO NOT EDIT -->

---

**How was this resource?**  
[😫](https://airtable.com/shrUJ3t7KLMqVRFKR?prefill_Repository=makers-students%2Fserverless-cicd&prefill_File=04_bonus.md&prefill_Sentiment=😫) [😕](https://airtable.com/shrUJ3t7KLMqVRFKR?prefill_Repository=makers-students%2Fserverless-cicd&prefill_File=04_bonus.md&prefill_Sentiment=😕) [😐](https://airtable.com/shrUJ3t7KLMqVRFKR?prefill_Repository=makers-students%2Fserverless-cicd&prefill_File=04_bonus.md&prefill_Sentiment=😐) [🙂](https://airtable.com/shrUJ3t7KLMqVRFKR?prefill_Repository=makers-students%2Fserverless-cicd&prefill_File=04_bonus.md&prefill_Sentiment=🙂) [😀](https://airtable.com/shrUJ3t7KLMqVRFKR?prefill_Repository=makers-students%2Fserverless-cicd&prefill_File=04_bonus.md&prefill_Sentiment=😀)  
Click an emoji to tell us.

<!-- END GENERATED SECTION DO NOT EDIT -->
