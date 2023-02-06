# What is CI/CD ?

CI : Continuous integration. Integration continue du code dans le main code through phases like testing
CD : Continuous deploymet

# CodePipeline

* Automating our pipeline from code to Beanstalk
* Visual tool to orchestrate CICD
* Example phases:
    * Source
    * Build
    * Test
    * Deploy
* Each pipeline stage create artifacts stored in S3
* Can use CloudWatch Events and EventBridge to see what is happening
* CloudTrail can be used to audit AWS API calls
* Requires an IAM role to do things
* Build phase can be delegated to Jenkins or to CodeBuild
* Action groups are actions that are launched in a stage. go with stages (manual approval, or other event)

# CodeBuild

* Building and testing code (aka Jenkins)
* Source can be CodeCommit, S3, Github, BitBucket
* Build instructions in file buildspec.yml. File must be at the root of project
* Output logs can be in S3 & cloudwatch
* Build projects can be defined in CodePipeline or CodeBuild.
* Java, ruby, etc and can be extended with docker images
* Build in container and can use custom image (it uses containers in background to run)
* buildspec.yml
    * can define env variables from plaintext, SSM, AWS secret manager
    * phases: install, pre_build, build, post_build
    * artifacts : what to upload to S3 (ecnrypted with KMS)
    * cache: files to cache to speedup next builds
* Can run CodeBuild in local on desktop, need CodeBuild Agent
* Can be launched in VPC. By default containers are launched outside VPC
    * Specify VPC ID, subnet IDs, security group IDs
    * Then can use resources in VPC (RDS, ElastiCache, EC2, ALB, ...)
    * Use case in VPC are integration tests, data query, internal load balancer, ...
* In buildspec.yml can use linux commands

# CodeDeploy

* Deploying to EC2 (not Beanstalk)

# CodeStar

* Manage software development activities

# CodeArtifact

* To store librairies

# CodeGuru

* Automated code reviews