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

    MyIP:
        Type: AWS::EC2::EIP
        Properties: 
            Domain: 123.456.789.123
            InstanceId: !Ref MyInstance
```

# Resources

* Represents AWS components to create and configure
* Can reference each other
* Identifiers are : AWS::aws-product-name::data-type-name
* Doc: search for AWS Resource Type Reference
* Cannot create dynamic amount of resource
* Some services are not supported

# Parameters

* Provide inputs to template
* To use a reference to a parameter use
```
!Ref <parameter>
```
* Pseudo parameters for example AWS::AccountId is a parameters existing without declaring it (there are others)

# Mappings

* Are fixed variables in templates
* Usefull to differentiate like environments, regions, AMI types, etc
* Example
```
RegionMap:
    us-east-1:
        "32": "ami-id-1"
        "64": "ami-id-2"
    us-west-2:
        ...
```
* To find in map
```
!FindInMap [MapName, TopLevelKey, SecondLevelKey]
!FindInMap [RegionMap, !Ref "AWS::Region", 32]
```

# Outputs

* Export values to import them in other templates
* Can print in console or cli
* Cannot delete a CloudFormation stack if outputs are reference in another stack
```
Outputs:
    StackSSHSecurityGroup:
        Description: My description
        Value: !Ref MyCompanySSHSG
        Export:
            Name: SSHSecurityGroup
```
To import
```
!ImportValue <Output_Name>
```

# Conditions

* Conditions can reference each others
```
Conditions:
    CreateProdResources: !Equals [ !Ref EnvType, prod ]
```
* Functions
    * And
    * Equals
    * If
    * Not
    * Or
* To use
```
Resources:
    MountPoint:
        Type: "AWS::EC2::VolumeAttachment"
        Condition: CreateProdResources
```