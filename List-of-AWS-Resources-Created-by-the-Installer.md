# List of AWS Resources Created by the Installer
* IAM Roles
* IAM Policies
* S3 Bucket
* RDS
  * MySQL 5.7.X
* Elasticsearch Service
  * Elasticsearch version 5.5
* Batch
  * Compute environments, Job Definitions, and Job Queues
  * AWS Batch dynamically provisions the optimal quantity and type of computing resources (For example, CPU or memory optimized instances) based on the 
    volume and specific resource requirements of the batch jobs submitted. The number of assets monitored will influence the quantity and type of EC2 
    instances created.
* Elastic Container Registry
  * Repositories - for the batch job, API and UI
* Elastic Container Service - AWS Fargate
  * Clusters - for APIs, UI, and Batch
  * Task Definitions - for APIs and UI
* Lambda Functions
  * SubmitBatchJob and SubmitRuleJob
* CloudWatch Rules
