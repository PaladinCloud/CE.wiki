<!-- a normal html comment -->

<details>
  <summary>Analytics</summary>

1. [**Assign EMR standard region**](#assign-resource-standard-region)
1. [**Assign OpenSearch standard region**](#assign-resource-standard-region)
1. [**Deny public access to OpenSearch**](#deny-public-access-to-opensearch)
1. [**Encrypt OpenSearch Data at Rest**](#encrypt-opensearch-data-at-rest)
1. [**Encrypt OpenSearch Data in Transit**](#encrypt-opensearch-data-in-transit)
1. [**Encrypt EMR data**](#ncrypt-emr-data)
1. [**Use CMK to encrypt OpenSearch data at rest**](#Use-customer-managed-key-to-encrypt-opensearch-data-at-rest)

</details>
<details>
  <summary>Compute</summary>

1. [**Assign Standard Region to EC2 Instance**](#assign-resource-standard-region)
1. [**Assign Lambda Instance standard region**](#assign-resource-standard-region)
1. [**Deny Public Access to Ports on EC2 Instances**](#deny-public-access-to-ports-on-EC2-instances)
1. [**Deny EC2 public access on HTTP port 80**](#deny-ec2-public-access-on-http-port-80)
1. [**Deny EC2 public access on MySQL port 3306**](#deny-ec2-public-access-on-mysql-port-3306)
1. [**Deny EC2 public access on NETBIOS port 138**](#deny-ec2-public-access-on-port-138)
1. [**Deny EC2 public access on port 8080**](#deny-ec2-public-access-on-port-8080)
1. [**Deny EC2 public access on PostgreSQL port 5432**](#deny-ec2-public-access-on-postgresql-port-5432)
1. [**Deny EC2 public access on RDP port 3389**](#deny-ec2-public-access-on-rdp-port-3389)
1. [**Deny EC2 public access on SQL port 1434**](#deny-ec2-public-access-on-sql-port-1434)
1. [**Deny EC2 public access on SSH port 22**](#deny-ec2-public-access-on-ssh-port-22)
1. [**Deny Lambda functions Administrative Privilege**](#deny-lambda-functions-administrative-privilege)
1. [**Underutilized EC2**](#underutilized-ec2)
1. [**Unused EC2**](#unused-asset)
1. [**Remove unused Amazon Machine Images**](#remove-unused-amazon-machine-images)
1. [**Update Amazon EC2 instances generation**](#update-amazon-ec2-instances-generation)
</details>
</details>
<details>
  <summary>Containers</summary>

1. [**Enable Envelope Encryption for EKS Secrets**](#enable-envelope-encryption-for-eks-secrets)
1. [**Disable public access to EKS Cluster endpoint**](#disable-public-access-to-eks-cluster-endpoint)
1. [**Enable encryption for EKS Kubernetes Secrets using envelope encryption**](#enable-encryption-for-eks-kubernetes-secrets-using-envelope-encryption)
1. [**Enable control plane logs for EKS**](#enable-control-plane-logs-for-eks)
1. [**Update EKS cluster version to the latest**](#update-eks-cluster-version-to-the-latest)
1. [**Disable all inbound traffic to EKS Cluster other than TCP port 443**](#disable-all-inbound-traffic-to-eks-Cluster-other-than-tcp-port-443)

</details>
<details>
  <summary>Cryptography and PKI</summary>

1. [**Assign KMS Standard Region**](#assign-resource-standard-region)
1. [**Delete Expired ACM Certificates**](#delete-expired-acm-certificates)

</details>
<details>
  <summary>Database</summary>

1. [**Assign DynamoDB standard region**](#assign-resource-standard-region)
1. [**Assign RDS Snapshot standard region**](#assign-resource-standard-region)
1. [**Assign RDS Database standard region**](#assign-resource-standard-region)
1. [**Assign RedShift standard region**](#assign-resource-standard-region)
1. [**Deny Public Access to RDS Database**](#deny-public-access-to-rds-database)
1. [**Deny Public Access to RDS Snapshots**](#deny-public-access-to-rds-snapshots)
1. [**Deny Public Access to Redshift**](#deny-public-access-to-redshift)
1. [**Encrypt DocumentDB**](#encrypt-documentdb)
1. [**Encrypt DynamoDB Accelerator(DAX) Cluster**](#encrypt-dynamodb-acceleratordax-cluster)
1. [**Encrypt ElastiCache for Redis Data**](#encrypt-elastiCache-for-redis-data)
1. [**Encrypt RDS Snapshot**](#encrypt-rds-snapshot)
1. [**Delete AWS RDS DB Instances Running in Idle Mode**](#delete-aws-rds-db-instances-running-in-idle-mode)
1. [**Underutilized Redshift Cluster**](#underutilized-redshift-cluster)
1. [**Enable RDS Auto Minor Version Upgrade**](#enable-rds-auto-minor-version-upgrade)

</details>
<details>
  <summary>Front-End Web & Mobile</summary>

1. [**Assign Standard Region to SNS Topic**](#assign-standard-region-to-sns-topic)

</details>
<details>
  <summary>Machine Learning</summary>

1. [**Encrypt Comprehend Analysis Results**](#encrypt-comprehend-analysis-results)

</details>
<details>
  <summary>Management and Governance</summary>

1. [**Enable CloudTrail Global Services**](#enable-cloudtrail-global-services)
1. [**Enable CloudTrail Multi Region**](#enable-cloudtrail-multi-region-support)
1. [**Enable Validation for CloudTrail Log File**](#enable-validation-for-cloudtrail-log-file)
1. [**Encrypt CloudTrail to use KMS CMKs**](#encrypt-cloudtrail-to-use-kms-cmks)

</details>
<details>
  <summary>Migration & Transfer</summary>

1. [**Deny public access to DMS**](#deny-public-access-to-dms)

</details>
<details>
  <summary>Networking & Content Delivery</summary>

1. [**Enable ELB Access Logs**](#enable-elb-access-logs)
1. [**Enable CloudFront Access Logs**](#enable-cloudFront-access-logs)
1. [**Assign API standard region**](#assign-resource-standard-region)
1. [**Assign ELB standard region**](#assign-resource-standard-region)
1. [**Assign ASG standard region**](#assign-resource-standard-region)
1. [**Assign ElasticIP standard region**](#assign-resource-standard-region)
1. [**Assign Standard Region to Elastic Network Interfaces (ENI) Resource**](#assign-resource-standard-region)
1. [**Assign LaunchConfig standard region**](#assign-resource-standard-region)
1. [**Assign SecurityGroup standard region**](#assign-resource-standard-region)
1. [**Assign Subnet standard region**](#assign-resource-standard-region)
1. [**Assign VPC to standard region**](#assign-resource-standard-region)
1. [**Deny public access to ELB**](#deny-public-access-to-elb)
1. [**Enable Secure Listener**](#enable-secure-listener)
1. [**Enable VPC flow Logs**](#enable-vpc-flow-logs)
1. [**Protect public API with key source**](#protect-public-api-with-key-source)
1. [**Clean up Unused ELB**](#clean-up-unused-elb)
1. [**Unused ElasticIP**](#unused-elasticip)
1. [**Restrict Inbound Traffic on Remote Server Administration Port 22**](#restrict-inbound-traffic-on-remote-server-administration-port-22)
1. [**Restrict Inbound Traffic on Remote Server Administration Port 3389**](#restrict-inbound-traffic-on-remote-server-administration-port-3389)
1. [**Renew Expired domain names registered with AWS Route 53**](#renew-expired-domain-names-registered-with-aws-route-53)
1. [**Enable Privacy protection for domain names registered with AWS Route 53**](#enable-privacy-protection-for-domain-names-registered-with-aws-route-53)
1. [**Enable Auto renew for domain names registered with AWS Route 53**](#enable-auto-renew-for-domain-names-registered-with-aws-route-53)
1. [**Enable Transfer lock for domain names registered with AWS Route 53**](#enable-transfer-lock-for-domain-names-registered-with-aws-route-53)
1. [**Restore Expired domain names registered with AWS Route 53 within Validity period**](#restore-expired-domain-names-registered-with-aws-route-53-within-validity-period)
1. [**Use Route 53 service as DNS service for the registered domains**](#use-route-53-service-as-dns-service-for-the-registered-domains)
1. [**Implement sender policy framework for AWS route 53 hosted zones**](#implement-sender-policy-framework-for-aws-route-53-hosted-zones)
1. [**Delete DNS Entry that points to missing EIP**](#delete-dns-entry-that-points-to-missing-eip)
1. [**Enable DNSSEC signing for AWS Route 53 hosted zones**](#enable-dnssec-signing-for-aws-route-53-hosted-zones)
1. [**Enable Query Logging for AWS Route 53 hosted zones**](#enable-query-logging-for-aws-route-53-hosted-zones)
</details>
<details>
  <summary>Security, Identity, and Compliance</summary>

1. [**Enable IAM password policy**](#enable-iam-password-policy)
1. [**Enable MFA for Root User**](#enable-mfa-for-root-user)
1. [**Set the Rotation Period of IAM Access Keys to 90 Days**](#set-the-rotation-period-of-iam-access-keys-to-90-days)
1. [**Deny customer managed policy with full administrative privileges**](#deny-customer-managed-policy-with-full-administrative-privileges)
1. [**Detach any Customer Managed Policies with Full Access from the IAM Role**](#detach-any-customer-managed-policies-with-full-access-from-iam-role)
1. [**Detach any Customer Managed Policy with Full Access from IAM User**](#detach-any-customer-managed-policies-with-full-access-from-iam-user)
1. [**Configure Dedicated IAM Role for AWS Support Access**](#configure-dedicated-iam-role-for-aws-support-access)
1. [**Enable Hardware MFA for Root Account**](#enable-hardware-mfa-for-root-account)
1. [**Use Single Access Key for IAM User**](#use-single-access-key-for-iam-user)
1. [**Delete Expired IAM Certificates**](#Delete-expired-iam-certificates)
1. [**Only use IAM groups to assign User Permissions**](#only-use-iam-groups-to-assign-user-permissions)
1. [**Remove Root User Account Access Key**](#remove-root-user-account-access-key)
1. [**Configure Log Metric Filter and Alarm for Unauthorized API Calls**](#configure-log-metric-filter-and-alarm-for-unauthorized-api-calls)
1. [**Configure Log Metric Filter and Alarm for Changes to Network Gateways**](#configure-log-metric-filter-and-alarm-for-management-console-sign-in-without-mfa)
1. [**Configure Log Metric Filter and Alarm for Root Account Usage**](#configure-log-metric-filter-and-alarm-for-root-account-usage)
1. [**Configure Log Metric Filter and Alarm for IAM Policy Changes**](#configure-log-metric-filter-and-alarm-for-iam-policy-changes)
1. [**Configure Log Metric Filter and Alarm for CloudTrail Configuration Changes**](#configure-log-metric-filter-and-alarm-for-cloudtrail-configuration-changes)
1. [**Configure Log Metric Filter and Alarm for AWS Management Console Authentication Failures**](#configure-log-metric-filter-and-alarm-for-aws-management-console-authentication-failures)
1. [**Configure log metric filter and alarm for disabling or scheduled deletion of customer created CMKs**](#configure-log-metric-filter-and-alarm-for-disabling-or-scheduled-deletion-of-customer-created-cmks)
1. [**Configure log metric filter and alarm for S3 bucket policy changes**](#configure-log-metric-filter-and-alarm-for-s3-bucket-policy-changes)
1. [**Configure Log Metric Filter and Alarm for AWS Config Configuration Changes**](#configure-log-metric-filter-and-alarm-for-aws-config-configuration-changes)
1. [**Configure Log Metric Filter and Alarm for Security Group Changes**](#configure-log-metric-filter-and-alarm-for-security-group-changes)
1. [**Configure Log Metric Filter and Alarm for NACL Changes**](#configure-log-metric-filter-and-alarm-for-nacl-changes)
1. [**Configure Log Metric Filter and Alarm for Changes to Network Gateways**](#configure-log-metric-filter-and-alarm-for-changes-to-network-gateways)
1. [**Configure Log Metric Filter and Alarm for Route Table Changes**](#configure-log-metric-filter-and-alarm-for-route-table-changes)
1. [**Configure Log Metric Filter and Alarm for VPC Changes**](#configure-log-metric-filter-and-alarm-for-vpc-changes)
1. [**Configure Log Metric Filter and Alarm for AWS Organizations Changes**](#configure-log-metric-filter-and-alarm-for-aws-organizations-changes)
1. [**Enable AWS Security hub**](#enable-aws-security-hub)
1. [**Enable Automatic Rotation for Customer Master Keys**](#enable-automatic-rotation-for-customer-master-keys)
1. [**Check root user account is being used recently**](#check-root-user-account-is-being-used-recently)
1. [**Check Keys that were created at the same time as the initial user setup and have a console password**](#check-Keys-that-were-created-at-the-same-time-as-the-initial-user-setup-and-have-a-console-password)

</details>
<details>
  <summary>Storage</summary>

1. [**Assign Standard Region to EBS Volume**](#assign-resource-standard-region)
1. [**Assign EFS Standard Region**](#assign-resource-standard-region)
1. [**Assign S3 Standard Region**](#assign-resource-standard-region)
1. [**Deny Public Access to EBS Snapshots**](#deny-public-access-to-ebs-snapshots)
1. [**Encrypt EBS Volume**](#encrypt-ebs-volume)
1. [**Encrypt EFS**](#encrypt-efs)
1. [**Check for Underutilized Amazon EBS Volumes**](#check-for-underutilized-amazon-ebs-volumes)
1. [**Unused EBS Volumes**](#delete-unused-ebs-volumes)
1. [**Use CMK to encrypt EFS**](#Use-customer-managed-key-to-encrypt-efs)
1. [**Encrypt S3 Buckets at Rest**](#encrypt-s3-buckets-at-rest)
1. [**Deny HTTP Requests to S3 Bucket**](#deny-http-requests-to-s3-bucket)
1. [**Enable MFA Delete on S3 Bucket**](#enable-mfa-delete-on-s3-bucket)
1. [**Enable S3 bucket object level read operation logging**](#enable-s3-bucket-object-level-read-operation-logging)
1. [**Enable S3 bucket object level write operation logging**](#enable-s3-bucket-object-level-write-operation-logging)
</details>
<details>
  <summary>Tagging</summary>

1. [**Assign Mandatory Tags to Auto-Scaling Groups**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Cloud Formation Stacks**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to CloudFront**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to DynamoDB**](#assign-mandatory-tags) 
1. [**Assign Mandatory Tags to Tag EBS snapshots**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to EBS Volumes**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to EC2 Instance**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to AWS Elastic File System**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Elasticache**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Application ELB**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to AWS Elastic MapReduce**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to AWS Key Management Services**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Lambda Functions**](#assign-mandatory-tags)
1. [**Assign OpenSearch mandatory tags**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to RDS Database**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Redshift**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to S3**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to the Network Security Group**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to SQL Database**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to SQL Server**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Subnets**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to VPC**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to VPNGateway**](#assign-mandatory-tags)
</details>

## Enable MFA for Root User
**Risk: Critical**

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
The 'root' user account is the most privileged user in an AWS account. Multi-factor Authentication (MFA) adds an extra layer of protection on top of a username and password. 

**Resolution**<br/>
[Enable the MFA for 'root' account user](https://docs.aws.amazon.com/accounts/latest/reference/root-user-mfa.html)


## Encrypt EBS Volume
**Risk: Critical**

**Target:** [Elastic Block Storage](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volumes.html)<br/>

**Description**<br/>
Elastic Compute Cloud (EC2) supports encryption at rest when using the Elastic Block Store (EBS) service. While disabled by default, forcing encryption at EBS volume creation is supported.  

**Resolution**<br/>
[Enable EBS Encryption](https://docs.aws.amazon.com/cli/latest/reference/ec2/enable-ebs-encryption-by-default.html)

## Encrypt EFS
**Risk: Critical**

**Target:** [Elastic File System](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEFS.html)<br/>

**Description**<br/>
Amazon EFS supports two forms of encryption for file systems, encryption of data in transit and encryption at rest. You can enable encryption of data at rest when creating an Amazon EFS file system. You can enable encryption of data in transit when you mount the file system.

**Resolution**<br/>
[Encrypt EFS data at rest](https://docs.aws.amazon.com/efs/latest/ug/encryption-at-rest.html)
[Encrypt EFS data in transit](https://docs.aws.amazon.com/efs/latest/ug/encryption-in-transit.html)


## Enable CloudTrail Multi Region Support
**Risk:** Medium

**Description**<br/>
AWS CloudTrail is an AWS service that helps you enable governance, compliance, and operational and risk auditing of your AWS account. Actions taken by a user, role, or an AWS service are recorded as events in CloudTrail. Events include actions taken in the AWS Management Console, AWS Command Line Interface, and AWS SDKs and APIs.

**Resolution**<br/>
Set ```IsMultiRegionTrail:true``` in [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html) configuration


## Enable Validation for CloudTrail Log file
**Risk:** Medium

**Description**<br/>
Enabling validation for CloudTrail log file can be used to determine whether a log file was changed, deleted, or unchanged after CloudTrail delivered the log.

**Resolution**<br/>
Set ```logfilevalidationenabled:true``` in [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-enabling.html) configuration


## Encrypt CloudTrail to use KMS CMKs
**Risk:** Medium

**Description**<br/>
Configuring CloudTrail to use SSE-KMS provides additional confidentiality controls on log data

**Resolution**<br/>
[Configure CloudTrail to use SSE KMS](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/encrypting-cloudtrail-log-files-with-aws-kms.html)


## Enable CloudTrail Global Services
**Risk:** High

**Description**<br/>
AWS CloudTrail is an AWS service that helps you enable governance, compliance, and operational and risk auditing of your AWS account. Actions taken by a user, role, or an AWS service are recorded as events in CloudTrail. Events include actions taken in the AWS Management Console, AWS Command Line Interface, and AWS SDKs and APIs.

**Resolution**<br/>
Set ```IncludeGlobalServiceEvents:true``` in [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html) configuration


## Deny Security Group public access to SSH port 22
**Risk: Critical**

**Target:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as SSH to port 22.

**Resolution**<br/>
[Update Security Group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Security Group public access to RDP port 3389
**Risk: Critical**

**Target:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as RDP to port 3389.

**Resolution**<br/>
[Update Security Group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Unused Security Groups 
**Risk:** Medium

**Target:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Cleaning up unused Security Groups is best practice to keep the Security Groups up to date, relevant and avoid misuse.

**Resolution:**
[Delete unused Security Groups](https://docs.aws.amazon.com/cli/latest/userguide/cli-services-ec2-sg.html#deleting-a-security-group)


## Deny public access in Default Security Group
**Risk:** Critical

**Target:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Configuring VPC default security group to restrict all traffic will encourage least privilege security group development.  Do not set Inbound Source to 0.0.0.0/0 (IPv4) or ::/0 (IPv6).

**Resolution**<br/>
[Update Default Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html#DefaultSecurityGroup)


## Deny Public Access to EBS Snapshots
**Risk:** High

**Target:** [Elastic Block Storage](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEBS.html) 

**Description**<br/>
An EBS snapshot may contain sensitive or customer information. Best practice is to keep your snapshots private.

**Resolution**<br/>
[Make the snapshot private](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-modifying-snapshot-permissions.html)


## Deny public access to DMS
**Risk: Critical**

**Target:** [Data Migration Service](https://docs.aws.amazon.com/dms/?id=docs_gateway) 

**Description**<br/>
Protect your data in-transit and at-rest when using this service.

**Resolution**<br/>
[Make the snapshot private](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Security.html)


## Deny Public Access to RDS Snapshots
**Risk:** High

**Target:** [RDS Databases](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/database.html) 

**Description**<br/>
An RDS snapshot may contain sensitive or customer information. Best practice is to keep your snapshots private.

**Resolution**<br/>
[Make the snapshot private](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ShareSnapshot.html#USER_ShareSnapshot.Sharing)


## Encrypt RDS Snapshot
**Risk:** High

**Target:** [RDS Databases](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/database.html) 

**Description**<br/>
An RDS snapshot may contain sensitive or customer information. Best practice is encrypt to prevent data exfiltration.

**Resolution**<br/>
[Encrypt the snapshot](https://aws.amazon.com/premiumsupport/knowledge-center/encrypt-rds-snapshots/)


## Encrypt DocumentDB
**Risk:** High

**Target:** [DocumentDB](https://docs.aws.amazon.com/documentdb/?id=docs_gateway) 

**Description**<br/>
A DocumentDB may contain sensitive or customer information. Best practice is encrypt to prevent data exfiltration.

**Resolution**<br/>
[Encrypt DocumentDB](https://docs.aws.amazon.com/documentdb/latest/developerguide/encryption-at-rest.html)


## Encrypt DynamoDB Accelerator(DAX) Cluster
**Risk:** High

**Target:** [DynamoDB Accelerator](https://docs.amazonaws.cn/en_us/amazondynamodb/latest/developerguide/DAX.html) 

**Description**<br/>
DAX may contain sensitive or customer information. Best practice is encrypt to prevent data exfiltration.

**Resolution**<br/>
[Encrypt data at-rest](https://docs.amazonaws.cn/en_us/amazondynamodb/latest/developerguide/DAXEncryptionAtRest.html)
[Encrypt data in-transit](https://docs.amazonaws.cn/en_us/amazondynamodb/latest/developerguide/DAXEncryptionInTransit.html)


## Enable VPC Flow Logs
**Risk:** High

**Target:** [VPC](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/vpc-tkv.html) 

**Description**<br/>
VPC Flow Logs is a feature that enables you to capture information about the IP traffic going to and from network interfaces in your VPC. After you've created a flow log, you can view and retrieve its data in Amazon [CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_architecture.html) Logs. It is recommended that VPC Flow Logs be enabled for packet "Rejects" for VPCs.

**Resolution**<br/>
[Enable Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)


## Encrypt ElastiCache for Redis data
**Risk:** High

**Target:** [ElastiCache for  Redis](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/WhatIs.html) 

**Description**<br/>
Data encryption helps prevent unauthorized users from reading sensitive data available on your Redis clusters. This includes data at-rest and data data in-transit.

**Resolution**<br/>
[Encrypt Data at Rest](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/at-rest-encryption.html)
[Encrypt Data in Transit](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/in-transit-encryption.html)


## Delete Expired ACM Certificates
**Risk:** Medium

**Target:** [AWS Certificate Manager](https://aws.amazon.com/certificate-manager/)

**Description**<br/>
Removing expired SSL/TLS certificates eliminates the risk that an invalid certificate will be deployed accidentally to a resource such as AWS Elastic Load Balancer (ELB), which can damage the credibility of the application/website behind the ELB. As a best practice, it is recommended to delete expired certificates.

**Resolution**<br/>
[Delete Certificate](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-delete.html)


## Deny EC2 public access on SSH Port 22
**Risk: Critical**

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as SSH to port 22.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny EC2 public access on port 8080
**Risk: Critical**

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as port 8080.


**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)

## Deny EC2 public access on NETBIOS port 138
**Risk: Critical**

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as NETBIOS port 138.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny EC2 public access on SQL port 1434
**Risk: Critical**

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as SQL port 1434.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny EC2 public access on PostgreSQL Port 5432
**Risk: Critical**

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as PostgreSQL port 5432.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny EC2 public access on RDP port 3389
**Risk: Critical**

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as RDP port 3389.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny EC2 public access on HTTP port 80
**Risk: Critical**

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as HTTP port 80.  Always use HTTPS on port 443

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny EC2 public access on MySQL port 3306
**Risk: Critical**

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as MySQL port 3306.  

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Public Access to Ports on EC2 Instances
**Risk: Critical**

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, locking down all ports prevents all malicious activity.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny public access to Redshift 
**Risk:** High

**Target:** [Redshift](https://docs.aws.amazon.com/redshift/?id=docs_gateway)<br/>
**Requires:** <br/>
    [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
    [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)

**Description**<br/>
When your Amazon Redshift clusters are publicly accessible via public IP address, every machine on the Internet can establish a connection to your clusters increasing the opportunity for malicious activity such as SQL injections or Distributed Denial of Service (DDoS) attacks.

**Resolution**<br/>
[Update Security Group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny public access to OpenSearch 
**Risk:** High

**Target:** [OpenSearch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)<br/>
**Requires:** <br/>
    [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
When OpenSearch is publicly accessible via public IP address, every machine on the Internet can establish a connection increasing the opportunity for malicious activity such as Distributed Denial of Service (DDoS) attacks.

**Resolution**<br/>
[Update Security Group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Security Group public access on Memcached port 11211 
**Risk:** High

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as Memcache TCP and UDP port 11211.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Security Group public access on Redis port 6379
**Risk:** High

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as Redis port 6379.

**Resolution**<br/>
[Update your Security Group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Set the Rotation Period of IAM Access Keys to 90 Days
**Risk:** High

**Target:** [IAM access keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html)

**Description**<br/>
Access keys of IAM accounts should be rotated every 90 days to decrease the likelihood of accidental exposures and protect AWS resources against unauthorized access

**Resolution**<br/>
[Rotate your keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_RotateAccessKey)

## Deny customer managed policy with full administrative privileges
**Risk:** Medium

**Target:** [IAM Customer Managed Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#customer-managed-policies)

**Description**<br/>
IAM customer managed that allow full '* : *' administrative privileges should not be created.

**Resolution**<br/>
[Update the customer managed policy to revoke the access](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-edit.html#edit-managed-policy-console)

## Detach any Customer Managed Policy with Full Access from IAM Role
**Risk:** Medium

**Target:** [IAM Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)

**Description**<br/>
IAM customer managed or inline policies that allow full '* : *' administrative privileges should not be attached to roles.

**Resolution**<br/>
[Detach policy from role](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html)

## Detach any Customer Managed Policy with Full Access from IAM User
**Risk:** Medium

**Target:** [IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html)

**Description**<br/>
IAM customer managed or inline policies that allow full '* : *' administrative privileges should not be attached to user or user's group.

**Resolution**<br/>
[Detach policy from user or group](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html)

## Configure Dedicated IAM Role for AWS Support Access
**Risk:** Medium

**Target:**<br/>
[Account](https://docs.aws.amazon.com/accounts/latest/reference/accounts-welcome.html)<br/>
[IAM role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)

**Description**<br/>
Create a dedicated support role to manage incidents with AWS Support.

**Resolution**<br/>
[Create separate support role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user.html)<br/>
[Attach AWSSupportAccess to the role](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html)<br/>
[Use the role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use.html)

## Enable Hardware MFA for Root Account
**Risk:** High

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/accounts-welcome.html)

**Description**<br/>
Enable hardware MFA(Multi-Factor Authentication) for root account to secure access to AWS resources

**Resolution**<br/>
[Install and configure a hardware MFA device for the root account](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_enable_physical.html)

## Use Single Access Key for IAM User
**Risk:** Medium

**Target:** [IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html)

**Description**<br/>
Only one active access key should be available for any single IAM user

**Resolution**<br/>
[Update to make the key inactive or delete the access keys which are no longer used](https://aws.amazon.com/blogs/security/how-to-find-update-access-keys-password-mfa-aws-management-console/)

## Delete Expired IAM Certificates
**Risk:** Medium

**Target:** [IAM Certificates](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_server-certs.html)

**Description**<br/>
All the expired SSL/TLS certificates stored in AWS IAM should be removed to conform IAM security best practices

**Resolution**<br/>
[Remove the expired IAM certificates](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_server-certs.html#delete-server-certificate)

## Only use IAM groups to assign User Permissions
**Risk:** Medium

**Target:** [IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html)

**Description**<br/>
To ensure the principle of least privilege, provide permissions to IAM users only though IAM groups.

**Resolution**<br/>
[Create an IAM group and attach policies and add user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups_create.html)<br/>
[Detach the policy from user](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html#remove-policies-console)

## Remove Root User Account Access Key
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Root user access keys should be removed so that it limits vectors by which the account can be compromised.

**Resolution**<br/>
[Delete Account access keys for Root user](https://docs.aws.amazon.com/general/latest/gr/aws-access-keys-best-practices.html)<br/>

## Configure Log Metric Filter and Alarm for Unauthorized API Calls
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring unauthorized API calls will help reveal application errors and may reduce time to detect malicious activity.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for Management Console Sign in Without MFA
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring for single-factor console logins will increase visibility into accounts that are not protected by MFA.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for Root Account Usage
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring for 'root' account logins will provide visibility into the use of a fully privileged account and an opportunity to reduce the use of it.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for IAM Policy Changes
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring changes to IAM policies will help ensure authentication and authorization controls remain intact.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for CloudTrail Configuration Changes
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring changes to CloudTrail's configuration will help ensure sustained visibility to activities performed in the AWS account.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for AWS Management Console Authentication Failures
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring failed console logins may decrease lead time to detect an attempt to brute force a credential, which may provide an indicator, such as source IP, that can be used in other event correlation.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure log metric filter and alarm for disabling or scheduled deletion of customer-created CMKs
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Create Amazon CloudWatch alarms for AWS KMS Customer Master Keys so that it will help you prevent any accidental or intentional modifications that may lead to unprotected data access or other security breaches.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure log metric filter and alarm for S3 bucket policy changes
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring changes to S3 bucket policies may reduce time to detect and correct permissive policies on sensitive S3 buckets.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for AWS Config Configuration Changes
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring changes to AWS Config configuration will help ensure sustained visibility of configuration items within the AWS account.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for Security Group Changes
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring changes to security group will help ensure that resources and services are not unintentionally exposed.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for NACL Changes
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring changes to NACLs will help ensure that AWS resources and services are not unintentionally exposed.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for Changes to Network Gateways
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring changes to network gateways will help ensure that all ingress/egress traffic traverses the VPC border via a controlled path.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for Route Table Changes
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring changes to route tables will help ensure that all VPC traffic flows through an expected path.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>



## Configure Log Metric Filter and Alarm for VPC Changes
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring changes to VPC will help ensure VPC traffic flow is not getting impacted.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for AWS Organizations Changes
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Monitoring AWS Organizations changes can help you prevent any unwanted, accidental or intentional modifications that may lead to unauthorized access or other security breaches.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Enable AWS Security hub
**Risk:** Medium

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Security Hub collects security data from across AWS accounts, services, and supported third-party partner products and helps you analyze your security trends and identify the highest priority security issues.

**Resolution**<br/>
[Grant the permissions required to enable Security Hub, attach the Security Hub managed policy AWSSecurityHubFullAccess to an IAM user, group, or role.](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-get-started.html)<br/>

## Enable Automatic Rotation for Customer Master Keys
**Risk:** Medium

**Target:** [KMS](https://docs.aws.amazon.com/kms/index.html)<br/>

**Description**<br/>
This feature will reduce the chance of compromised CMKs.

**Resolution**<br/>
[Enable automatic rotation for your customer-managed Customer Master Keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)<br/>

## Check root user account is being used recently
**Risk:** high

**Target:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
Use of Root Account is inconsistent with the principles of least privilege and separation of duties, and can lead to unnecessary harm due to error or account compromise.

**Resolution**<br/>
[Change the 'root' user password](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br/>
[Deactivate or delete any access keys associate with the 'root' user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html)<br/>

## Check Keys that were created at the same time as the initial user setup and have a console password
**Risk:** high

**Target:** [IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html)

**Description**<br/>
If User needs access keys, make them create for themselves and create them in a separate step from user creation.

**Resolution**<br/>
[Delete user access keys](https://docs.aws.amazon.com/cli/latest/reference/iam/delete-access-key.html)<br/>

## Encrypt EMR data
**Risk:** High

**Target:** [Elastic map Reduce](https://docs.aws.amazon.com/emr/?id=docs_gateway)

**Description**<br/>
Protect your data by enforcing encryption for data at rest and in transit

**Resolution**<br/>
[Encrypt data at rest and in transit](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-data-encryption.html)


## Protect public API with key source
**Risk:** Critical

**Target:** [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/?id=docs_gateway)

**Description**<br/>
Amazon API gateway resources are by default publicly accessible, API not protected by a Lambda Authorizer or  API key can lead to data leaks and security breaches.

**Resolution**<br/>
[Choose an API key source](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-key-source.html)<br/>
[Lambda Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-use-lambda-authorizer.html)<br/>
[Enable API Key](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-key-source.html)


## Deny Public Access to RDS Database
**Risk:** Critical

**Target:** [RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.html)<br/>
**Requires:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
A publicly accessible database is vulnerable to credential stuffing.  Unauthorized access attempts should be restricted to minimize security risks.

**Resolution**<br/>
[Deny public Access](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html#USER_VPC.Hiding)


## Enable IAM password policy
**Risk:** Critical

**Target:** [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)<br/>

**Description**<br/>
Enforce a strong password policy on IAM console authentications. 

**Resolution**<br/>
[Setup password policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_account-policy.html)


## Deny Lambda functions Administrative Privilege
**Risk:** High

**Target:** [Lambda](https://docs.aws.amazon.com/lambda/index.html)<br/>

**Description**<br/>
Least privileges should be granted to lambda functions. Administrative Access and IAM privileges should never be granted to lambda functions. 

**Resolution**<br/>
[Update Lambda Permissions](https://docs.aws.amazon.com/lambda/latest/dg/lambda-permissions.html)


## Deny Default Security Group public access
**Risk:** **Critical**

**Target:** [Security Group](
(https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Your default Security Group should practice the principle of least privilege.

**Resolution**<br/>
[Update Default Security Group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/default-custom-security-groups.html)


## Deny public access to ELB
**Risk:  Critical**

**Target:** [Elastic Load Balancer]
(https://docs.aws.amazon.com/AmazonECS/latest/developerguide/load-balancer-types.html)

**Description**<br/>
Do not open you ELB up to the internet.

**Resolution**<br/>
[Config internal only ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html)


## Enable Secure Listener
**Risk:** **Critical**

**Target:** [Elastic Load Balancer]
(https://docs.aws.amazon.com/AmazonECS/latest/developerguide/load-balancer-types.html)

**Description**<br/>
Use HTTPs to access your elastic load balancer, include Classic, Application, Network and all versions

**Resolution**<br/>
[Secure Listener](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html)


## Encrypt OpenSearch Data at Rest
**Risk:** **Critical**

**Target:** [Open Search]
(https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)

**Description**<br/>
Always encrypt Open Search data at rest

**Resolution**<br/>
[Encrypt OpenSearch data at rest](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/encryption-at-rest.html)


## Encrypt OpenSearch Data in Transit
**Risk:** **Critical**

**Target:** [Open Search]
(https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)

**Description**<br/>
Secure your clusters by enabling secure node to node communications 

**Resolution**<br/>
[Encrypt OpenSearch data in transit](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ntn.html)


## Use Customer Managed Key to encrypt OpenSearch data at rest
**Risk:** **high**

**Target:** [Open Search]
(https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)

**Description**<br/>
Always use Customer Managed Keys to secure OpenSearch

**Resolution**<br/>
[Create Customer Managed Key](https://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html)


## Use Customer Managed Key to encrypt EFS
**Risk:** **high**

**Target:** [Elastic File System]
(https://docs.aws.amazon.com/efs/index.html)

**Description**<br/>
Always use Customer Managed Keys to secure EFS

**Resolution**<br/>
[Create Customer Managed Key](https://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html)

## Encrypt S3 Buckets at Rest
**Risk:** **High**

**Target:** [S3 Bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

**Description**<br/>
Encrypt all the s3 buckets at rest to protect the sensitive contents

**Resolution**<br/>
[Enable encryption for S3 buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-encryption.html)

## Deny HTTP Requests to S3 Bucket
**Risk:** **High**

**Target:** [S3 Bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

**Description**<br/>
Set S3 Bucket Policy to deny HTTP requests

**Resolution**<br/>
[Create a bucket policy that explicitly denies access when SecureTransport:false](https://aws.amazon.com/premiumsupport/knowledge-center/s3-bucket-policy-for-config-rule/)

## Enable MFA Delete on S3 Bucket
**Risk:** **Low**

**Target:** [S3 Bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

**Description**<br/>
Enabling MFA Delete on S3 buckets can help prevent accidental bucket deletions

**Resolution**<br/>
[Enable MFA Delete on S3 Bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiFactorAuthenticationDelete.html)

## Enable S3 bucket object level read operation logging
**Risk:** **medium**

**Target:** [S3 Bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

**Description**<br/>
Enabling object-level logging will help you meet data compliance requirements within your organization, perform comprehensive security analysis, monitor specific patterns of user behavior in your AWS account

**Resolution**<br/>
[Configure Object-level logging for S3 bucket read events](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/enable-cloudtrail-events.html)

## Enable S3 bucket object level write operation logging
**Risk:** **medium**

**Target:** [S3 Bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

**Description**<br/>
Enabling object-level logging will help you meet data compliance requirements within your organization, perform comprehensive security analysis, monitor specific patterns of user behavior in your AWS account

**Resolution**<br/>
[Configure Object-level logging for S3 bucket write events](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/enable-cloudtrail-events.html)


## Assign Resource Standard Region
**Risk: medium**

**Target:** All Resources<br/>

**Description**<br/>
Restrict resource execution to default regions to avoid latency and cross-region execution

**Resolution**<br/>
[Choose Default Region](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/select-region.html)
Update identified resource region

## Clean up Unused ELB
**Risk:** Medium

**Target:** [Elastic Load Balancer](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/load-balancer-types.html)

**Description**<br/>
Cleaning up unused ELB resources saves money and prevents misuse.

**Resolution:**
[Delete ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-delete.html)

## Unused EBS Volume
**Risk:** medium

**Target:** [EBS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEBS.html)

**Description**<br/>
Cleaning up unused EBS saves money and prevents misuse.

**Resolution:**
[Delete EBS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-deleting-volume.html)

## Unused ElasticIP
**Risk:** High 

**Target:** [ElasticIP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)

**Description**<br/>
Cleaning up unused ElasticIP saves money and prevents misuse.

**Resolution:**
[Disassociate an ElasticIP](https://docs.aws.amazon.com/cli/latest/reference/ec2/disassociate-address.html)

## Restrict Inbound Traffic on Remote Server Administration Port 22
**Risk:** High 

**Target:** [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)

**Description**<br/>
Network ACL should not allow public access to administration server ports.

**Resolution:**
[Update or delete the inbound rules to deny the unrestricted inbound traffic](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html#Rules)

## Restrict Inbound Traffic on Remote Server Administration Port 3389
**Risk:** High 

**Target:** [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)

**Description**<br/>
Network ACL should not allow public access to administration server ports.

**Resolution:**
[Update or delete the inbound rules to deny the unrestricted inbound traffic](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html#Rules)

## Renew Expired domain names registered with AWS Route 53
**Risk:** High 

**Target:** [Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

**Description**<br/>
Expired domain names will become available for others to register. Restoring on time will allow you to reestablish full control over the domain names.

**Resolution:**
[Renew registration for a domain](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-renew.html)

## Enable Privacy protection for domain names registered with AWS Route 53
**Risk:** High 

**Target:** [Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

**Description**<br/>
When the privacy protection is disabled, their contact information from WHOIS queries, therefore enabling the Privacy Protection feature will hide the contact information.

**Resolution:**
[Enable or disable privacy protection](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-privacy-protection.html)

## Enable Auto renew for domain names registered with AWS Route 53
**Risk:** High 

**Target:** [Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

**Description**<br/>
When the auto renew is disabled the risk of losing the domain ownership increases.

**Resolution:**
[Renew registration for a domain](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-renew.html)

## Enable Transfer lock for domain names registered with AWS Route 53
**Risk:** High 

**Target:** [Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

**Description**<br/>
When the Route 53 Transfer Lock feature is disabled, then the risk of losing the domain ownership increases.

**Resolution:**
[Enable domain transfer lock](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-lock.html)

## Restore Expired domain names registered with AWS Route 53 within Validity period
**Risk:** High 

**Target:** [Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

**Description**<br/>
Expired domain names will become available for others to register. Restoring on time will allow you to reestablish full control over the domain names.

**Resolution:**
[Renew registration for a domain](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-renew.html)

## Use Route 53 service as DNS service for the registered domains
**Risk:** Medium 

**Target:** [Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

**Description**<br/>
Using route53 as DNS service will provide many advantages over other DNS service providers.

**Resolution:**
[Working with records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/rrsets-working-with.html)
[Creating a public hosted zone](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/CreatingHostedZone.html)

## Implement sender policy framework for AWS route 53 hosted zones
**Risk:** High 

**Target:** [Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

**Description**<br/>
SPF is an open, DNS-based email authentication system that gives domain owners control over which IP addresses are allowed to deliver email on their behalf.

**Resolution:**
[Working with records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/rrsets-working-with.html)

## Delete DNS Entry that points to missing EIP
**Risk:** High 

**Target:** [Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

**Description**<br/>
To protect domains/subdomains delete DNS records that are no longer in use.

**Resolution:**
[Working with records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/rrsets-working-with.html)
[Deleting records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-deleting.html)

## Enable DNSSEC signing for AWS Route 53 hosted zones
**Risk:** High 

**Target:** [Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

**Description**<br/>
DNSSEC signing will help protect your domains against spoofing and cache poisoning attacks.

**Resolution:**
[Enable DNSSEC](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec-enable-signing.html)

## Enable Query Logging for AWS Route 53 hosted zones
**Risk:** High 

**Target:** [Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

**Description**<br/>
Enabling query logging allows Amazon Route 53 to log information about the queries that Route 53 receives.

**Resolution:**
[Public DNS Query logging](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/query-logs.html)

## Encrypt Comprehend Analysis Results
**Risk:** medium

**Target:** [Comprehend](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html)

**Description**<br/>
Ensure that AWS Comprehend analysis job results stored in Amazon S3 are encrypted at rest.

**Resolution:**
[Enable Encryption](https://docs.aws.amazon.com/comprehend/latest/dg/kms-in-comprehend.html)


## Unused ElasticIP
**Risk:** High

**Target:** [ElasticIP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)

**Description**<br/>
Cleaning up unused ElasticIP saves money and prevents misuse.

**Resolution:**
[Disassociate an ElasticIP](https://docs.aws.amazon.com/cli/latest/reference/ec2/disassociate-address.html)


## Assign Mandatory Tags
**Risk:** High

**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags: 
* Application
* Environment

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application <br/>
Tag value: Rebellion

Tag name: Environment <br/>
Tag value: Production | Staging | Test | Performance | Demo <br/>
OR <br/>
Tag value: Prod | NonProd::Staging | NonProd::Test | NonProd::Performance | NonProd::Demo

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.  If you add more tags we recommend you create a custom Tagging Policy to maintain compliance.

## Enable ELB Access Logs
**Risk:** medium 

**Target:** 
[Application ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
[Classic ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/introduction.html)
[Network ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)

**Description**<br/>
Enable ELB access logs and attach an S3 bucket

**Resolution:**
Enable Access Logs for 
[Applciation ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html)
[Classic ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/enable-access-logs.html)
[Network ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-access-logs.html#enable-disable-access-logging)



## Enable CloudFront Access Logs
**Risk:** high

**Target:** [CloudFront](https://docs.aws.amazon.com/cloudfront/index.html)

**Description**<br/>
Enable CloudFront access logs and attach an S3 bucket

**Resolution:**
[Enable access logs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/AccessLogs.html)


## Check for Underutilized Amazon EBS Volumes
**Risk:** medium

**Target:**<br/>
[EBS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEBS.html)

**Description**<br/>
EBS volume with < 1 IOPS per day for the past 7 days 

**Resolution:**
Consider creating a snapshot and deleting the volume to reduce costs.

## Underutilized EC2
**Risk:** medium

**Target:**<br/>
[EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)

**Description**<br/>
EC2 instances running at < 10% CPU and network I/O of 5MB or less for the past 4 or more days will be identiifed.  

**Resolution:**
Consider a smaller machine or moving the workload to a shared server.

## Unused Asset
**Risk:** high

**Target:** All Services

**Description**<br/>
Unused resource incur costs without providing value, they may also create a security risk

**Resolution:**
Delete your unused resources

## Remove unused Amazon Machine Images
**Risk:** high

**Target:** [AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)

**Description**<br/>
Remove unused Amazon Machine Images to lower the cost of monthly AWS bill.

**Resolution:**
Deregister the image and then delete the associated snapshot

## Update Amazon EC2 instances generation
**Risk:** high

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)

**Description**<br/>
Latest generation has multiple advantages over previous generation such as better hardware, lower costs and better HVM.

**Resolution:**
Upgrade your previous generation Amazon EC2 instances to their latest generation

## Enable Envelope Encryption for EKS Secrets
**Risk:** high

**Target:** [Elastic Kubernetes Service](https://docs.aws.amazon.com/eks/index.html)

**Description**<br/>
Encrypting secrets is a best practice

**Resolution:**
[Encrypt Secrets](https://docs.aws.amazon.com/eks/latest/userguide/enable-kms.html)

## Disable public access to EKS Cluster endpoint
**Risk:** high

**Target:** [Elastic Kubernetes Service](https://docs.aws.amazon.com/eks/index.html)

**Description**<br/>
Disable public access to EKS cluster endpoint to avoid exposing private data and reducing security risks

**Resolution:**
[Disable public accessibility of EKS cluster endpoint](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html)

## Enable encryption for EKS Kubernetes Secrets using envelope encryption
**Risk:** high

**Target:** [Elastic Kubernetes Service](https://docs.aws.amazon.com/eks/index.html)

**Description**<br/>
Enable encryption for EKS Kubernetes Secrets using envelope encryption in order to meet security and compliance requirements

**Resolution:**
[Update the Security groups](https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html)

## Enable control plane logs for EKS
**Risk:** high

**Target:** [Elastic Kubernetes Service](https://docs.aws.amazon.com/eks/index.html)

**Description**<br/>
Enable control plane logs for EKS to send audit and diagnostic logs directly to AWS CloudWatch Logs

**Resolution:**
[Enable EKS control plane logging for Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/control-plane-logs.html)

## Update EKS cluster version to the latest
**Risk:** high

**Target:** [Elastic Kubernetes Service](https://docs.aws.amazon.com/eks/index.html)

**Description**<br/>
EKS cluster version should be updated to the latest version in order to introduce new software features, bug fixes, security patches and performance improvements.

**Resolution:**
[Update the Kubernetes version](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)

## Disable all inbound traffic to EKS Cluster other than TCP port 443
**Risk:** high

**Target:** [Elastic Kubernetes Service](https://docs.aws.amazon.com/eks/index.html)

**Description**<br/>
EKS cluster should be configured to allow traffic only on port 443 to protect your clusters against malicious activities.

**Resolution:**
[Allow access only on TCP port 443 by updating the Security groups associated with AWS EKS cluster](https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html)

## Delete AWS RDS DB Instances Running in Idle Mode
**Risk:** medium

**Target:**<br/>
[RDS](https://docs.aws.amazon.com/rds/index.html)

**Description**<br/>
If a DB instance has not had a connection for a prolonged period of time, you can delete the instance to reduce costs. If persistent storage is needed for data on the instance, you can use lower-cost options such as taking and retaining a DB snapshot. Manually created DB snapshots are retained until you delete them.

**Resolution:**
Consider taking a snapshot and deleting

## Underutilized Redshift Cluster
**Risk:** medium

**Target:**<br/>
[Redshift](https://docs.aws.amazon.com/redshift/index.html)

**Description**<br/>
A running cluster has less than 5% cluster-wide average CPU utilization for 99% of the last 7 days.

**Resolution:**
Consider taking a snapshot and shutting down, or downsize the cluster.

## Enable RDS Auto Minor Version Upgrade
**Risk:** Medium

**Target:**<br/>
[RDS DB](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)

**Description**<br/>
RDS database instances should have the Auto Minor Version Upgrade flag enabled to receive minor engine upgrades automatically.

**Resolution:**
[Set AutoUpgrade to true](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.Upgrading.html#USER_UpgradeDBInstance.Upgrading.AutoMinorVersionUpgrades)

## Encrypt Athena Query Results
## Assign Standard Region to Resource
## Delete Unused Security Groups
## Assign Mandatory Tags to ECS Task Definition
## Enable VPC Flow logs for all VPCs
## Assign Standard Regions to Security Groups
## Assign User Permission Only through IAM Groups 
## Assign Standard Region to VPC Resource
## Restrict Inbound Rules Allowing 0.0.0.0/0 for Any Port
## Encrypt EBS Volume with Customer Managed Keys

