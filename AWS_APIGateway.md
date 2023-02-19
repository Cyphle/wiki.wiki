# What is API Gateway ?

* Used as proxy to route calls to services like lambda
* Create public REST API

# Notes
* Support WebSocket protocol
* Handle versioning
* Multiple environment (dev, test, ...)
* Security
* Create API keys
* Handle throttling
* Has Swagger/Open API, import to define APIs and export
* Transform and validate requests and responses
* Generate SDK and API specifications
* Cache API responses
* Integration with
    * Lambda
        * Invoke functions
        * Easy way to expose REST API
    * HTTP
        * Expose HTTP endpoints in backend
        * Add rate limiting, caching, authentication, API keys
    * AWS service
        * Expose any AWS API
* Endpoint types
    * Edge optimized (default)
        * Requests are routed through CloudFront edge
        * API Gateway still lives in only one region
    * Regional
        * Can manually combine with CloudFront
    * Private
* User authentication
    * IAM roles: useful for internal applications
    * Cognito
    * Custom IDP
* Can manage custom domain name HTTPS with AWS Certificate Manager (ACM)
    * If using Edge optimized, certificate must be in us-east-1
    * If using regional, certificate must be in API Gateway region
    * Must set CNAME or A-alias record in Route 53

# Deployment stages
* Making changes in API gateway does not mean they're effective
* Need to make a "deployment" to be in effect
* Changes are deployed to "Stages" like dev, test, prod
* Each stage has its own configuration parameters
* Can rollback a deployment in stage
* Can manage versions of API (v1, v2, ...) with stages
* Stage variables
    * Like environment viriables
    * Can be used in
        * Lamda function ARN
        * HTTP endpoint
        * Parameter mapping templates
    * Are passed to the context object of lambda
* Can define
    * Cache
    * Method throttling
    * WAF
    * Certificate
    * CloudWatch logs
    * Access logging
    * X-Ray
* Can do canary

# Canary deployment
* Can enable canary deployments for any stage
* Choose % of traffic
* Matrics & Logs are separate
* Can override stage variables for canary
* Equivalent of blue green deployment

# Integration types and Mappings
* Integration type MOCK
    * Returns a response without sending the request to the backend
    * Mock call
* Integration type HTTP / AWS lambda & services
    * Must configure integratin request & response
    * Setup data mapping using mapping templates for request & response
* Integration type AWS_PROXY
    * Incoming request from client is the input to lambda
    * Function is responsible for logic of request/response
    * No mapping template, headers, query string, parameters are passed as arguments
* Integration type HTTP_PROXY
    * No mapping template
    * HTTP request is passed to backend
* Mapping templates
    * Modify request/response
    * Rename/Modify query string parameters
    * Modify body content
    * Add headers
    * Uses Velocity Template Language (VTL)
    * Filter output results
    * Example: 
        * integrate with SOAP API (transform SOAP to REST)
        * query string parameters mapping

# Swagger & Open API spec
* Common way of defining REST APIs using API definition as code
* Import existing Swagger / Open API 3.0
    * Method
    * Request
    * Integration request
    * Response
    * + AWS extensions for API gateway and setup
* Can export current API as Swagger / Open API
* Swagger can be written in YAML or JSON

# Cache
* Can be encrypted
* Size from 0.5Gb to 237Gb
* Expensive
* Invalidation
    * Flush from UI
    * Clients with header Caache-Control: max-age=0 (with IAM authorization)
