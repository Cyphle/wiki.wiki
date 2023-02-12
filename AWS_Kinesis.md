# What is Kinesis ?

* Make it easy to collect, process and analyze streaming data in real-time
* For logs, metrics, clickstream, iot telemetry data
* Products
    * Kinesis Data Streams: capture, process and store data streams
    * Kinesis Data Firehose: load data streams into AWS data stores (in AWS and outside AWS)
    * Kinesis Data Analytics: analyze data stream with SQL or Apache Flink
    * Kinesis Video Streams: capture, process and store video streams

# Kinesis Data Streams

* To stream big data in system
* Works with shards (must be provisioned ahead of time): data split into shards
    * It is stream capacity and consumption capacity
* Producers
    * Types
        * Application
        * Client
        * SDK, KPL (Kinesis Producer Library)
        * Kinesis Agent
    * Produced records with partition key and data blob
    * Throughput: 1MB/s or 1000msg/s per shard
* Consumers
    * Types
        * Apps (KCL (Kinesis Consumer Library), SDK)
        * Lambda
        * Kinesis Data Firehose
        * Kinesis Data Analytics
    * Receive partition key, sequence number, data blob
    * Throughput: 2MB/s per shard for all consumers or 2MB/s per shard per consumer with enhanced version
* Retention is between 1 day to 365 days
* Ability to replay data
* Once data is inserted, can't be deleted
* Data that go to same shard are ordered
* Capacity mode
    * Provisioned mode: 
        * choose number of shards
        * pay per shard per hour
    * On-demand mode: 
        * manage capacity. Default 4MB/s or 4000 records/s
        * Scale based on observed throughput peak during last 30 days
        * Pay per stream per hour & data in/out per GB

## Security

* Control access with IAM policies
* Encryption with HTTPS and KMS
* Can implement client side
* VPC endpoints are available to access within a VPC
* Monitor API calls with CloudTrail