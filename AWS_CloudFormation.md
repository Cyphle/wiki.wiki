# What is CloudFormation ?

* Concurrent à Terraform mais spécifique à AWS
* IaC (Infra as code) pour AWS
* Permet de définir l'infra AWS et sa config à partir de code

# Introduction

* Is a declarative way of outlniing AWS infra for any resources
* Each resources has an identifier to identify its cost
* Can estimate cost using CloudFormation template
* Can automate deletion/creation of templates at given time for example
* Can generate diagram and doc
* Templates are uploaded in S3
* Can't edit a template, have to upoad a new version
* Deploying templates
    * Manuel
        * Edit in CloudFormation designer
        * Use console to input parameters
    * Automated
        * Edit templates in yaml
        * Use CLI to deploy
* Blocks
    * Resources (mandatory)
    * Parameters
    * Mappings
    * Outputs
    * Conditionals
    * Metadata
* Template helpers
    * References
    * Functions

# Example template

## One instance
```
---
Resources:
    MyInstance:
        Type: AWS::EC2::Instance
        Properties:
            AvailabilityZone: us-east-1a
            ImageId: ami-a4c7edb2
            InstanceType: t2.micro
```

# Resources

