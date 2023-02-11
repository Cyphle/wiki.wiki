# What is SQS ?

Pour Simple Queuing Service

# Notes

* Multiple producers can send messages to the same SQS queue
* Consumer poll messages, read it and delete the message
* Multiple consumer can be linked to same queue but as message is deleted when a message is read, not for different services
* Fully managed service