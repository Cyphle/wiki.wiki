# What is SQS ?

Pour Simple Queuing Service

# Notes

* Multiple producers can send messages to the same SQS queue
* Consumer poll messages, read it and delete the message (EC2, servers, lambda, ...)
* Multiple consumer can be linked to same queue but as message is deleted when a message is read, not for different services
* Fully managed service
* No limit on throughput and number of messages
* Default retention is 4 days and maximum is 14 days
* Low latency (<10ms)
* Max size of message 256kb
* SQS is at least once delivery
* Best effort of order or use FIFO type queue
* Batch size is max at 10 messages
* Metric available : queue length. Can be sent to cloudwatch
* Security
    * In flight with https
    * At rest with KMS
    * Client side if client perform encryption/decryption
    * Access controls: IAM policies
    * SQS Access Policies (similar to S3 policies)
        * Useful for cross account access
        * Useful for allowing other services (SNS, S3, ...) to write

# Access policy

* For EC2 instance to poll account, need an access policy attached to SQS Queue that allows the instance
* For S3 to publish event notification to SQS, need to attach policy to SQS to allow S3 to write (need that owner of bucket is the one to push)