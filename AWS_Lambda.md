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
* Languages:
    * NodeJS
    * Python
    * Java 8+
    * C#
    * Golang
    * C#/Powershell
    * Ruby
    * Custom runtime API (like Rust)
* Has to run lambda container image
    * Image must implement lambda runtime API
    * ECS/Fargate is prefered to run other Docker images
* Integration with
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
* Lambda needs role to write to CloudWatch logs
* Synchronous invocations
    * When using CLI, SDK, API Gateway, Application load balancer, cloudfront, ...
    * Error must by handled by cliend side (retries, exponential backoff, etc)
* With ALB
    * To expose lambda as an HTTP endpoint, can use ALB or API Gateway
    * Lambda must be registered in a target group
    * To invoke, ALB transform HTTP to JSON
    * Multi-header values can be set
        * It is a setting on ALB
        * Exemple: http://example.com?name=foo&name=bar will send { "name": ["foo", "bar"]}

