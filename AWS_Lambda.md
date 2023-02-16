# What is AWS Lambda ?

* Serverless execution of small code (functions)

# Notes

* Serverless: do not manage server, just deploy code
* Serverless in AWS:
    * Lambda
    * DynamoDB
    * Cognito
    * API Gateway
    * S3
    * SNS & SQS
    * Kinesis Data Firehose
    * Aurora serverless
    * Step functions
    * Fargate
* Has to have short executions
* Run on demand
* Automatic scaling
* Pricing
    * Pay per request
    * Compute time (how long it runs)
    * Free tier: 1 000 000 lambda requests and 400 000 Gbs of compute time
* Monitoring with CloudWatch
* Up to 10Gb of RAM per function
* Has to run lambda container image
    * Image must implement lambda runtime API
    * ECS/Fargate is prefered to run other Docker images

## Integration
* Integration with for example
    * API Gateway: create REST api to invoke lambda
    * Kinesis
    * DynamoDB: if something happens, lambda is triggered
    * S3
    * CloudFront: lambda at edge
    * CloudWatch Events/EventBridge
    * CloudWatch logs
    * SNS
    * SQS
    * Cognito

## Languages
* NodeJS
* Python
* Java 8+
* C#
* Golang
* C#/Powershell
* Ruby
* Custom runtime API (like Rust)

## Load Balancing
* With ALB
    * To expose lambda as an HTTP endpoint, can use ALB or API Gateway
    * Lambda must be registered in a target group
    * To invoke, ALB transform HTTP to JSON
    * Multi-header values can be set
        * It is a setting on ALB
        * Exemple: http://example.com?name=foo&name=bar will send { "name": ["foo", "bar"]}

## Synchronous & Asynchronous
* Synchronous invocations
    * When using CLI, SDK, API Gateway, Application load balancer, cloudfront, ...
    * Error must by handled by cliend side (retries, exponential backoff, etc)
* Asynchronous invocation
    * S3, SNS, CloudWatch Events/EventBridge, AWS CodeCommit, CodePipeline,... invoke asynchronously
    * Events are placed in Event Queue and lambda reads queue
    * If error, retries 3 times 1min after and 2min after
    * Can define DLQ (SNS or SQS), lambda sends events to SNS ou SQS

## At Edge
* Deploy lambda with CloudFront CDN
* Can modify response and request
    * Viewer request: request sent to cloud front
    * Origin request: cloud front to origin
    * Origin response: origin to cloud front
    * Viewer response: cloud front to user
* Use cases
    * Website security and privacy
    * Dynamic web application
    * SEO
    * Intelligent route accross origins and data centers
    * Bot mitigation
    * Real time image transformation
    * A/B testing
    * User authentication and authorization
    * User priorization
    * User tracking and analytics

## CloudWatch Events/EventBridge
* Lambda needs role to write to CloudWatch logs
* To integrate, examples
    * A cron (ex: every 1hour perform a task)
    * CodePipeline set EventBridge Rule to launch a task

## S3 Event notification
* S3 can send events to 
    * SNS and fan-out pattern
    * SQS to invoke lambda
    * Directly lambda (asynchronous)

## Lambda Event Source Mapping
