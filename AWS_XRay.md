# What is X-Ray ?

Allows to:
* Troubleshoot application performance and errors
* Distributed tracing of microservices

Un peu un équivalent de Zipkin

# Notes

* Visual analysis of applications
* Analyse performance and bottlenecks
* Analyse dependencies in a microservice
* Request behavior
* Errors and exceptions
* SLA
* Compatibility
    * Lambda
    * Beanstalk
    * ECS
    * ELB
    * API gateway
    * EC2 and on premises
* Provide tracing (aka Zipkin)
* Annotations with traces
* Security
    * IAM for authorization
    * KMS for encryption
* Enable 
    * by import AWS X-Ray SDK in code source
    * Install X-Ray as low level UDP packet interceptor
    * For lambda run x-ray deamon
    * Each application must have IAM rights to write data to x-ray
    * Application sends traces to deamon and deamon sends to x-ray by batch
* Capture
    * HTTP requests
    * Database calls
    * Queue calls (sas)