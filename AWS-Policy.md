![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
<details>
  <summary>Cost</summary>

1. [**Delete AWS RDS DB Instances Running in Idle Mode**](#delete-aws-rds-db-instances-running-in-idle-mode)
1. [**Delete Idle Load Balancers**](#delete-idle-load-balancers)
1. [**Check for Underutilized Amazon EBS Volumes**](#check-for-underutilized-amazon-ebs-volumes)
1. [**Check for Underutilized Amazon Redshift Clusters**](#Check-for-Underutilized-Amazon-Redshift-Clusters)
1. [**Delete Unused Application ELB**](#delete-unused-application-elb)
1. [**Clean Up Unused ELB**](#cleanup-unused-elb)
1. [**Delete Unused Elastic IPs**](#Delete-Unused-Elastic-IPs)
1. [**Check for Underutilized EC2 Instances**](#Check-for-Underutilized-EC2-Instances)
1. [**Delete Unused EBS Volumes**](#Delete-Unused-EBS-Volumes)



</details>

<details>
  <summary>Operations</summary>

1. [**Check the Expiry Status of the ACM Certificate**](#Check-the-Expiry-status-of-the-ACM-Certificate)
1. [**Configure Log Metric Filter and Alarm for AWS Config Configuration Changes**](#Configure-Log-Metric-Filter-and-Alarm-for-AWS-Config-Configuration-Changes)
1. [**Configure Log Metric Filter and Alarm for AWS Organizations Changes**](#Configure-Log-Metric-Filter-and-Alarm-for-AWS-Organizations-Changes)
1. [**Configure Log Metric Filter and Alarm for CloudTrail Configuration Changes**](#Configure-Log-Metric-Filter-and-Alarm-for-CloudTrail-Configuration-Changes)
1. [**Configure Log Metric Filter and Alarm for Disabling or Scheduled Deletion of Customer-Created CMKs**](#Configure-Log-Metric-Filter-and-Alarm-for-Disabling-or-Scheduled-Deletion-of-Customer-Created-CMKs)
1. [**Configure Log Metric Filter and Alarm for IAM Policy Changes**](#Configure-Log-Metric-Filter-and-Alarm-for-IAM-Policy-Changes)
1. [**Configure Log Metric Filter and Alarm for AWS Management Console Authentication Failures**](#Configure-Log-Metric-Filter-and-Alarm-for-AWS-Management-Console-Authentication-Failures)
1. [**Configure Log Metric Filter and Alarm for Management Console Sign in Without MFA**](#Configure-Log-Metric-Filter-and-Alarm-for-Management-Console-Sign-in-Without-MFA)
1. [**Configure Log Metric Filter and Alarm for NACL Changes**](#Configure-Log-Metric-Filter-and-Alarm-for-NACL-Changes)
1. [**Configure Log Metric Filter and Alarm for Changes to Network Gateways**](#Configure-Log-Metric-Filter-and-Alarm-for-Changes-to-Network-Gateways)
1. [**Configure Log Metric Filter and Alarm for Root Account Usage**](#Configure-Log-Metric-Filter-and-Alarm-for-Root-Account-Usage)
1. [**Configure Log Metric Filter and Alarm for Route Table Changes**](#Configure-Log-Metric-Filter-and-Alarm-for-Route-Table-Changes)
1. [**Configure Log Metric Filter and Alarm for S3 Bucket Policy Changes**](#Configure-Log-Metric-Filter-and-Alarm-for-S3-Bucket-Policy-Changes)
1. [**Configure Log Metric Filter and Alarm for Security Group Changes**](#Configure-Log-Metric-Filter-and-Alarm-for-Security-Group-Changes)
1. [**Configure Log Metric Filter and Alarm for Unauthorized API Calls**](#Configure-Log-Metric-Filter-and-Alarm-for-Unauthorized-API-Calls)
1. [**Configure Log Metric Filter and Alarm for VPC Changes**](#Configure-Log-Metric-Filter-and-Alarm-for-VPC-Changes)
1. [**Ensure AWS ASG Launch Configurations Are Utilizing Active Amazon Machine Images**](#Ensure-AWS-ASG-Launch-Configurations-Are-Utilizing-Active-Amazon-Machine-Images)
1. [**Configure ECS Task Definition Log Driver**](#Configure-ECS-Task-Definition-Log-Driver)
1. [**Resolve IAM Access Analyzer Findings**](#Resolve-IAM-Access-Analyzer-Findings)
1. [**Enable AWS Guard Duty Service across All Regions and Accounts**](#Resolve-IAM-Access-Analyzer-Findings)
1. [**Enable Access Log for CloudFront and Attach to the Mentioned Bucket**](#Enable-Access-Log-for-CloudFront-and-Attach-to-the-Mentioned-Bucket)
1. [**Enable Access Log for App ELB and Attach to the Mentioned Bucket**](#Enable-Access-Log-for-App-ELB-and-Attach-to-the-Mentioned-Bucket)
1. [**Enable Access Log for Classic ELB and Attach to the Mentioned Bucket**](#Enable-Access-Log-for-classic-ELB-and-Attach-to-the-Mentioned-Bucket)
1. [**Ensure That EC2 Instances Are Not Left in a Stopped State for More than 60 Days**](#Ensure-That-EC2-Instances-Are-Not-Left-in-a-Stopped-State-for-More-than-60-Days)
1. [**Check the Expiry Status of the IAM Certificate**](#Check-the-Expiry-Status-of-the-IAM-Certificate)
1. [**Assign Standard Region to API Resource**](#Assign-Standard-Region-to-API-Resource)
1. [**Assign Standard Region to APP ELB Resource**](#Assign-Standard-Region-to-APP-ELB-Resource)
1. [**Assign Standard Region to DynamoDB**](#Assign-Standard-Region-to-DynamoDB)
1. [**Assign Standard Region to EFS Resource**](#Assign-Standard-Region-to-EFS-Resource)
1. [**Assign Standard Region to Elasticache Resource**](#Assign-Standard-Region-to-Elasticache-Resource)
1. [**Assign Standard Region to Elastic IP Resource**](#Assign-Standard-Region-to-Elastic-IP-Resource)
1. [**Assign Standard Region to Elasticsearch Resource**](#Assign-Standard-Region-to-Elasticsearch-Resource)
1. [**Assign Standard Region to EMR Resource**](#Assign-Standard-Region-to-EMR-Resource)
1. [**Assign Standard Region to Elastic Network Interfaces**](#Assign-Standard-Region-to-Elastic-Network-Interfaces)
1. [**Assign Standard Region to KMS Resource**](#Assign-Standard-Region-to-KMS-Resource)
1. [**Assign Standard Region to Redshift Resource**](#Assign-Standard-Region-to-Redshift-Resource)
1. [**Assign Standard Region to RDS DB Resource**](#Assign-Standard-Region-to-RDS-DB-Resource)
1. [**Assign Standard Region to VPC Resource**](#Assign-Standard-Region-to-VPC-Resource)
1. [**Assign Standard Region to ASG Resource**](#Assign-Standard-Region-to-ASG-Resource)
1. [**Assign Standard Region to Classic ELB Resource**](#Assign-Standard-Region-to-Classic-ELB-Resource)
1. [**Assign Standard Region to Lambda**](#Assign-Standard-Region-to-Lambda)
1. [**Assign Standard Region to Launchconfig**](#Assign-Standard-Region-to-Launchconfig)
1. [**Assign Standard Region to RDS Snapshot**](#Assign-Standard-Region-to-RDS-Snapshot)
1. [**Assign Standard Region to EC2 Instance**](#Assign-Standard-Region-to-EC2-Instance)
1. [**Assign Standard Region to S3 Buckets**](#Assign-Standard-Region-to-S3-Buckets)
1. [**Assign Standard Region to Security Groups**](#Assign-Standard-Region-to-Security-Groups)
1. [**Assign Standard Region to Snapshot**](#Assign-Standard-Region-to-snapshot)
1. [**Assign Standard Region to SNS Topic**](#Assign-Standard-Region-to-sns-topic)
1. [**Assign Standard Region to Stack**](#Assign-Standard-Region-to-stack)
1. [**Assign Standard Region to AWS Subnet**](#Assign-Standard-Region-to-AWS-Subnet)
1. [**Assign Standard Region to EBS Volume**](#Assign-Standard-Region-to-ebs-volume)
1. [**Enable RDS Auto Minor Version Upgrade**](#Enable-RDS-Auto-Minor-Version-Upgrade)
1. [**Enable Private S3 Buckets with Access Logs**](#Enable-Private-S3-Buckets-with-Access-Logs)
1. [**Enable S3 Bucket Object-Level Logging for Read Events**](#Enable-S3-Bucket-Object-Level-Logging-for-Read-Events)
1. [**Enable S3 Bucket Object-Level Logging for Write Events**](#Enable-S3-Bucket-Object-Level-Logging-for-Write-Events)
1. [**Increase AWS Service Limits to Meet Growing Needs**](#Increase-AWS-Service-Limits-to-Meet-Growing-Needs)
1. [**Do Not Use Deprecated EC2 Instances Types to Launch Instances**](#Do-Not-Use-Deprecated-EC2-Instances-Types-to-Launch-Instances)
1. [**Ensure that All CloudWatch Events from all Accounts are sent to the 'Dedicated ACCOUNTID' Default Event Bus**](#Ensure-that-All-CloudWatch-Events-from-all-Accounts-are-sent-to-the-'Dedicated-ACCOUNTID'-Default-Event-Bus)
1. [**Configure AWS Backup Vault Access Policy**](#Configure-AWS-Backup-Vault-Access-Policy)
1. [**Delete Unused Security Groups**](#Delete-Unused-Security-Groups)





</details>

<details>
  <summary>Security</summary>

1. [**Deny Public Access to RDS Database**](#Deny-Public-Access-to-RDS-Database)
1. [**Delete Expired ACM Certificates**](#Delete-Expired-ACM-Certificates)
1. [**Enable CloudTrail Global Services**](#Enable-CloudTrail-Global-Services)
1. [**Enable EMR Data Encryption**](#Enable-EMR-Data-Encryption)
1. [**Encrypt ElastiCache for Redis Data**](#Encrypt-ElastiCache-for-Redis-Data)
1. [**Encrypt OpenSearch Data at Rest**](#Encrypt-OpenSearch-Data-at-Rest)
1. [**Encrypt OpenSearch Data in Transit**](#Encrypt-OpenSearch-Data-in-Transit)
1. [**Encrypt OpenSearch Using KMS CMK**](#Encrypt-OpenSearch-using-KMS-CMK)
1. [**Deny Full Administrative Privileges to Customer Managed IAM Policy**](#Deny-Full-Administrative-Privileges-to-Customer-Managed-IAM-Policy)
1. [**Detach Any Customer-Managed Policy with Full Access from IAM Role**](#Detach-Any-Customer-Managed-Policy-with-Full-Access-from-IAM-Role)
1. [**Detach Any Customer-Managed Policy with Full Access from IAM User**](#Detach-Any-Customer-Managed-Policy-with-Full-Access-from-IAM-User)
1. [**Configure Dedicated IAM Role for AWS Support Access**](#Configure-Dedicated-IAM-Role-for-AWS-Support-Access)
1. [**Enable AWS Security Hub**](#Enable-AWS-Security-Hub)
1. [**Enable Control Plane Logs for EKS**](#Enable-Control-Plane-Logs-for-EKS)
1. [**Disable Public Access to EKS Cluster Endpoint**](#Disable-Public-Access-to-EKS-Cluster-Endpoint)
1. [**Update EKS Cluster Version to Latest**](#Update-EKS-Cluster-Version-to-Latest)
1. [**Enable Hardware MFA for Root Account**](#Enable-Hardware-MFA-for-Root-Account)
1. [**Assign User Permission Only through IAM Groups**](#Assign-User-Permission-Only-through-IAM-Groups)
1. [**Encrypt EBS Volume**](#Encrypt-EBS-Volume)
1. [**Ensure the Launch Config for ASG Contains Updated Information**](#Ensure-the-Launch-Config-for-ASG-Contains-Updated-Information)
1. [**Enable CLB Secure Listener**](#Enable-CLB-Secure-Listener)
1. [**Enable ELB HTTPS Listener**](#Enable-ELB-HTTPS-Listener)
1. [**Ensure that Ports Associated with Security Group and ALB are Same**](#Ensure-that-Ports-Associated-with-Security-Group-and-ALB-are-Same)
1. [**Ensure that Ports Associated with Security Group and ELB are Same**](#Ensure-that-Ports-Associated-with-Security-Group-and-ELB-are-Same)
1. [**Deny Public Access in Default Security Group**](#Deny-Public-Access-in-Default-Security-Group)
1. [**Remove any VPC Peering Connections to Non-Allowlisted AWS Accounts**](#Remove-any-VPC-Peering-Connections-to-Non-Allowlisted-AWS-Accounts)
1. [**Encrypt AWS AMI**](#Encrypt-AWS-AMI)
1. [**Encrypt EBS Volume Using Customer-Managed Keys**](#Encrypt-EBS-Volume-Using-Customer-Managed-Keys)
1. [**Encrypt DocumentDB**](#Encrypt-DocumentDB)
1. [**Encrypt DocumentDB Using Customer Managed Keys**](#Encrypt-DocumentDB-using-Customer-Managed-Keys)
1. [**Encrypt DynamoDB Tables Using Customer Managed Keys**](#Encrypt-DynamoDB-tables-using-Customer-Managed-Keys)
1. [**Encrypt EFS**](#Encrypt-EFS)
1. [**Encrypt AppFlow Using CMK**](#Encrypt-AppFlow-Using-CMK)
1. [**Encrypt Athena Query Results**](#Encrypt-Athena-Query-Results)
1. [**Encrypt Comprehend Analysis Results**](#Encrypt-Comprehend-Analysis-Results)
1. [**Encrypt DynamoDB Accelerator(DAX) Cluster**](#Encrypt-DynamoDB-Accelerator(DAX)-Cluster)
1. [**Encrypt DMS Replication Using CMK**](#Encrypt-DMS-Replication-Using-CMK)
1. [**Deny Public Access to Data Migration Service**](#Deny-Public-Access-to-Data-Migration-Service)
1. [**Encrypt EFS Using Customer-Managed Keys**](#Encrypt-EFS-Using-Customer-Managed-Keys)
1. [**Enable CloudTrail For Multi-Region**](#Enable-CloudTrail-for-Multi-Region)
1. [**Remove Inactive IAM Users after 90 Days**](#Remove-Inactive-IAM-Users-after-90-Days)
1. [**Enable MFA for Root User**](#Enable-MFA-for-Root-User)
1. [**Enable Validation for CloudTrail Log File**](#Enable-Validation-for-CloudTrail-Log-File)
1. [**Encrypt CloudTrail to use Key Management Service Customer Managed Keys**](#Encrypt-CloudTrail-to-use-Key-Management-Service-Customer-Managed-Keys)
1. [**Restrict EC2 RunInstance Privilege to Non-allow Listed IAM Role**](#Restrict-EC2-RunInstance-Privilege-to-Non-allow-Listed-IAM-Role)
1. [**Deny Public Access to EC2 Instances on SSH Port 22**](#Deny-Public-Access-to-EC2-Instances-on-SSH-Port-22)
1. [**Deny Public Access to Ports on EC2 Instances**](#Deny-Public-Access-to-Ports-on-EC2-Instances)
1. [**Deny Public Access to EBS Snapshots**](#Deny-Public-Access-to-EBS-Snapshots)
1. [**Enable Qualys EC2 Vulnerability Scan**](#Enable-Qualys-Scan-for-AWS-EC2-Instances)
1. [**Restrict Internet Access to EC2 Instance with Remotely Exploitable Vulnerability (S5)**](#Restrict-Internet-Access-to-EC2-Instance-with-Remotely-Exploitable-Vulnerability-S5)
1. [**Deny Public Access to EC2 Instances on Default SQL Browser Port 1434**](#Deny-Public-Access-to-EC2-Instances-on-Default-SQL-Browser-Port-1434)
1. [**Deny Public Access to EC2 Instances on Default MySQL Port 3306**](#Deny-Public-Access-to-EC2-Instances-on-Default-MySQL-Port-3306)
1. [**Deny Public Access to EC2 Instances on Port 138**](#Deny-Public-Access-to-EC2-Instances-on-Port-138)
1. [**Deny Public Access to EC2 Instances on Port 80**](#Deny-Public-Access-to-EC2-Instances-on-Port-80)
1. [**Deny Public Access to EC2 Instances on Port 8080**](#Deny-Public-Access-to-EC2-Instances-on-Port-8080)
1. [**Deny Public Access to EC2 Instances on Default PostgreSQL Port 5432**](#Deny-Public-Access-to-EC2-Instances-on-Default-PostgreSQL-Port-5432)
1. [**Deny Public Access to EC2 Instances on Port 3389**](#Deny-Public-Access-to-EC2-Instances-on-Port-3389)
1. [**Qualys Found S3 Vulnerabilities on EC2 Instance**](#Qualys-found-S3-Vulnerabilities-for-AWS-EC2-Instance)
1. [**Qualys Found S4 Vulnerabilities on EC2 Instance**](#Qualys-found-S4-Vulnerabilities-for-AWS-EC2-Instance)
1. [**Qualys Found S5 Vulnerabilities on EC2 Instance**](#Qualys-found-S5-Vulnerabilities-for-AWS-EC2-Instance)
1. [**Disable All Inbound Traffic for EKS Cluster Other than TCP Port 443**](#Disable-All-Inbound-Traffic-for-EKS-Cluster-Other-than-TCP-Port-443)
1. [**Restrict Internet Access to Elastic Search Endpoint**](#Restrict-Internet-Access-to-Elastic-Search-Endpoint)
1. [**Restrict Internet Access to Application ELB**](#Restrict-Internet-Access-to-Application-ELB)
1. [**Restrict Internet Access to Classic ELB**](#Restrict-Internet-Access-to-Classic-ELB)
1. [**Delete Expired IAM Certificates**](#Delete-Expired-IAM-Certificates)
1. [**Ensure that no Guard Duty Findings are Found for an EC2 Instance**](#Ensure-that-no-Guard-Duty-Findings-are-Found-for-an-EC2-Instance)
1. [**Set the Rotation Period of IAM Access Keys to 90 Days**](#Set-the-Rotation-Period-of-IAM-Access-Keys-to-90-Days)
1. [**Enable IAM Password Policy**](#Enable-IAM-Password-Policy)
1. [**Use Single Access Key for IAM User**](#Use-Single-Access-Key-for-IAM-User)
1. [**Deny Administrative Permissions to Lambda Functions**](#Deny-Administrative-Permissions-to-Lambda-Functions)
1. [**Restrict Inbound Traffic on Remote Server Administration Port 22**](#Restrict-Inbound-Traffic-on-Remote-Server-Administration-Port-22)
1. [**Restrict Inbound Traffic on Remote Server Administration Port 3389**](#Restrict-Inbound-Traffic-on-Remote-Server-Administration-Port-3389)
1. [**Restrict full IAM Access to Non-Admin IAM Roles**](#Restrict-full-IAM-Access-to-Non-Admin-IAM-Roles)
1. [**Deny Public Access to RDS Snapshot**](#Deny-Public-Access-to-RDS-Snapshot)
1. [**Deny Public Access to Redshift Attached Security Group**](#Deny-Public-Access-to-Redshift-Attached-Security-Group)
1. [**Remove Root User Account Access Key**](#Remove-Root-User-Account-Access-Key)
1. [**Deny HTTP Requests to S3 Bucket**](#Deny-HTTP-Requests-to-S3-Bucket)
1. [**Encrypt S3 Buckets at Rest**](#Encrypt-S3-Buckets-at-Rest)
1. [**Deny Public Access to Non-allow Listed S3 Buckets**](#Deny-Public-Access-to-Non-allow-Listed-S3-Buckets)
1. [**Deny Hosting Website or Redirecting Requests for S3 Bucket**](#Deny-Hosting-Website-or-Redirecting-Requests-for-S3-Bucket)
1. [**Enable MFA Delete on S3 Bucket**](#Enable-Delete-on-S3-Bucket)
1. [**Deny Public Access to any Port**](#Deny-Public-Access-to-any-Port)
1. [**Restrict Internet Access to Security Group with SSH Port 22**](#Restrict-Internet-Access-to-Security-Group-with-SSH-Port-22)
1. [**Deny Security Group Public Access on Memcached Port 11211**](#Deny-Security-Group-Public-Access-on-Memcached-Port-11211)
1. [**Deny Security Group Public Access on Redis Port 6379**](#Deny-Security-Group-Public-Access-on-Redis-Port-6379)
1. [**Deny Public Access to Non-Allow listed SQS Resources**](#Deny-Public-Access-to-Non-Allow-listed-SQS-Resources)
1. [**Deny Listed Privileges to Service Account**](#Deny-Listed-Privileges-to-Service-Account)
1. [**Deny Lambda Privilege to Non-allow Listed IAM Roles**](#Deny-Lambda-Privilege-to-Non-allow-Listed-IAM-Roles)
1. [**Prevent Unauthorized CloudFront Content Distribution**](#Prevent-Unauthorized-Cloudfront-Content-Distribution)
1. [**Enable VPC Flow Logs for All VPCs**](#Enable-VPC-Flow-Logs-for-All-VPCs)
1. [**Restrict Unauthorized HTML Content on CloudFront**](#Restrict-Unauthorized-HTML-Content-on-Cloudfront)
1. [**Restrict Core Networking Privileges to Non-Allow listed IAM Users**](#Restrict-Core-Networking-Privileges-to-Non-Allow-listed-IAM-Users)
1. [**Enable Envelope Encryption for EKS Kubernetes Secrets**](#Enable-Envelope-Encryption-for-EKS-Kubernetes-Secrets)
1. [**Deny Networking Privileges to Non-allow Listed IAM Roles**](#Deny-Networking-Privileges-to-Non-allow-Listed-IAM-Roles)
1. [**Deny Public Access to RDS Database Endpoints**](#Deny-Public-Access-to-RDS-Database-Endpoints)
1. [**Enable Aqua ECR Vulnerability Scan**](#Scan-Amazon-ECR-Image-with-Aqua-Security)
1. [**Aqua Found High ECR Vulnerabilities**](#Aqua-found-High-Vulnerabilities-for-AWS-ECR)
1. [**Aqua Found Critical ECR Vulnerabilities**](#Aqua-found-Critical-Vulnerabilities-for-AWS-ECR)
1. [**Aqua Found Medium ECR Vulnerabilities**](#Aqua-found-Medium-Vulnerabilities-for-AWS-ECR)

</details>

<details>
  <summary>Tagging</summary>

1. [**Assign Mandatory Tags to Application ELB**](#Assign-Mandatory-Tags-to-Application-ELB)
1. [**Assign Mandatory Tags to Auto-Scaling Groups**](#Assign-Mandatory-Tags-to-Auto-Scaling-Groups)
1. [**Assign Mandatory Tags to Classic ELB**](#Assign-Mandatory-Tags-to-Classic-ELB)
1. [**Assign Mandatory Tags to CloudFront**](#Assign-Mandatory-Tags-to-CloudFront)
1. [**Assign Mandatory Tags to DynamoDB**](#Assign-Mandatory-Tags-to-DynamoDB)
1. [**Assign Mandatory Tags to ECS Cluster**](#Assign-Mandatory-Tags-to-ECS-Cluster)
1. [**Assign Mandatory Tags to ECS Task Definition**](#Assign-Mandatory-Tags-to-ECS-Task-Definition)
1. [**Assign Mandatory Tags to EC2 Instance**](#Assign-Mandatory-Tags-to-EC2-Instance)
1. [**Assign Mandatory Tags to AWS Elastic File System**](#Assign-Mandatory-Tags-to-AWS-Elastic-File-System)
1. [**Assign Mandatory Tags to Elasticache**](#Assign-Mandatory-Tags-to-Elasticache)
1. [**Assign Mandatory Tags to AWS Elastic MapReduce**](#Assign-Mandatory-Tags-to-AWS-Elastic-MapReduce)
1. [**Assign Mandatory Tags to AWS Key Management Services**](#Assign-Mandatory-Tags-to-AWS-Key-Management-Services)
1. [**Assign Mandatory Tags to Lambda Functions**](#Assign-Mandatory-Tags-to-Lambda-Functions)
1. [**Assign Mandatory Tags to RDS Database**](#Assign-Mandatory-Tags-to-RDS-Database)
1. [**Assign Mandatory Tags to Redshift**](#Assign-Mandatory-Tags-to-Redshift)
1. [**Assign Mandatory Tags to S3**](#Assign-Mandatory-Tags-to-S3)
1. [**Assign Mandatory Tags to Network Security Group**](#Assign-Mandatory-Tags-to-Network-Security-Group)
1. [**Assign Mandatory Tags to EBS snapshots**](#Assign-Mandatory-Tags-to-EBS-snapshots)
1. [**Assign Mandatory Tags to Cloud Formation Stacks**](#Assign-Mandatory-Tags-to-Cloud-Formation-Stacks)
1. [**Assign Mandatory Tags to Subnets**](#Assign-Mandatory-Tags-to-Subnets)
1. [**Assign Mandatory Tags to VPNGateway**](#Assign-Mandatory-Tags-to-VPNGateway)
1. [**Assign Mandatory Tags to EBS Volumes**](#Assign-Mandatory-Tags-to-EBS-Volumes)
1. [**Assign Mandatory Tags to VPC**](#Assign-Mandatory-Tags-to-vpc)
1. [**Assign Mandatory Tags to Elastic Search Resources**](#Assign-Mandatory-Tags-to-Elastic-Search-Resources)










 








</details>










































</details>

## Enable MFA for Root User
**Risk:** Critical

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
It is strongly recommended to enable Multi-Factor Authentication (MFA) for the Root Account in an AWS account because the Root Account has the highest level of privileges. MFA is an additional security measure that enhances the protection of user credentials. To authenticate successfully, users must have a registered device that generates a time-sensitive key and knowledge of their credentials, including their user name and password. When a user with MFA enabled signs in to an AWS website, they will be asked to provide their user name, password, and the authentication code generated by their registered AWS MFA device.

**Resolution**<br/>
[Enable the MFA for 'root' account user](https://docs.aws.amazon.com/accounts/latest/reference/root-user-mfa.html)


## Encrypt EBS Volume
**Risk:** Critical

**Target:** Volume

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
To meet security and compliance standards, it is important to ensure that all your Amazon Elastic Block Store (EBS) volumes are encrypted. You can confidently store sensitive, confidential, and critical data on your EBS volumes by enabling encryption. 

**Resolution**<br/>
[Enable EBS Encryption](https://docs.aws.amazon.com/cli/latest/reference/ec2/enable-ebs-encryption-by-default.html)

## Encrypt EFS
**Risk:** Critical

**Target:** Elastic File System

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
It is important to ensure that your Amazon EFS file systems are encrypted to meet security and compliance requirements. This provides transparent encryption of your data as it is being written and decrypted as it is being read, without requiring any extra effort from you or your applications. AWS KMS service manages the encryption keys, so there is no need to establish and maintain a secure key management infrastructure.

Encrypting your EFS file systems is strongly advised to safeguard your data and metadata against unauthorized access and fulfill your organization's data-at-rest encryption compliance requirements.

**Resolution**<br/>
[Encrypt EFS data at rest](https://docs.aws.amazon.com/efs/latest/ug/encryption-at-rest.html)



## Enable CloudTrail for Multi-Region

**Risk:** Medium

**Target:** Account

**Compliance:**

**Description**<br/>
AWS CloudTrail is an AWS service that helps you enable governance, compliance, and operational and risk auditing of your AWS account. Actions taken by a user, role, or an AWS service are recorded as events in CloudTrail. Events include actions taken in the AWS Management Console, AWS Command Line Interface, and AWS SDKs and APIs.

**Resolution**<br/>
[Creating, updating, and managing trails with the AWS Command Line Interface](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail-by-using-the-aws-cli.html)


## Enable Validation for CloudTrail Log File

**Risk:** Medium

**Target:** Cloud Trail

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Enabling validation for CloudTrail log files is essential to maintain data integrity, ensure security, meet compliance requirements, establish accountability, support forensic analysis, and build trust. It helps detect unauthorized changes, comply with regulations, trace actions, and serves as a reliable source of information during security investigations.

**Resolution**<br/>
[Enabling log file integrity validation for CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-enabling.html)


## Encrypt CloudTrail to use Key Management Service Customer Managed Keys

**Risk:** Medium

**Target:** Cloud Trail

**Compliance:**

**Description**<br/>
Encrypting CloudTrail logs with KMS Customer Managed Keys is essential for enhanced security, control over encryption keys, compliance, auditing, key rotation, and granular access control. Using KMS CMKs provides greater protection for log data, ensures adherence to industry regulations, and allows for better key management and access control in AWS environments.

**Resolution**<br/>
[Configure CloudTrail to use SSE KMS](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/encrypting-cloudtrail-log-files-with-aws-kms.html)


## Enable CloudTrail Global Services

**Risk:** Critical

**Target:**  CloudTrail

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
To enhance the security and management of API activity in your AWS cloud account, ensure that your Amazon CloudTrail trails record regional and global events.

**Resolution**<br/>
[Enable CloudTrail Global Services](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html)


## Restrict Internet Access to Security Group with SSH Port 22
**Risk: High**

**Target:** Security Group

**Compliance:**

**Description**<br/>
Restricting internet access to the Security Group with SSH Port 22 enhances security by minimizing potential entry points for unauthorized users, controlling access, reducing the risk of brute force attacks, improving auditing and monitoring, and ensuring compliance with security policies.

**Resolution**<br/>
[Update Security Group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Security Group Public Access to RDP Port 3389
**Risk:** Critical

**Target:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as RDP to port 3389.

**Resolution**<br/>
[Update Security Group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Delete Unused Security Groups 
**Risk:** High

**Target:** Security Group

**Compliance:**

**Description**<br/>
Deleting unused security groups in AWS is important to ensure security and effective management of AWS resources. Unused security groups can pose a security risk if they contain outdated or unnecessary rules or if they are created for temporary purposes and forgotten. They can also clutter the AWS environment and make it challenging to manage security groups effectively. Regularly reviewing and deleting unused security groups is a security best practice to help prevent unauthorized access and ensure AWS resources are secure and well-managed.

**Resolution:**
[Delete unused Security Groups](https://docs.aws.amazon.com/cli/latest/userguide/cli-services-ec2-sg.html#deleting-a-security-group)


## Deny Public Access in Default Security Group

**Risk:** Critical

**Target:** Security Group

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
The default security groups on Amazon EC2 should restrict all inbound public traffic so that users (administrators, resource managers, etc.) are forced to create their security groups using the Principle of Least Privilege (POLP).


**Resolution**<br/>
[Update Default Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html#DefaultSecurityGroup)


## Deny Public Access to EBS Snapshots
**Risk:** Critical

**Target:** Snapshot

**Compliance:** 

**Description**<br/>
AWS EBS volume snapshots should be kept private for optimal data security to avoid the risk of unauthorized data access. Sharing snapshots with external accounts can pose a potential risk, as they can create volumes from it and gain access to sensitive information. It is therefore recommended to restrict public visibility or share them only with specific accounts.

**Resolution**<br/>
[Make the snapshot private](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-modifying-snapshot-permissions.html)


## Deny Public Access to Data Migration Service
**Risk:** Critical

**Target:** Data Migration Service

**Compliance:**

**Description**<br/>
To protect your private data and minimize security risks, it is important to ensure that your Amazon Database Migration Service (DMS) is not publicly accessible from the Internet. As long as both source and target databases are in the same network connected to the instance's VPC through a VPN, VPC peering connection, or AWS Direct Connect dedicated connection, a DMS replication instance should have a private IP address and the Publicly Accessible feature disabled. This helps to ensure that your DMS is not exposed to external threats and keeps your data secure.

**Resolution:**<br/>
[Security in AWS Database Migration Service](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Security.html)


## Deny Public Access to RDS Snapshot
**Risk:** Critical

**Target:** RDS Snapshot

**Compliance:** 

**Description**<br/>
To ensure data security, denying public access to RDS snapshots is essential since they can contain sensitive information, such as database usernames, passwords, and data. Allowing public access could lead to data breaches, theft, or misuse, making controlling access to RDS snapshots necessary. Doing so reduces the risk of unauthorized access or data exposure, thus ensuring the data remains secure. It is crucial to grant access only to those who need it and follow the principle of least privilege while monitoring security measures.

**Resolution**<br/>
[Make the snapshot private](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ShareSnapshot.html#USER_ShareSnapshot.Sharing)





## Encrypt DocumentDB
**Risk:** High

**Target:** DocumentDB

**Compliance:**

**Description**<br/>
Enabling encryption for Amazon DocumentDB clusters protects data at rest from unauthorized access to the underlying storage and meets compliance requirements. It is recommended to activate encryption for your AWS DocumentDB (with MongoDB compatibility) clusters to bolster your data security and meet data-at-rest encryption compliance requirements.  The encryption covers data elements including indexes, logs, replicas, and snapshots, and is managed by the DocumentDB service with minimal impact on performance.

**Resolution**<br/>
[Encrypt DocumentDB](https://docs.aws.amazon.com/documentdb/latest/developerguide/encryption-at-rest.html)


## Encrypt DynamoDB Accelerator(DAX) Cluster
**Risk:** High

**Target:** DAX Cluster

**Compliance:**

**Description**<br/>

Enabling encryption at rest for Amazon DAX cache clusters ensures data protection for security-sensitive DynamoDB applications that have strict data protection requirements by organizational policies, industry, or government regulations. Server-Side Encryption is recommended to encrypt DAX cluster data at rest, including data in the cache, configuration data, and log files, and protect it from unauthorized access to the underlying storage. Enabling Server-Side Encryption integrates with AWS KMS to manage the default encryption key, adds no storage overhead, and has minimal impact on performance without requiring modifications to your applications.

**Resolution**<br/>
[Encrypt data at-rest](https://docs.amazonaws.cn/en_us/amazondynamodb/latest/developerguide/DAXEncryptionAtRest.html)



## Enable VPC Flow Logs for All VPCs
**Risk:** High

**Target:** VPC

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Enabling VPC Flow Logs for all VPCs is important to monitor and analyze network traffic within a VPC environment, investigate security incidents, comply with regulatory requirements related to data protection and security, and improve overall security posture by identifying potential vulnerabilities and taking proactive measures to prevent security threats.

**Resolution**<br/>
[Enable Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)


## Encrypt ElastiCache for Redis Data
**Risk:** Critical

**Target:** ElastiCache

**Compliance:** 

**Description**<br/>
Securing sensitive data stored on Redis clusters and cache storage systems is essential to meet security and compliance requirements and keep Personally Identifiable Information safe. Data encryption helps ensure that unauthorized users cannot access the data, whether it is stored as data at rest or transmitted as data in transit.

ElastiCache for Redis has encryption at rest built-in and also allows for the implementation of customer-managed master keys through AWS Key Management Service (KMS). It is critical to encrypt your AWS ElastiCache Redis clusters to safeguard your information.

**Resolution**<br/>
[Encrypt Data at Rest](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/at-rest-encryption.html)
[Encrypt Data in Transit](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/in-transit-encryption.html)


## Delete Expired ACM Certificates
**Risk:** High

**Target:** ACM Certificate

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
AWS Certificate Manager is a service provided by Amazon that allows for rapidly provisioning, managing, and deploying SSL/TLS certificates with other Amazon services, including CloudFront and ELB.

To follow Amazon Security Best Practices and avoid the deployment of invalid SSL/TLS certificates to Elastic Load Balancing (ELB) and other resources, it is essential to remove any expired certificates managed by AWS Certificate Manager. Otherwise, deploying such certificates can cause front-end errors and harm the credibility of the web application or website behind the ELB.

**Resolution**<br/>
[Delete Certificate](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-delete.html)


## Deny Public Access to EC2 Instances on SSH Port 22
**Risk:** Critical

**Target:** EC2

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
SSH (Secure Shell) port 22 should be restricted for inbound traffic from external IP addresses since unrestricted access could result in banner grabbing or brute force attacks. These risks can be minimized by configuring specific IP addresses for incoming connections.

**Resolution** 
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Public Access to EC2 Instances on Port 8080

**Risk:** Critical

**Target:** EC2

**Compliance:**

**Description**<br/>
Preventing public access to specific ports, including port 8080, can enhance security by decreasing the probability of cyber-attacks, guaranteeing compliance with regulations and standards, decreasing expenses associated with data transfer, and avoiding unintentional disclosure of confidential information. By regulating access to ports, you can decrease your EC2 instance's susceptibility to hacking and minimize the chances of unauthorized entry.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)

## Deny Public Access to EC2 Instances on Port 138

**Risk:** Critical

**Target:** EC2

**Compliance:** 

**Description**<br/>
TCP port 139 and UDP ports 137 and 138 are used for NetBIOS name resolution (i.e., mapping a NetBIOS name to an IP address) by the services such as File and Printer Sharing service running on Microsoft Windows Server OS. Allowing unrestricted NetBIOS access can increase opportunities for malicious activity such as man-in-the-middle attacks (MITM), Denial of Service (DoS) attacks, or BadTunnel exploits. Review the inbound rules of your EC2 security groups that allow unrestricted access (i.e., 0.0.0.0/0) on TCP port 139 and UDP ports 137 and 138. If such rules are found, restrict them to only trusted IP addresses or IP ranges that require it to implement the principle of least privilege and reduce the attack surface. This will ensure that only authorized traffic is allowed access. 

**Resolution:**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Public Access to EC2 Instances on Default SQL Browser Port 1434
 
**Risk:** Critical

**Target:** EC2

**Compliance:**

**Description**<br/>
Allowing all external IP addresses to SQL Browser port 1434 is a security vulnerability and should be avoided. To protect against Denial of Service, Buffer Overflow, and SQL Injection attacks, public access to the SQL server should be blocked, and only inbound traffic from specific IP addresses should be allowed for port 1434.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Public Access to EC2 Instances on Default PostgreSQL Port 5432

**Risk:** Critical

**Compliance:**

**Target:** EC2

**Description**<br/>
Denying public access to EC2 instances on default PostgreSQL port 5432 can enhance your environment's security. Allowing public internet access to this port can lead to various security threats, including brute-force attacks, SQL injection attacks, and unauthorized data breaches. By restricting public access to this port and using security groups to limit access to trusted IP addresses or specific security groups, you can prevent unauthorized access to your database and reduce the risk of data loss or corruption.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Public Access to EC2 Instances on Port 3389

**Risk:** Critical

**Target:** [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)<br/>

**Compliance:**

**Description**<br/>
To implement the principle of least privilege and reduce the likelihood of a security breach, it is important to review your EC2 security groups for inbound rules that permit unrestricted access (i.e., 0.0.0.0/0 or ::/0) to TCP port 3389. TCP port 3389 is used for secure remote GUI login to Microsoft servers by connecting an RDP (Remote Desktop Protocol) client application with an RDP server. Allowing unrestricted RDP access can increase the potential for malicious activity, such as hacking, man-in-the-middle attacks (MITM), and Pass-the-Hash (PtH) attacks. To mitigate these risks, restrict access to only the IP addresses that require it by modifying your security group's inbound rules.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Public Access to EC2 Instances on Port 80
**Risk:** Critical

**Target:** EC2

**Compliance:** 

**Description**<br/>
To implement the principle of least privilege and minimize the risk of a security breach, it's crucial to review the inbound rules in your EC2 security groups for TCP port 80 and ensure that only the necessary IP addresses are granted access. Allowing unrestricted HTTP access can lead to various malicious activities, including hacking, denial-of-service (DoS) attacks, and data loss. Therefore, it's advisable to update your security groups' inbound configuration to restrict HTTP access to specific entities, such as IP addresses or IP ranges.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Public Access to EC2 Instances on Default MySQL Port 3306 

**Risk:** Critical

**Target:** EC2

**Compliance:** 

**Description**<br/>
Allowing all external IP addresses to MySQL Browser port 3306 is a security vulnerability and should be avoided. To protect against Denial of Service, Buffer Overflow, and SQL Injection attacks, public access to the SQL server should be blocked, and only inbound traffic from specific IP addresses should be allowed for port 3306. 

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Public Access to Ports on EC2 Instances
**Risk:** Critical

**Target:** EC2

**Compliance:** 

**Description**<br/>
EC2 instances can be vulnerable to network attacks due to their open ports. One way to address this vulnerability is by configuring security groups on EC2 instances to restrict inbound traffic based on specific rules, such as allowing traffic from specific IP addresses.

**Resolution:**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Public Access to Redshift Attached Security Group
**Risk:** Critical

**Target:** Redshift

**Compliance:** 

**Description**<br/>
Amazon Redshift clusters can be accessed through different methods, including the internet, EC2 Instances outside the VPC through VPN, bastion hosts in the public subnet, or the Publicly Accessible option. The Publicly Accessible option allows Redshift clusters to be fully accessible outside the VPC while disabling it can prevent external access. Allowing public access to Redshift clusters can increase the risk of malicious activities such as SQL injections or DDoS attacks, so evaluating the security implications and implementing security measures like network security and encryption methods is essential.

**Resolution**<br/>
[Update Security Group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Security Group Public Access on Memcached Port 11211 
**Risk:** Critical

**Target:** Security Group

**Compliance:**

**Description**<br/>
Memcached is an open-source, high-performance, distributed memory object caching system that helps optimize dynamic websites and web applications by reducing database load.

Allowing unrestricted inbound access on TCP and/or UDP port 11211 (Memcached) to your Amazon EC2 instances can increase the risk of malicious activities such as DDoS amplification attacks, which can significantly impact the health and stability of your web services and applications.

To protect the Memcached cache server instances associated with your EC2 security groups and reduce the attack surface, check your Amazon EC2 security groups for inbound rules that allow unrestricted access (i.e., 0.0.0.0/0 or::/0) on TCP and/or UDP port 11211.

**Resolution**<br/>
[Update EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Deny Security Group Public Access on Redis Port 6379
**Risk:** Critical

**Target:** Security Group

**Compliance:**

**Description**<br/>
Redis is an open-source, in-memory data structure store commonly used as a database, cache server, and message broker.
To prevent malicious activities such as cross-site scripting, remote code execution, and crypto-jacking attacks, it is important to restrict inbound access to TCP port 6379 (Redis) on your Amazon EC2 instances. 

The security groups associated with your Redis cache server instances should be configured to limit communication to only those hosts or networks that require legitimate access. It is crucial to check your Amazon EC2 security groups for inbound rules that allow unrestricted access (i.e., 0.0.0.0/0 or::/0) on TCP port 6379 to minimize the risk of security breaches.


**Resolution**<br/>
[Update your Security Group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Set the Rotation Period of IAM Access Keys to 90 Days
**Risk:** High

**Target:** IAM User

**Description**<br/>
Updating Identity and Access Management (IAM) credentials periodically significantly lowers the probability of an undetected compromised access key is used to access parts of your AWS account. Make sure to rotate all IAM user access keys monthly, reducing the risk of unintentional exposure and safeguarding your AWS resources from unauthorized access.

**Resolution**<br/>
[Rotate your keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_RotateAccessKey)


## Deny Full Administrative Privileges to Customer Managed IAM Policy
**Risk:** High

**Target:** IAM Policy

**Compliance:** IAM Policy

**Description**<br/>
To secure AWS cloud resources, it's important to set IAM policies with the minimum permissions required and gradually add more as needed instead of starting with full administrative privileges. This helps to restrict access and prevent undesired actions. IAM policies that provide full administrative privileges should be avoided to prevent potential attacks. It's recommended to use the Principle of Least Privilege by creating and using IAM policies that provide the minimum set of actions required for task completion to ensure the security and privacy of AWS cloud resources.

**Resolution**<br/>
[Update the customer-managed policy to revoke access](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-edit.html#edit-managed-policy-console)

## Detach Any Customer-Managed Policy with Full Access from IAM Role

**Risk:** Medium

**Target:** IAM Role

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
By detaching customer-managed policies with full access from IAM roles and adhering to the Principle of Least Privilege, you can enhance security, compliance, access control, and auditing while minimizing the impact of human errors. This practice involves granting only necessary actions for tasks, thus minimizing AWS cloud resource permissions, reducing risks, and protecting your resources from unwanted actions.

**Resolution**<br/>
[Detach policy from role](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html)

## Detach Any Customer-Managed Policy with Full Access from IAM User

**Risk:** Medium

**Target:** IAM User

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
By detaching customer-managed policies with full access from IAM users and adhering to the Principle of Least Privilege, you can enhance security, compliance, access control, and auditing while minimizing the impact of human errors. This practice involves granting only necessary actions for tasks, thus minimizing AWS cloud resource permissions, reducing risks, and protecting your resources from unwanted actions.

**Resolution**<br/>
[Detach policy from user or group](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html)

## Configure Dedicated IAM Role for AWS Support Access

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring a dedicated IAM role for AWS Support access is important for maintaining security, enabling efficient troubleshooting, and ensuring proper access control. By creating a specific role for AWS Support, you can grant the necessary permissions for support personnel to resolve issues, while adhering to the Principle of Least Privilege and preventing unauthorized access to your AWS resources.

**Resolution**<br/>
[Manage access to AWS Support Center](https://docs.aws.amazon.com/awssupport/latest/user/accessing-support.html)<br/>


## Enable Hardware MFA for Root Account
**Risk:** High

**Target:** Account

**Compliance:** CIS Google Cloud Platform Foundation Benchmark v1.3.0

**Description**<br/>
Enabling Hardware MFA for the root account adds an extra layer of security to protect the AWS account against unauthorized access. Hardware MFA devices provide an added level of security by generating a unique code that needs to be entered alongside the password. Using a hardware device for MFA reduces the risk of unauthorized access in case of a password compromise. It is strongly recommended to enable MFA for the root account and use hardware devices, which are considered more secure than other MFA options.

**Resolution**<br/>
[Install and configure a hardware MFA device for the root account](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_enable_physical.html)

## Use Single Access Key for IAM User

**Risk:** Medium

**Target:** IAM User

**Compliance:**

**Description**<br/>
Using a single access key for an IAM user is not a recommended best practice, as it can compromise security. However, organizations might use a single access key for simplified management, limited use cases, or small-scale environments. It is crucial to weigh the trade-offs and risks of using a single access key and determine if it suits a specific use case.

**Resolution**<br/>
[Update to make the key inactive or delete the access keys which are no longer used](https://aws.amazon.com/blogs/security/how-to-find-update-access-keys-password-mfa-aws-management-console/)

## Delete Expired IAM Certificates
**Risk:** Medium

**Target:** IAM Certificate

**Compliance:**

**Description**<br/>
Deleting expired IAM certificates is essential for security, resource optimization, compliance, maintaining trust, and reducing confusion. By removing outdated certificates, you minimize security risks, simplify management, adhere to industry regulations, and ensure that only valid certificates are used within your AWS environment.

**Resolution**<br/>
[Remove the expired IAM certificates](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_server-certs.html#delete-server-certificate)


## Remove Root User Account Access Key

**Risk:** Medium

**Target:** Account

**Compliance:**

**Description**<br/>
Removing the root user account access key in AWS is essential for security, following the principle of least privilege, separation of duties, auditing, monitoring, and compliance. Using IAM users and roles helps mitigate the risk of unauthorized access, human error, and insider threats while simplifying access management and meeting regulatory requirements.

**Resolution**<br/>
[Delete Account access keys for Root user](https://docs.aws.amazon.com/general/latest/gr/aws-access-keys-best-practices.html)<br/>

## Configure Log Metric Filter and Alarm for Unauthorized API Calls

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for unauthorized API calls is crucial for improving security, compliance, operational visibility, and incident response capabilities. It helps detect potential security threats, ensures compliance, provides insights, enables proactive alerts, and aids incident response. Overall, it is a best practice for safeguarding systems and data from unauthorized access, meeting compliance requirements, identifying operational anomalies, and responding to security incidents effectively.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>


## Configure Log Metric Filter and Alarm for Management Console Sign in Without MFA

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for management console sign-in without multi-factor authentication (MFA) is essential for enhancing security, ensuring compliance, gaining operational visibility and enabling prompt incident response in your AWS environment. It helps detect unauthorized access attempts, demonstrate compliance, identify user behavior anomalies, and facilitate timely responses to security incidents. By monitoring and alerting on management console sign-in without MFA, you can proactively protect your AWS resources and data by enforcing an additional layer of authentication.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for Root Account Usage

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for root account usage in AWS is crucial for security, compliance, operational visibility, and incident response. It helps detect unauthorized activities, demonstrate compliance, gain insights into root account usage, and aid incident response efforts. Monitoring root account usage is a critical security best practice. It can help organizations protect their AWS resources from unauthorized access or misuse, comply with regulatory requirements, gain visibility into privileged account activities, and enable effective incident response.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for IAM Policy Changes

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for IAM policy changes is essential for effective monitoring, heightened security, detecting unauthorized activity, maintaining compliance, and ensuring accountability, all of which contribute to a secure and well-managed AWS environment.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for CloudTrail Configuration Changes

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for CloudTrail configuration changes is crucial for improved monitoring, enhanced security, compliance adherence, efficient troubleshooting, and increased accountability, contributing to a robust and well-managed AWS environment.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for AWS Management Console Authentication Failures

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for AWS Management Console authentication failures is crucial for maintaining security, compliance, operational efficiency, and cost optimization in your AWS environment. It helps you detect potential security breaches, meet compliance requirements, troubleshoot operational issues, and prevent misuse of AWS resources. Proactive monitoring and alerting on authentication failures enable early detection and response to potential incidents, ensuring the integrity and availability of your AWS resources and data.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for Disabling or Scheduled Deletion of Customer-Created CMKs

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for disabling or scheduled deletion of customer-created CMKs is vital for effective monitoring, increased security, ensuring compliance, timely troubleshooting, and maintaining accountability, which helps safeguard and manage cryptographic keys within your AWS environment.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for S3 Bucket Policy Changes

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for S3 bucket policy changes is important for enhancing security, compliance, operational visibility, and incident response capabilities. It helps detect unauthorized changes to S3 bucket policies in real time, ensures compliance with regulations, provides operational insights, enables proactive alerting, and aids in incident response activities. Overall, it is a best practice for protecting S3 data assets.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>


## Configure Log Metric Filter and Alarm for AWS Config Configuration Changes

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for AWS Config changes promotes real-time monitoring, improved security, compliance, faster troubleshooting, and accountability, helping you maintain a secure and well-managed AWS environment.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>


## Configure Log Metric Filter and Alarm for Security Group Changes

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for security group changes is crucial for maintaining security, compliance, operational visibility, and incident response capabilities in AWS. It helps detect unauthorized changes, ensures compliance, provides insights, enables proactive alerts, and aids incident response. Overall, it is a best practice for securing AWS resources and preventing security breaches.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for NACL Changes

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for Network Access Control List (NACL) changes in AWS is essential for enhancing security, ensuring compliance, gaining operational visibility, and improving change management. It helps detect unauthorized changes, demonstrate compliance, troubleshoot networking issues, and ensure network configuration governance. By monitoring and alerting on NACL changes, you can promptly detect and respond to potential security vulnerabilities, track changes, and maintain a secure and compliant AWS environment.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for Changes to Network Gateways

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for changes to network gateways in AWS is important for enhancing security, ensuring compliance, gaining operational visibility, and improving change management. It helps detect unauthorized changes, demonstrate compliance, troubleshoot networking issues, and ensure network configuration governance. By monitoring and alerting on changes to network gateways, you can promptly detect and respond to potential security vulnerabilities, track changes, and maintain a secure and compliant AWS networking environment.

**Resolution**<br/>
[Configure CloudTrail to deliver log files from multiple regions](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/receive-cloudtrail-log-files-from-multiple-regions.html)<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>

## Configure Log Metric Filter and Alarm for Route Table Changes

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for route table changes in AWS is crucial for enhancing security, operational visibility, change management, and compliance. It helps detect unauthorized changes, provides insights into network configurations, establishes effective change management practices, and ensures compliance with security best practices and regulatory requirements. Monitoring and alerting on route table changes can aid in troubleshooting, network security, and compliance audits.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>



## Configure Log Metric Filter and Alarm for VPC Changes

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for VPC changes is essential for improving security, compliance, operational visibility, and incident response in AWS environments. It helps detect unauthorized changes, ensures compliance, provides insights, enables proactive alerting, and aids in incident response. Overall, it is a best practice for maintaining the security and integrity of VPCs, meeting compliance requirements, identifying operational issues, and responding to security incidents effectively.

**Resolution**<br/>
[Configure alarms for CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)<br/>


## Configure Log Metric Filter and Alarm for AWS Organizations Changes

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Configuring log metric filters and alarms for AWS Organizations changes is essential for effective monitoring, heightened security, compliance, efficient troubleshooting, and accountability, ultimately contributing to a secure and well-managed multi-account AWS environment.

**Resolution**<br/>
[Using Amazon CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)<br/>


## Enable AWS Security Hub

**Risk:** Medium

**Target:** Account

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Enabling AWS Security Hub enhances your security posture by centralizing security monitoring, automating compliance checks, integrating threat detection, offering customizable insights, and continuously monitoring your AWS environment.

**Resolution**<br/>
[Setting up AWS Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-settingup.html)


## Enable EMR Data Encryption
**Risk:** Critical

**Target:** Elastic Map Reduce

**Compliance:** 

**Description**<br/>
Encryption of production data is essential to prevent unauthorized access and comply with data security regulations. AWS EMR clusters must be encrypted to secure data at rest and in transit. Data encryption prevents unauthorized users from accessing sensitive data stored on EMR clusters and related data storage systems.

**Resolution**<br/>
[Encrypt data at rest and in transit](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-data-encryption.html)


## Deny Public Access to RDS Database

**Risk:** Critical

**Target:** RDS DB

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
To protect your RDS database instances from unauthorized access and mitigate security risks, disable the Publicly Accessible flag and update the associated VPC security group to disallow unrestricted access (0.0.0.0/0). This will prevent malicious activities such as brute force attacks, PostgreSQL injections, or DoS/DDoS attacks.

**Resolution**<br/>
[Deny Public Access](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html#USER_VPC.Hiding)


## Enable IAM Password Policy
**Risk:** Critical

**Target:** Account

**Compliance:** 

**Description**<br/>
To maintain the security of your AWS account, it's crucial to enforce strong password policies, including password strength, pattern, and rotation. A strong password policy can significantly decrease the risk of password-guessing and brute-force attacks. It's essential to ensure that all AWS IAM users use a strong password policy specifying password requirements, such as minimum length, expiration date, and whether a specific pattern is necessary. By doing this, you can ensure that your account is well-protected against potential security breaches. 

**Resolution**<br/>
[Setup password policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_account-policy.html)


## Deny Administrative Permissions to Lambda Functions
**Risk:** High

**Target:** Lambda

**Compliance:**

**Description**<br/>
Denying administrative permissions to Lambda functions is crucial for adhering to the principle of least privilege, enhancing security, meeting compliance standards, improving auditability, and maintaining system stability. Limiting permissions reduces the risk of unauthorized actions, data breaches, and unintended changes while simplifying monitoring and ensuring regulatory compliance. 

**Resolution**<br/>
[Update Lambda Permissions](https://docs.aws.amazon.com/lambda/latest/dg/lambda-permissions.html)



## Restrict Internet Access to Application ELB 
**Risk:**  Critical

**Target:** App ELB

**Compliance:**

**Description**<br/>
The security of a publicly accessible load balancer can be compromised by brute-force login attempts, potentially leading to data leaks or loss. To reduce security risks, it is important to prevent unauthorized access attempts. To restrict internet access to the application ELB, you can disable the 'Publicly Accessible' flag for the database and update the security group associated with the instance in the VPC

**Resolution**<br/>
[Configure Internal-Only ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html)


## Enable CLB Secure Listener
**Risk:** Critical

**Target:** Classic ELB

**Compliance:**

**Description**<br/>
Configuring your Amazon Classic Load Balancer listeners to use HTTPS or SSL encryption provides security for sensitive information transmitted between clients and the load balancer, authentication, meets regulatory requirements, and improves the user experience by avoiding browser warnings.

**Resolution**<br/>
[Secure Listener](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-add-or-delete-listeners.html)


## Encrypt OpenSearch Data at Rest
**Risk:** Critical

**Target:** Elasticsearch

**Compliance:**

**Description**<br/>
It is crucial to enable encryption at rest to ensure the security and privacy of your sensitive data stored on Amazon Elasticsearch (ES) domains and their storage systems. This way, unauthorized access to the data is prevented. Utilizing this feature does not require any application changes, as Amazon Elasticsearch automatically handles encryption and decryption processes.

**Resolution**<br/>
[Encrypt OpenSearch data at rest](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/encryption-at-rest.html)


## Encrypt OpenSearch Data in Transit
**Risk:** High

**Target:** ElasticSearch


**Compliance:**

**Description**<br/>
Encrypting OpenSearch data in transit should be considered a best practice for ensuring the security and privacy of data. It helps to ensure the security and integrity of data while it is being transferred between nodes in a distributed system. Without encryption, data can be vulnerable to interception, modification, or tampering during transmission. Encrypting data in transit adds an extra layer of security and safeguards sensitive information from unauthorized access or data breaches. This is especially crucial when dealing with sensitive or confidential data, such as financial or personal information.

**Resolution**<br/>
[Encrypt OpenSearch data in transit](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ntn.html)


## Encrypt OpenSearch Using KMS CMK

**Risk:** Critical

**Target:** ElasticSearch

**Compliance:**

**Description**<br/>
The AWS KMS service provides a convenient way to create, rotate, disable, and monitor the encryption keys for your ElasticSearch domains using CMKs. Using KMS Customer Master Keys instead of the default AWS-managed keys for your Amazon ElasticSearch domains provides a more secure and controlled encryption and decryption process for data-at-rest and helps you meet compliance requirements. When protecting your ElasticSearch domains and their storage systems using your own KMS Customer Master Keys, you have complete control over who can access the cluster's data using these keys.

**Resolution**<br/>
[Create Customer Managed Key](https://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html)


## Encrypt EFS Using Customer-Managed Keys

**Risk:** High

**Target:** Elastic File System

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Using your own KMS CMK customer-managed keys to encrypt Amazon EFS file systems data and metadata provides complete control over who can access the data, including the system metadata. With the AWS KMS service, you can easily create, rotate, disable, and audit CMK encryption keys for your file systems. It is recommended to use KMS CMK customer-managed keys for Amazon EFS file system encryption instead of AWS-managed keys to have greater control over the data-at-rest encryption/decryption process.

**Resolution**<br/>
[Create Customer Managed Key](https://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html)

## Encrypt S3 Buckets at Rest

**Risk:** High

**Target:** S3 

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Enable encryption at rest for Amazon S3 buckets to protect sensitive content using AWS S3-managed or KMS-managed keys. Implement encryption at both the bucket and object levels to defend against unauthorized access and ensure secure data storage and retrieval.

**Resolution**<br/>
[Enable encryption for S3 buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-encryption.html)

## Deny HTTP Requests to S3 Bucket
**Risk:** High

**Target:** S3

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Denying HTTP requests to S3 buckets is crucial for enhancing security, data privacy, compliance, and data integrity while promoting industry best practices. By using encrypted protocols like HTTPS instead of HTTP, you protect data during transmission, ensure regulatory compliance, and maintain data integrity.

**Resolution**<br/>
[Create a bucket policy that explicitly denies access when SecureTransport:false](https://aws.amazon.com/premiumsupport/knowledge-center/s3-bucket-policy-for-config-rule/)

## Enable MFA Delete on S3 Bucket
**Risk:** Low

**Target:** S3

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Enabling MFA (Multi-Factor Authentication) Delete on an S3 bucket can enhance security by adding an extra layer of authentication, ensuring compliance with regulations such as PCI DSS, protecting against data loss, and providing control over the deletion process.

**Resolution**<br/>
[Configuring MFA delete](https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiFactorAuthenticationDelete.html)


## Enable S3 Bucket Object-Level Logging for Read Events

**Risk:** **medium**

**Target:** S3 Bucket

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Enabling S3 bucket object-level logging for read events is important for security, compliance, and forensic analysis. Logging read events for S3 objects allows you to track access to your data, detect unauthorized access or suspicious activity, and investigate potential security incidents. It can also help you meet regulatory requirements and support forensic analysis during a security breach.

**Resolution**<br/>
[Configure Object-level logging for S3 bucket read events](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/enable-cloudtrail-events.html)

## Enable S3 Bucket Object-Level Logging for Write Events

**Risk:** **medium**

**Target:** S3 Bucket

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Enabling S3 bucket object-level logging for write events is important for security, data integrity, compliance, forensic analysis, and following best practices. It helps you track changes to your data, detect potential security threats, ensure data authenticity, meet regulatory requirements, and follow recommended security practices.

**Resolution**<br/>
[Configure Object-level logging for S3 bucket write events](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/enable-cloudtrail-events.html)


## Assign Standard Region to AWS Subnet

**Risk:** Low

**Target:** Subnet

**Compliance:**

**Description**<br/>
Assigning a standard region to an AWS subnet is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, disaster recovery and availability, and network traffic optimization. By choosing a region closest to your users and replicating your subnet across multiple regions, you can reduce latency, ensure data compliance, and maintain subnet availability. Using a standard region can simplify management, optimize network traffic, and make maintaining and scaling your subnet easier over time.  If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**<br/>
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Clean Up Unused ELB

**Risk:** High

**Target:**  Classic ELB

**Compliance:**

**Description**<br/>
Cleaning up unused Elastic Load Balancers (ELBs) can result in cost savings, resource optimization, improved performance, simplified management, improved security, and free up resources for other applications. By removing unused ELBs, you can save money, prevent conflicts, simplify your infrastructure, improve security, and optimize your AWS usage.

**Resolution:**
[Delete ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-delete.html)

## Delete Unused EBS Volumes

**Risk:** High

**Target:** Volume

**Compliance:**

**Description**<br/>
Deleting unused Elastic Block Store (EBS) volumes can result in cost savings, resource optimization, improved security, simplified maintenance, and compliance with regulatory requirements. By removing unused volumes, you can save money, decrease your attack surface, simplify maintenance, meet compliance requirements, and optimize your AWS usage.

**Resolution:**
[Delete EBS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-deleting-volume.html)


##  Delete Unused Elastic IPs

**Risk:** High 

**Target:** ElasticIP

**Compliance:**

**Description**<br/>
Deleting unused Elastic IPs can result in cost savings, resource optimization, simplified management, improved security, and compliance with regulatory requirements. By removing unused Elastic IPs, you can save money, reduce the complexity of your infrastructure, improve security, meet compliance requirements, and optimize your AWS usage.

**Resolution:**
[Disassociate an ElasticIP](https://docs.aws.amazon.com/cli/latest/reference/ec2/disassociate-address.html)

## Restrict Inbound Traffic on Remote Server Administration Port 22
**Risk:** High 

**Target:** Network ACL

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Restricting inbound traffic on port 22 is crucial for enhancing security, adhering to the principle of least privilege, preventing brute-force and MITM attacks, and improving auditability. This practice ensures only trusted IPs have access, protects your servers from unauthorized access, and simplifies security audits.

**Resolution:**
[Update or delete the inbound rules to deny the unrestricted inbound traffic](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html#Rules)

## Restrict Inbound Traffic on Remote Server Administration Port 3389
**Risk:** High 

**Target:** Network ACL

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Ensure Amazon VPC NACLs restrict inbound traffic on TCP ports 22 (SSH) and 3389 (RDP) to trusted IPs or IP ranges, implementing the Principle of Least Privilege and minimizing attack surfaces. Exposing these ports to the internet increases the risk of malicious activities; therefore, limit access to known and trusted IP addresses.

**Resolution:**
[Update or delete the inbound rules to deny the unrestricted inbound traffic](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html#Rules)



## Delete DNS Entry that points to missing EIP
**Risk:** High 

**Target:** [Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

**Description**<br/>
To protect domains/subdomains delete DNS records that are no longer in use.

**Resolution:**
[Working with records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/rrsets-working-with.html)
[Deleting records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-deleting.html)


## Encrypt Comprehend Analysis Results

**Risk:** medium

**Target:** AWS Comprehend

**Compliance:** 

**Description**<br/>
Encrypting Comprehend Analysis results is essential to safeguard sensitive information, maintain privacy, ensure data integrity, comply with regulations, prevent data breaches, and build trust. Encryption protects data from unauthorized access, tampering, and theft, helping organizations adhere to industry standards and maintain a positive reputation.

**Resolution:**
[Enable Encryption](https://docs.aws.amazon.com/comprehend/latest/dg/kms-in-comprehend.html)


## Unused ElasticIP
**Risk:** High

**Target:** [ElasticIP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)

**Description**<br/>
Cleaning up unused ElasticIP saves money and prevents misuse.

**Resolution:**
[Disassociate an ElasticIP](https://docs.aws.amazon.com/cli/latest/reference/ec2/disassociate-address.html)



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

## Check for Underutilized Amazon EBS Volumes
**Risk:** High

**Target:** Volume

**Compliance:**

**Description**<br/>
Deleting unused Elastic Block Store (EBS) volumes can result in cost savings, improved security, simplified maintenance, and compliance with regulatory requirements. By removing unused volumes, you can reduce costs, decrease your attack surface, simplify maintenance, and meet compliance requirements.

**Resolution:**
[Amazon EBS volumes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volumes.html)

## Check for Underutilized EC2 Instances
**Risk:** High

**Target:** EC2

**Compliance:**

**Description**<br/>
Downsizing underutilized EC2 instances can result in cost savings, resource optimization, improved performance, and better scalability. By paying only for the needed resources, you can free up CPU, memory, and storage, improve the performance of other applications, and allocate resources more efficiently.

**Resolution:**
[Optimizing your cost with Rightsizing Recommendations] (https://docs.aws.amazon.com/cost-management/latest/userguide/ce-rightsizing.html)


## Update Amazon EC2 Instances Generation
**Risk:** High

**Target:** Cost

**Description**<br/>
Latest generation has multiple advantages over previous generation such as better hardware, lower costs and better HVM.

**Resolution:**
Upgrade your previous generation Amazon EC2 instances to their latest generation

## Enable Envelope Encryption for EKS Kubernetes Secrets
**Risk:** Critical

**Target:** Elastic Kubernetes Service

**Compliance:** CIS Amazon Elastic Kubernetes Service (EKS) Benchmark v1.1.0

**Description**<br/>
To ensure that your secrets stored in Amazon Elastic Kubernetes Service (EKS) meet security and compliance requirements, you can use AWS Key Management Service (KMS) keys to provide envelope encryption. Implementing envelope encryption of Kubernetes secrets is a security best practice for applications that handle sensitive and confidential data.

To set this up, you must create your AWS KMS Customer Master Key (CMK) and link it to your Amazon EKS cluster. When you store secrets using the Kubernetes secrets API, they will first be encrypted using a data encryption key generated by Kubernetes and then further encrypted with the connected KMS CMK. This additional layer of encryption helps to protect your secrets and meet security and compliance requirements.

**Resolution:**
[Encrypt Secrets](https://docs.aws.amazon.com/eks/latest/userguide/enable-kms.html)

## Disable Public Access to EKS Cluster Endpoint
**Risk:** High

**Target:** Elastic Kubernetes Service

**Compliance:** CIS Amazon Elastic Kubernetes Service(EKS) Benchmark v1.1.0 PDF

**Description**<br/>
To control access to the managed Kubernetes API server created by Amazon EKS, it is important to use AWS IAM and Kubernetes RBAC to regulate access to the public API server endpoint. Keeping the Kubernetes API server private is recommended to enhance the cluster's security and to allow communication between worker nodes and APIs within the VPC. In situations where public access is necessary, limiting the IP addresses that can access the API server from the internet can help reduce the potential attack surface.

**Resolution:**
[Disable public accessibility of EKS cluster endpoint](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html)


## Enable Control Plane Logs for EKS
**Risk:** High

**Target:** Elastic Kubernetes Service

**Compliance:** CIS Amazon Elastic Kubernetes Service (EKS) Benchmark v1.1.0 PDF

**Description**<br/>
Control plane logs can help identify cluster creation, authentication, authorization, and scheduling issues. They can also help detect security breaches and compliance violations by tracking unauthorized access attempts, changes to permissions, and other activities. Enabling control plane logs for Amazon Elastic Kubernetes Service (EKS) is crucial because it provides visibility into the cluster's control plane activity, making diagnosing and troubleshooting issues easier. In addition, control plane logs are required for auditing and compliance purposes, as they provide a detailed record of the actions taken in the cluster.

**Resolution:**
[Enable EKS control plane logging for Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/control-plane-logs.html)

## Update EKS Cluster Version to Latest
**Risk:** High

**Target:**  Elastic Kubernetes Service

**Compliance:**

**Description**<br/>
Updating the EKS cluster version to the latest is crucial to ensure that the cluster benefits from the latest features and security updates. Running outdated EKS cluster versions may expose the cluster to vulnerabilities and potential attacks, as older versions may not have the latest patches and bug fixes. Therefore, updating the EKS cluster version to the latest version helps ensure the stability, security, and efficiency of the cluster.

**Resolution:**
[Update the Kubernetes version](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)

## Disable All Inbound Traffic for EKS Cluster Other than TCP Port 443
**Risk:** High

**Target:** Elastic Kubernetes Service

**Compliance:**

**Description**<br/>
To improve the security of an EKS cluster, it's advisable to disable all inbound traffic except for TCP port 443. This practice helps protect against network-based attacks, limits access to authorized users, ensures confidentiality through SSL/TLS encryption, and facilitates compliance with applicable regulations.

**Resolution:**
[Allow access only on TCP port 443 by updating the Security groups associated with AWS EKS cluster](https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html)

## Delete AWS RDS DB Instances Running in Idle Mode
**Risk:** High

**Target:** RDS DB

**Compliance:**

**Description**<br/>
Deleting AWS RDS DB instances running in idle mode can lead to cost savings, improved security, simplified maintenance, and better compliance with regulatory requirements. It can help optimize your AWS usage and reduce your attack surface, and ensure that your database is up-to-date and free from vulnerabilities.

**Resolution:**
[Deleting a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html)

## Check for Underutilized Amazon Redshift Clusters

**Risk:** High

**Target:** Redshift

**Compliance:**

**Description**<br/>
Downsizing underused Amazon Redshift clusters can result in cost savings, resource optimization, improved performance, and better scalability. By paying only for the needed resources, you can free up CPU, memory, and storage, improve the performance of other applications, and allocate resources more efficiently.

**Resolution:**
[Amazon Redshift clusters](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-clusters.html)

## Enable RDS Auto Minor Version Upgrade

**Risk:** Medium

**Target:** RDS DB

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description**<br/>
Enabling RDS Auto Minor Version Upgrade is important for maintaining security, improving performance, simplifying maintenance, ensuring compliance, maintaining high availability, and reducing technical debt. Automating the update process ensures your database instances are regularly patched with the latest security updates and performance enhancements while minimizing administrative overhead and downtime.

**Resolution**
[Set AutoUpgrade to true](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.Upgrading.html#USER_UpgradeDBInstance.Upgrading.AutoMinorVersionUpgrades)

## Encrypt Athena Query Results

**Risk:** High

**Target:** AWS Athena

**Compliance:**

**Description**

AWS Athena is an interactive query service that allows you to analyze data in Amazon S3 using standard SQL. While data in transit between Amazon Athena and S3 is encrypted by default using SSL/TLS, query results are not encrypted at rest by default. To ensure the security of your data and meet compliance requirements, it is recommended to enable encryption at rest for Athena query results stored in S3. AWS Athena offers different S3 encryption options including SSE-S3, SSE-KMS, and CSE-KMS, to add an extra layer of security to your data.

**Resolution**

[Encrypting Athena query results stored in Amazon S3](https://docs.aws.amazon.com/athena/latest/ug/encrypting-query-results-stored-in-s3.html)


## Assign Mandatory Tags to ECS Task Definition
**Risk:** High

**Target:** ECS Task Definition

**Compliance:**

**Description**
Assigning mandatory tags to ECS Task Definition can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Tagging your Amazon ECS resources](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-using-tags.html)

## Assign Standard Region to Security Groups

**Risk:** Low

**Target:** Security Groups

**Compliance:**

**Description**
Assigning standard regions to security groups in AWS is a best practice that can provide several benefits, including improved security, compliance with regulations, simplified management, and disaster recovery and availability. Using a standard region, you can ensure that your security policies are consistently applied to your instances and comply with regional data processing requirements. Using a standard region can simplify management and make maintaining and scaling your security groups easier over time.  If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign User Permission Only through IAM Groups

**Risk:** Medium

**Target:** IAM User

**Compliance:**

**Description**
Assigning user permissions through IAM groups simplifies management, promotes consistency, improves scalability, enhances security, and eases auditing of access control in your AWS environment, streamlining the application of the Principle of Least Privilege.

**Resolution**
[Adding and removing users in an IAM user group](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups_manage_add-remove-users.html)


## Assign Standard Region to VPC Resource

**Risk:** Low

**Target:** VPC

**Compliance:**

**Description**
Assigning a standard region to VPC resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your VPC resource across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Deny Public Access to any Port

**Risk:** Critical

**Target:** Security Group

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description:** To protect against attackers who use brute force methods to gain access to Amazon EC2 instances, it is important to ensure that the associated security groups do not allow unrestricted access (i.e., 0.0.0.0/0 or::/0) on uncommon ports. Uncommon ports are any TCP/UDP ports not included in the commonly used service ports such as HTTP, HTTPS, FTP, SSH, Telnet, DNS, RDP, SMTP, MySQL, PostgreSQL, Oracle Database, SQL Server, RPC, and SMB/CIFS. Allowing unrestricted inbound access to EC2 instances on uncommon ports can increase the risk of malicious activities such as hacking, data capture, and Denial-of-Service attacks.

**Resolution:** [Work with Security Groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)

## Encrypt EBS Volume Using Customer-Managed Keys

**Risk:** Critical

**Target:** Volume

**Compliance:**

**Description:** Use customer-managed Customer Master Keys (CMKs) instead of AWS-managed keys for Amazon EBS volumes for complete control of encryption and decryption. Once CMK-based encryption is enabled, it secures Amazon EBS volumes, volume snapshots, and disk I/O.

Resolution: [EBS Encryption](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSEncryption.html)


## Restrict EC2 RunInstance Privilege to Non-allow Listed IAM Role

**Risk:** Critical

**Target:** IAM Role

**Compliance:**

**Description**
To enhance the security of your AWS infrastructure, it is recommended to restrict the "RunInstances" privilege for Amazon Elastic Compute Cloud (EC2) instances to non-allow listed IAM roles only. This way, you can ensure that only authorized IAM roles can create new EC2 instances within your AWS account, thereby reducing the risk of unauthorized access and misuse of your resources.

To implement this security measure, you can create an IAM policy that allows only specific IAM roles to run EC2 instances and denies this privilege to any other role not explicitly listed. You can then attach this policy to your EC2 instances to restrict the ability to launch new instances to only authorized roles.

**Resolution:** [Using an IAM Role to Grant Permissions to Applications Running on Amazon EC2 Instances](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html)


## Deny Networking Privileges to Non-allow Listed IAM Roles

**Risk:** Critical 

**Target:** IAM Role

**Compliance:**

**Description**
When a new IAM role is created in AWS, it is given complete network access. However, not all roles necessarily need network access and granting it to non-allow listed roles can increase the risk of security threats. To reduce these risks, it is advised to identify and establish security groups that only permit network access to the essential IAM roles.

**Resolution:** [Policies and Permissions in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)

## Deny Lambda Privilege to Non-allow Listed IAM Roles

**Risk:** Critical

**Target:** IAM Role

**Compliance:** 

**Description**
To safeguard AWS resources against unauthorized access or misuse, denying Lambda privilege to non-allow listed IAM roles is essential. This practice reduces the likelihood of unauthorized access, helps maintain compliance with security standards, mitigates the risk of accidental changes, and minimizes the impact of security breaches. By limiting the actions that non-allow listed IAM roles can take on your Lambda functions, you can prevent them from harming your resources and ensure that only required privileges are granted.

**Resolution:** [Update AWS Lambda Function Permissions](https://docs.aws.amazon.com/lambda/latest/dg/access-control-resource-based.html)

## Enable Qualys EC2 Vulnerability Scan
**Risk:** High

**Target:** EC2

**Compliance:** 

**Description**
Scanning EC2 instances monthly using the Qualys Vulnerability Assessment Tool is important for understanding and managing security risks on your cloud infrastructure. The tool can help identify vulnerabilities in software, configurations, and networking components, which malicious actors can exploit to gain unauthorized access to your systems or data. 
By scanning your EC2 instances regularly, you can discover and promptly address any potential security threats. This helps to ensure that the security of your cloud environment is top-notch and that your data is safe and secure.


**Resolution:** [Securing Amazon Web Services with Qualys](https://www.qualys.com/docs/qualys-securing-amazon-web-services.pdf)


## Ensure AWS ASG Launch Configurations Are Utilizing Active Amazon Machine Images

**Risk:** High

**Target:** Auto Scaling Group

**Compliance:**

**Description:**
Make sure your AWS Auto Scaling Groups (ASGs) launch configuration refers to an active Amazon Machine Image (AMI) to keep the auto-scaling process functioning correctly.

If your ASGs cannot launch new EC2 instances due to invalid (removed) AMIs, the scaling mechanism will be unable to allocate additional computing resources to manage the workload, resulting in a substantial negative impact on your application's performance.

**Resolution**
[Launch configurations](https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-configurations.html)

## Remove Inactive IAM Users after 90 Days
**Risk:** High
**Target:** IAM User

**Compliance:** 

**Description:**
Removing inactive IAM users after 90 days is a best practice for security and compliance. It helps prevent users from having open access to your data and resources, which can lead to a data breach or other security threats. Additionally, removing users who are no longer actively using your services helps ensure that you are only paying for the resources you are using. Lastly, it can help simplify the management of your users and ensure that your IAM policies are up to date.

**Resolution:**
[Finding unused credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_finding-unused.html)

## Deny Public Access to Non-allow Listed S3 Buckets
**Risk:** Critical

**Target:** S3

**Compliance:** CIS Amazon Web Services Foundations Benchmark v1.5.0

**Description:**
To protect against malicious public data exposure, ensure that public access is not enabled for your S3 buckets. By default, S3 buckets and objects are created without public access, but an IAM principal with sufficient S3 permissions can grant public access at either the bucket or object level. 

**Resolution:**
[Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)


## Assign Standard Region to EBS Volume

**Risk:** Low

**Target:** Volume

**Compliance:**

**Description**
Assigning a standard region to an EBS (Elastic Block Store) volume in AWS is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your volume across multiple regions, you can reduce latency and ensure data compliance, as well as maintain volume availability. Using a standard region can also simplify management and make it easier to maintain and scale your volume over time. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Mandatory Tags to ECS Cluster 
**Risk:** High

**Target:** ECS Cluster

**Compliance:**

**Description**
Assigning mandatory tags to ECS Cluster can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Tagging your Amazon ECS resources](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-using-tags.html)

## Ensure that Ports Associated with Security Group and ALB are Same

**Risk:** High

**Target:** APP ELB

**Compliance:**

**Description:** Ensuring that the ports associated with the security group and ELB are the same is important to avoid any issues related to port mismatch. If there is a port mismatch between the security group and ELB, it can lead to unintended network access and make the application vulnerable to attacks. Therefore, it is crucial to ensure that the same ports are allowed in both the security group and the ELB. This helps to maintain consistency and ensure the security and reliability of the application.

**Resolution:** [Security group rules for different use cases](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-rules-reference.html)

## Ensure that Ports Associated with Security Group and ELB are Same
**Risk:** High

**Target:** Classic ELB

**Compliance:**

**Description:** Ensure that the ports associated with a security group and an Application Load Balancer (ALB) are the same. This is important for ensuring proper communication between the security group and the ALB, as well as for maintaining security and avoiding potential security breaches. Having mismatched ports can lead to security vulnerabilities and communication errors. Therefore, it's recommended to regularly check and confirm that the ports associated with the security group and the ALB are the same.

**Resolution:** [Configure security groups for your Classic Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-security-groups.html)


## Encrypt DocumentDB using Customer Managed Keys

**Risk:** High

**Target:** DocumentDB

**Compliance:**

**Description**

Using your own AWS KMS Customer Master Keys (CMKs) to encrypt your DocumentDB data, including indexes, logs, replicas, and snapshots, gives you complete authority over who can access your data using the encryption keys. With Amazon KMS service, creating, rotating, disabling, and auditing Customer Master Keys for your Amazon DocumentDB clusters is straightforward.

To achieve more granular control over DocumentDB data-at-rest encryption and decryption, it is recommended to use KMS Customer Master Keys (CMKs) instead of AWS managed-keys, which are the default keys used by the DocumentDB service when customer-managed keys are not defined.

**Resolution**
[Key Management](https://docs.aws.amazon.com/documentdb/latest/developerguide/security.encryption.ssl.public-key.html)

## Encrypt DynamoDB Tables Using Customer Managed Keys
**Risk:** High

**Target:** DynamoDB

**Compliance:**

**Description:**

To have more precise control over your cluster data encryption and decryption process in Amazon DynamoDB, it is advisable to use KMS Customer Master Keys (CMKs) instead of AWS managed-keys or keys owned by the DynamoDB service. Encryption at rest with Customer Master Keys can satisfy stringent encryption compliance and regulatory requirements, especially for security-sensitive applications.

Customer-managed Customer Master Keys (CMKs) are often necessary to comply with organizational policies, industry or government regulations, and internal compliance requirements for data-at-rest encryption. Using your own KMS Customer Master Keys (CMKs) to secure DynamoDB data provides complete control over who can access your data with these keys. The key policy is viewable, and encryption/decryption of your DynamoDB data can be audited by analyzing DynamoDB API calls made to Amazon KMS with CloudTrail.

**Resolution**
[Managing encrypted tables in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/encryption.tutorial.html)

## Restrict Internet Access to Elastic Search Endpoint

**Risk:** Critical

**Target:** Elasticsearch

**Compliance:**

**Description:**
AWS Elasticsearch should not be accessible to the public via the internet to prevent unauthorized user access, data loss, and the potential exposure of sensitive data.

**Resolution:** [VPC for OpenSearch](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/vpc.html)


## Restrict Internet Access to Classic ELB

**Risk:** Critical

**Target:** Classic ELB

**Compliance:** 

**Description**
Elastic Load Balancing distributes app traffic across multiple targets like EC2 instances, containers, IP addresses, and virtual appliances. It offers four types of load balancers with high availability, auto-scaling, and security for fault-tolerant apps, across one or multiple Availability Zones. 
Restricting Internet access to a Classic Load Balancer (ELB) is an essential security measure that can help reduce the potential attack surface of your application and make it harder for attackers to access your resources. It provides protection against DDoS attacks, helps meet compliance requirements, and enables better control over access.

**Resolution:** [Configure security groups for your Classic Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-security-groups.html)

## Delete Idle Load Balancers

**Risk:** High

**Target:** Classic ELB

**Compliance:**

**Description**
To reduce the cost of your monthly AWS bill, it's recommended to identify any Amazon Elastic Load Balancers (ELBs) that are not being used and terminate them. An ELB is considered idle when it records less than 100 requests made to it in the past 7 days. The AWS CloudWatch metric 'RequestCount (Sum)' is used to detect such idle ELBs, which records the number of requests completed or connections made during a specified timeframe (1 or 5 minutes) for the HTTP/HTTPS or TCP/SSL listeners.

**Resolution**
[Delete an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-delete.html)

## Assign Standard Region to KMS Resource

**Risk:** Low

**Target:** KMS

**Compliance:**

**Description**
Assigning a standard region to KMS resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your KMS resource across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Mandatory Tags to Classic ELB
**Risk:** High

**Target:** Classic ELB

**Compliance:**

**Description**
Assigning mandatory tags to Classic ELB (Elastic Load Balancer) can provide several benefits, including improved resource management, cost tracking, enhanced visibility, security, and streamlined operations. These tags can help track and manage ELBs, optimize resource allocation, analyze cost, identify and group related ELBs, restrict access to load balancers, and automate routine tasks.

**Resolution**
[Tag your Classic Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/add-remove-tags.html)

## Assign Mandatory Tags to Elastic Search Resources
**Risk:** High

**Target:** Elasticsearch

**Compliance:**

**Description**
Assigning mandatory tags to Elastic Search Resources can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Tagging AWS resources](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

## Prevent Unauthorized CloudFront Content Distribution

**Risk:** Medium

**Target:** Cloud Front

**Compliance:**

**Description**
Preventing unauthorized CloudFront content distribution is essential for content protection, data privacy, compliance, reputation management, and resource optimization. It helps maintain data privacy, protect against data breaches, ensure compliance with regulations, and maintain the integrity of your brand. Preventing unauthorized CloudFront content distribution is a recommended best practice for managing your AWS environment and ensuring your content is used appropriately.

**Resolution**
[Configuring secure access and restricting access to content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/SecurityAndPrivateContent.html)

## Check the Expiry Status of the ACM Certificate

**Risk:** High

**Target:** ACM Certificate

**Compliance:**

**Description**
To comply with Amazon Security Best Practices, remove all expired SSL/TLS certificates managed by AWS Certificate Manager. This prevents accidental deployment of invalid certificates to resources like Elastic Load Balancing, which could cause errors and harm your web application or website's reputation.

**Resolution**
[Check a certificate's renewal status](https://docs.aws.amazon.com/acm/latest/userguide/check-certificate-renewal-status.html)


## Ensure the Launch Config for ASG Contains Updated Information

**Risk:** Critical

**Target:** Auto scaling Group

**Compliance:** 

**Description:** 
It is essential to keep your AWS Auto Scaling Groups (ASGs) launch configuration up to date to prevent your application performance from being negatively impacted and to avoid downtime. If the ASGs fail to launch new EC2 instances due to inactive (deleted) Security Groups, the scaling mechanism cannot add compute resources to handle the traffic load.

To fix this, replace the unhealthy ASGs with a valid launch configuration that references one or more active Security Groups (SGs).

**Resolution:** [Change the Launch Configuration for an Auto Scaling Group](https://docs.aws.amazon.com/autoscaling/ec2/userguide/change-launch-config.html)


## Enable ELB HTTPS Listener

**Risk:** High

**Target:** APP ELB

**Compliance:**

**Description:** Enabling secure listeners for Elastic Load Balancers (ELBs) is essential to protect web applications and ensure secure communication between clients and servers. Secure listeners use Secure Sockets Layer (SSL) or Transport Layer Security (TLS) encryption to secure the connection between the client and the load balancer. This protects sensitive data, such as login credentials and credit card information, from interception and theft by malicious actors. Enabling secure listeners for ELBs also helps to ensure compliance with various security standards and regulations, such as the Payment Card Industry Data Security Standard (PCI DSS).

**Resolution:**
[Configure an HTTPS listener for your Classic Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-add-or-delete-listeners.html)


## Encrypt AppFlow Using CMK

**Risk:** High

**Target:** AppFlow

**Compliance:**

**Description**

A Customer Master Key (CMK) is a logical representation of a symmetric master key managed by Amazon KMS service, containing metadata such as the key ID, creation date, description, and key state, as well as the key material used for encryption and decryption of data. To meet security and compliance requirements and gain full control over encrypted data, it is recommended to encrypt Amazon AppFlow flows using customer-managed Customer Master Keys (CMKs). 

**Resolution**
[Data protection in Amazon AppFlow](https://docs.aws.amazon.com/appflow/latest/userguide/data-protection.html)

## Encrypt DMS Replication Using CMK

**Risk:** High

**Target:** DMS

**Compliance:**

**Description**

Amazon DMS provides encryption for replication instance storage and endpoint connection information, with the option to use AWS KMS Customer Master Keys (CMKs) for increased data protection. Using your own AWS KMS CMKs allows for greater control over who can access your data, and AWS KMS service enables easy management of Customer Master Keys. To have more control over data-at-rest encryption and decryption for AWS DMS replication instances, it is recommended to use KMS Customer Master Keys instead of AWS managed-keys, ensuring a higher level of control over data and improved data security.

**Resolution**
[Security in AWS database migration service](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Security.html)


## Configure ECS Task Definition Log Driver

**Risk:** High

**Target:** ECS Task Definition

**Compliance:**

**Description**
Configure a log driver for containers in Amazon ECS task definitions to effectively manage logs. This enables centralized logging, additional operational capabilities and prevents logs from consuming disk space on ECS container instances.

**Resolution**
[Using the awslogs log driver](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html)

## Resolve IAM Access Analyzer Findings

**Risk:** High

**Target:** Access Analyzer

**Compliance:**

**Decription**
Utilize Amazon IAM Access Analyzer to identify and address security issues related to public or untrusted cross-account access in your AWS environment. This feature analyzes resource-based policies, generates findings, and helps maintain the principle of least privilege by continuously monitoring policy changes, thus reducing the need for manual checks.

**Resolution**
[Findings for public and cross-account access](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-findings.html)


## Enable Access Log for CloudFront and Attach to the Mentioned Bucket

**Risk:** High

**Target:** Cloud Front

**Compliance:**

**Description**
Enabling access logs for CloudFront and attaching them to a specified S3 bucket provides several benefits, including monitoring user activity, maintaining security and compliance, troubleshooting issues, optimizing performance, managing costs, and centralizing log storage. These logs offer valuable insights into web traffic patterns and can help improve the overall performance and security of your web application.

**Resolution**
[Configuring and using standard logs (access logs)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/AccessLogs.html)


## Enable Access Log for App ELB and Attach to the Mentioned Bucket

**Risk:** High

**Target:** APP ELB

**Compliance:**

**Description**
Enabling access logs for App ELB and attaching them to a specified S3 bucket is beneficial for performance monitoring, troubleshooting, security and compliance, user activity analysis, centralized log storage, and cost management. Access logs provide valuable insights into traffic patterns and client behavior, helping you optimize your application, identify potential security threats, and manage resources more effectively.

**Resolution**
[Enable access logs for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/enable-access-logging.html)

## Enable Access Log for Classic ELB and Attach to the Mentioned Bucket

**Risk:** High

**Target:** Classic ELB

**Compliance:** 

**Description**
Enabling access logs for Classic ELB and attaching them to a specified S3 bucket provides benefits such as performance monitoring, troubleshooting, security and compliance, user activity analysis, centralized log storage, and cost management. Access logs offer valuable insights into client traffic patterns and user behavior, helping you optimize your application, identify potential security threats, and manage resources more effectively.

**Resolution**
[Enable access logs for your Classic Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/enable-access-logs.html)

## Restrict Internet Access to EC2 Instance with Remotely Exploitable Vulnerability (S5)
**Risk:** Critical

**Target:** EC2

**Compliance:**

**Description**
Minimizing the risk of network attacks is crucial when an EC2 instance has a remotely exploitable vulnerability. Key steps to take include identifying the affected instance, restricting inbound traffic via security group rules, using a bastion host to control access, and applying relevant patches or updates. By taking these measures, the vulnerability can be addressed, and the instance can be safeguarded while still allowing legitimate traffic to reach it.

**Resolution:** 
[Restrict Traffic by Configuring Security Groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html)


## Ensure That EC2 Instances Are Not Left in a Stopped State for More than 60 Days

**Risk:** Low

**Target:** EC2

**Compliance:**

**Description**
EC2 instances should not be left in a stopped state for more than 60 days because it can result in increased costs due to storage charges, security vulnerabilities, compliance violations, and performance issues.

**Resolution**
[Stop and start your instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html)



## Remove Access Keys Associated with the Root User
**Risk:** Medium


## Qualys Found S3 Vulnerabilities on EC2 Instance
**Risk:** Medium

**Target:** EC2

**Compliance:**

**Description**
S3 vulnerability could allow attackers to access the underlying operating system, resources, and data. To prevent the S3 vulnerability from affecting EC2 instances, update the firmware, disable the Management Engine if necessary, implement access controls and security policies, monitor the instance for suspicious activity, and use strong authentication measures.

**Resolution**
[Best practices for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html)


## Qualys Found S4 Vulnerabilities on EC2 Instance

**Risk:** High

**Target:** EC2

**Compliance:**

**Description:**
S4 vulnerability could allow attackers to access the underlying operating system, resources, and data. To prevent the S4 vulnerability from affecting EC2 instances, update the firmware, disable the Management Engine if necessary, implement access controls and security policies, monitor the instance for suspicious activity, and use strong authentication measures. 

**Resolution:**
[Security in Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security.html)

## Qualys Found  S5 Vulnerabilities on EC2 Instance

**Risk:** Critical

**Target:** EC2

**Compliance:**

**Description:**
S5 vulnerability can enable attackers to gain control of a target system and affects EC2 instances with Intel processors with Intel Management Engine firmware. To prevent the S5 vulnerability from affecting EC2 instances, update the firmware, disable the Management Engine if necessary, implement access controls and security policies, monitor the instance for suspicious activity, and use strong authentication measures. 

**Resolution:**
[Best practices for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html)


## Ensure that no Guard Duty Findings are Found for an EC2 Instance
**Risk:** High

**Target:** EC2

**Compliance:**

**Description:**
Address AWS GuardDuty findings to protect your AWS infrastructure from security threats. GuardDuty, a managed threat detection service, monitors logs for malicious activity and generates findings for suspicious behavior. By using these findings, you can evaluate your AWS infrastructure in an automated manner without additional security hardware or software and integrate alerts into various communication channels.

**Resolution:**
[Understanding Amazon GuardDuty Findings](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings.html)



## Check the Expiry Status of the IAM Certificate
**Risk:** High

**Target:** IAM Certificate
**Compliance:**

**Description**
Regularly checking the expiry status of IAM certificates is crucial to ensure that they are valid and have not expired. IAM certificates are used for authentication and encryption purposes in AWS, and an expired certificate can lead to security breaches and service interruptions. Renewing IAM certificates before they expire helps maintain the security and availability of AWS resources.

**Resolution**
[Managed renewal for ACM certificates](https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html)


## Restrict full IAM Access to Non-Admin IAM Roles
**Risk:** High

**Target:** IAM Role

**Compliance:**

**Description:**
Restricting full IAM access to non-admin roles is vital for adhering to the principle of least privilege, enhancing security, ensuring compliance, improving auditability, and maintaining system stability. This practice minimizes the risk of unauthorized actions, breaches, and unintended changes while simplifying audits and promoting regulatory compliance.

**Resolution:**
[Policies and permissions in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)

## Assign Standard Region to API Resource

**Risk:** Low

**Target:** API

**Compliance:** 

**Description**
Assigning a standard region to an API resource is a best practice that brings several benefits, such as improved performance, compliance with regulations, disaster recovery, availability, and simplified management. It also helps organizations avoid legal or regulatory issues and maintain customer trust by ensuring data is stored in compliance with regulations. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions, and if assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to App ELB Resource

**Risk:** Low

**Target:** 

**Compliance:**

**Description**
Assigning a standard region to an App ELB (Elastic Load Balancer) resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region that is closest to your users and replicating your App ELB across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions, and if assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to DynamoDB

**Risk:** Low

**Target:** DynamoDB

**Compliance:**

**Description**
Assigning a standard region to DynamoDB resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your DynamoDB across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)


## Assign Standard Region to EFS Resource

**Risk:** Low

**Target:** EFS

**Compliance:**

**Description**
Assigning a standard region to EFS resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your EFS resource across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to Elasticache Resource

**Risk:** Low

**Target:** Elasticache

**Compliance:**

**Description**
Assigning a standard region to Elasticache resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your Elasticache resource across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Choosing regions and availability zones](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/RegionsAndAZs.html)

## Assign Standard Region to Elastic IP Resource

**Risk:** Low

**Target:** Elastic IP

**Compliance:**

**Description**
Assigning a standard region to ElasticIP resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your Elastic resource across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to Elasticsearch Resource

**Risk:** Low

**Target:** Elastic Search

**Compliance:**

**Description**
Assigning a standard region to Elasticsearch resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. You can improve latency, ensure data compliance, and maintain application availability by choosing a region closest to your users and replicating your Elasticsearch resource across multiple regions. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to EMR Resource

**Risk:** Low

**Target:** EMR

**Compliance:** 

**Description**
Assigning a standard region to EMR resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your EMR resource across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)


## Assign Standard Region to Elastic Network Interfaces (ENI) Resource

**Risk:** Low

**Target:** ENI

**Compliance:**

**Description**
Assigning a standard region to ENI resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your ENI resource across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to RDS DB Resource

**Risk:** Low

**Target:** RDS DB

**Compliance:**

**Description**
Assigning a standard region to RDS DB resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your RDS DB resource across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)


## Assign Standard Region to Redshift Resource

**Risk:** Low

**Target:** Redshift

**Compliance:**

**Description**
Assigning a standard region to Redshift resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your Redshift resource across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to ASG Resource

**Risk:** Low

**Target:** ASG

**Compliance:**

**Description**
Assigning a standard region to ASG resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your ASG resource across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to Classic ELB Resource

**Risk:** Low

**Target:** Classic ELB

**Compliance:**

**Description**
Assigning a standard region to Classic ELB resource is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your Classic ELB resource across multiple regions, you can improve latency, ensure data compliance, and maintain application availability. Additionally, a policy can be configured to define the customer's intent to create their assets in specific regions. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to Lambda

**Risk:** Low

**Target:** Lambda

**Compliance:**

**Description**
Assigning a standard region to a Lambda function in AWS is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, disaster recovery and availability, and potential cost savings. By choosing a region closest to your users and replicating your Lambda function across multiple regions, you can reduce latency, ensure data compliance, and maintain application availability. Using a standard region can simplify management and lower costs, making it an important best practice for many organizations. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)


## Assign Standard Region to Launchconfig

**Risk:** Low

**Target:** Launch Config

**Compliance:**

**Description**
Assigning a standard region to a Launch Configuration in AWS is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, disaster recovery and availability, and consistency. By choosing a region closest to your users and replicating your instances across multiple regions, you can reduce latency, ensure data compliance, and maintain instance availability. Using a standard region can simplify management, ensure consistency, and simplify troubleshooting and managing instances, making it an important best practice for many organizations. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)


## Assign Standard Region to RDS Snapshot

**Risk:** Low

**Target:** RDS Snapshot

**Compliance:**

**Description**
Assigning a standard region to an RDS snapshot in AWS is a best practice that can provide several benefits, including disaster recovery and availability, improved performance, compliance with regulations, and simplified management. You can ensure database availability even during a regional outage by replicating your RDS snapshot across multiple regions. Choosing a region closest to your users can improve performance, and using a standard region can simplify management and ensure compliance with regulations. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to Snapshot
**Risk:** Low

**Target:** Snapshot

**Compliance:**

**Description**
Assigning a standard region to a snapshot in AWS is a best practice that can provide several benefits, including disaster recovery and availability, improved performance, compliance with regulations, and simplified management. By replicating your snapshot across multiple regions, you can ensure its availability even during a regional outage. Choosing a region closest to your users can improve performance, and using a standard region can simplify management and ensure compliance with regulations. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)


## Assign Standard Region to Stack

**Risk:** Low

**Target:** Stack

**Compliance:**

**Description**
Assigning a standard region to a stack in AWS CloudFormation is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your stack across multiple regions, you can reduce latency, ensure data compliance, and maintain stack availability. Using a standard region can simplify management and make maintaining and scaling your stack easier over time.  If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)


## Assign Standard Region to SNS Topic

**Risk:** Low

**Target:** SNS Topic

**Compliance:**

**Description**
Assigning a standard region to an SNS topic in AWS is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, and disaster recovery and availability. By choosing a region closest to your users and replicating your topic across multiple regions, you can reduce latency, ensure data compliance, and maintain topic availability. Using a standard region can simplify management and make maintaining and scaling your topics easier over time. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to EC2 Instance

**Risk:** Low

**Target:** EC2

**Compliance:**

**Description**
Assigning a standard region to an EC2 instance in AWS is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, disaster recovery and availability, and potential cost savings. By choosing a region closest to your users and replicating your instances across multiple regions, you can reduce latency, ensure data compliance, and maintain instance availability. Using a standard region can simplify management, lower costs, and make maintaining and scaling your instances easier.  If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Assign Standard Region to S3 Buckets

**Risk:** Low

**Target:** S3

**Compliance:**

**Description**
Assigning a standard region to an S3 bucket in AWS is a best practice that can provide several benefits, including improved performance, compliance with regulations, simplified management, disaster recovery and availability, and potential cost savings. By choosing a region closest to your users and replicating your bucket across multiple regions, you can reduce latency, ensure data compliance, and maintain bucket availability. Using a standard region can also simplify management, lower costs, and make it easier to maintain and scale your buckets. If assets are created in other regions, a notification or alert is generated for those assets to bring them into compliance with the policy.

**Resolution**
[Managing AWS Regions](https://docs.aws.amazon.com/general/latest/gr/rande-manage.html)

## Deny Hosting Website or Redirecting Requests for S3 Bucket
**Risk:** High

**Target:** S3

**Compliance:** 

**Description**
Denying hosting websites or redirecting requests for S3 buckets enhances security, prevents data leakage, ensures access control, maintains compliance, and simplifies resource management. This practice safeguards sensitive data, adheres to regulatory requirements, and promotes efficient infrastructure management.

**Resolution**
[Setting permissions for website access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteAccessPermissionsReqd.html)

## Deny Listed Privileges to Service Account

**Risk:** Critical

**Target:** IAM User

**Compliance:**

**Description**
Denying listed privileges to a service account in AWS is crucial for securing your AWS resources from unauthorized access or misuse. It helps minimize the risk of unauthorized access, ensures compliance with security standards, prevents accidental changes, and limits the impact of a security breach. 

By denying privileges to service accounts, you can reduce the risk of damage to your resources caused by compromised accounts, comply with regulatory frameworks and avoid penalties, and prevent unauthorized actions that could lead to accidental changes or disruptions to your environment. 

**Resolution:** [IAM Roles for Service Accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)

## Restrict Unauthorized HTML Content on CloudFront
**Risk:** Critical

**Target:** CloudFront

**Compliance:**

**Description**
To prevent security risks in CloudFront, only approved HTML content should be served to users. This can be done by configuring CloudFront to allowlist approved sources through custom headers or cookies to verify the source of the HTML content. AWS WAF can also block requests that do not meet specific criteria. These measures can protect against various security risks, such as cross-site scripting attacks, phishing attacks, and malware infections.

**Resolution:** [Creating a Distribution](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-creating-console.html)


## Restrict Core Networking Privileges to Non-Allow listed IAM Users 
**Risk:** Critical

**Target:** IAM User

**Compliance:**

**Description**
Restricting core networking privileges to non-allow listed IAM users is an important security best practice in AWS that reduces the risk of unauthorized access to your network resources. This is important because it minimizes the attack surface, mitigates the risk of insider threats, and ensures compliance with regulatory and compliance frameworks. Limiting access to only non-allow listed IAM users with specific permissions can protect your network resources from unauthorized access, reduce the risk of data breaches, and ensure that only legitimate users have access.

**Resolution:** [Changing Permissions for an IAM User](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_change-permissions.html)

## Do Not Use Deprecated EC2 Instances Types to Launch Instances

**Risk:** Medium

**Target:** EC2

**Compliance:**

**Description:**
Not using deprecated EC2 instance types is crucial for maintaining your AWS infrastructure's security, reliability, performance, compatibility, and compliance. Using deprecated instances increases the risk of security threats, service disruptions, and data loss, limits your options, and hinders your ability to innovate and adapt. Using up-to-date EC2 instance types is a recommended best practice for managing your AWS environment and ensuring optimal performance and cost efficiency.

**Resolution**
[Deprecate an AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-deprecate.html)



## Encrypt AWS AMI

**Risk:** High

**Target:** AMI

**Compliance:**

**Description**

To comply with data-at-rest encryption requirements, it is important to verify that your Amazon Machine Images (AMIs) are encrypted. The encryption and decryption of AMI data are handled automatically without the need for any additional action from your applications.

When dealing with critical business data in production environments, it is strongly advised to implement data encryption to safeguard against unauthorized access or attacks. The encryption keys used for AMIs employ the AES-256 algorithm and are fully managed and protected by AWS's Key Management Service (KMS).

**Resolution**

[Use encryption with EBS-backed AMIs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIEncryption.html)


## Enable AWS Guard Duty Service across All Regions and Accounts

**Risk:** High

**Target:** Account

**Compliance:**

**Description**
Enabling AWS GuardDuty across all regions and accounts is essential for comprehensive security coverage. It provides centralized security monitoring, ensures consistent security posture, enables faster detection and response to threats, and can lead to cost savings by reducing the need for manual security monitoring. By covering all AWS resources in your organization, you better protect your environment from unauthorized access, data leaks, and other malicious activities.

**Resolution**
[Guard duty-enabled-centralized](https://docs.aws.amazon.com/config/latest/developerguide/guardduty-enabled-centralized.html)


## Remove any VPC Peering Connections to Non-Allowlisted AWS Accounts
**Risk:** High

**Target:** Peering Connection

**Compliance:**

**Description**

Removing any VPC peering connections to non-allow listed AWS accounts is essential for security reasons. VPC peering connections can allow traffic to flow between VPCs in different accounts, which can potentially expose sensitive data or resources to unauthorized access or attacks. Therefore, restricting VPC peering connections to only the allowed and trusted AWS accounts can help prevent potential security breaches and maintain the confidentiality and integrity of your resources.

**Resolution**

[Delete a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/delete-vpc-peering-connection.html)

## Increase AWS Service Limits to Meet Growing Needs

**Risk:** Medium

**Target:** Account

**Compliance:**

**Description**
Increasing AWS service limits is crucial for ensuring scalability, performance optimization, cost optimization, innovation, and future-proofing your AWS infrastructure. It helps accommodate more users, resources, and workloads, reduce bottlenecks, optimize costs, explore new use cases, and prepare for future growth and expansion. Increasing AWS service limits is a recommended best practice for managing your AWS environment and meeting growing needs and demands.

**Resolution**
[AWS service quotas](https://docs.aws.amazon.com/general/latest/gr/aws_service_limits.html)


## Delete Unused Application ELB

**Risk:** High

**Target:** APP ELB

**Compliance:** 

**Description**
Deleting unused Application Elastic Load Balancers (ELBs) can result in cost savings, resource optimization, improved performance, simplified management, and free up resources for other applications. By removing unused ELBs, you can save money, prevent conflicts, simplify your infrastructure, and optimize your AWS usage.

**Resolution**
[Delete an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-delete.html)

## Enable Private S3 Buckets with Access Logs

**Risk:** High

**Target:** S3

**Compliance:**

**Description**
To track access requests for security and access auditability, enable Amazon S3's Server Access Logging feature for your S3 buckets. This feature creates detailed records of request type, resources, and processing date/time, which can provide valuable data for security, compliance audits, user behavior analysis, and S3 billing insights. Note that the feature is not enabled by default.

**Resolution**
[Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)

## Deny Public Access to Non-Allow listed SQS Resources 

**Risk:** Critical

**Target:** SQS

**Compliance:** 

**Description:** AWS SQS is a cloud-based queue service that enables the integration of distributed software systems and components. It offers a web services API that is compatible with any programming language that is supported by AWS SDK.

When SQS queues are public, they can expose existing interfaces to unwanted third parties, potentially leading to data leaks.

To ensure security, SQS policies must restrict access to the queues. In line with the security principle of least privilege, an SQS policy should grant access only to essential principals.

**Resolution:** [Authentication and Access Control for Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-authentication-and-access-control.html)

## Assign Mandatory Tags to Application ELB
**Risk:** High

**Target:** APP ELB

**Compliance:**

**Description**
Assigning mandatory tags to Application Elastic Load Balancers (ELBs) is important for identifying resources, allocating costs, automation, security, and compliance purposes. Mandatory tags ensure consistency, manageability, cost-effectiveness, security, and compliance across your AWS infrastructure.

**Resolution**
[Tag your Classic Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/add-remove-tags.html)

## Assign Mandatory Tags to Auto-Scaling Groups
**Risk:** High
**Target:** Auto Scaling Group

**Compliance:**

**Description**
Assigning mandatory tags to Auto-Scaling Groups (ASGs) is important for identifying resources, cost allocation, and automation purposes. This practice guarantees consistency, manageability, and cost-effectiveness across your AWS infrastructure.

**Resolution**
[Tag Auto Scaling groups and instances](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-tagging.html)

## Assign Mandatory Tags to CloudFront
**Risk:** High

**Target:** CloudFront

**Compliance:**

**Description**
Assigning mandatory tags to Cloud Front can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Tagging Amazon CloudFront distributions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/tagging.html)

## Assign Mandatory Tags to DynamoDB
**Risk:** High

**Target:** DynamoDB

**Compliance:**

**Description**
Assigning mandatory tags to DynamoDB can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Help enforce DynamoDB tagging](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/help-enforce-dynamodb-tagging.html)

## Assign Mandatory Tags to AWS Elastic File System
**Risk:** High
**Target:** Elastic File System

**Compliance:**

**Description**
Assigning mandatory tags to AWS Elastic File System can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Create Tags](https://docs.aws.amazon.com/efs/latest/ug/API_CreateTags.html)

## Assign Mandatory Tags to AWS Elastic MapReduce

**Risk:** High

**Target:** Elastic Map Reduce

**Compliance:**

**Description**
Assigning mandatory tags to AWS Elastic MapReduce can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Enforce tagging of Amazon EMR clusters at launch](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/enforce-tagging-of-amazon-emr-clusters-at-launch.html)

## Assign Mandatory Tags to Lambda Functions
**Risk:** High

**Target:** Lambda

**Compliance:**

**Description**
Assigning mandatory tags to Lambda functions can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Using tags on Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/configuration-tags.html)

## Assign Mandatory Tags to RDS Database
**Risk:** High

**Target:** RDS DB

**Compliance:**

**Description**
Assigning mandatory tags to RDS database can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Enforce automatic tagging of Amazon RDS databases at launch](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/enforce-automatic-tagging-of-amazon-rds-databases-at-launch.html)



## Assign Mandatory Tags to Redshift
**Risk:** High

**Target:** Redshift

**Compliance:**

**Description**
Assigning mandatory tags to Redshift can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Tagging resources in Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/amazon-redshift-tagging.html)

## Assign Mandatory Tags to S3
**Risk:** High

**Target:** S3

**Compliance:**

**Description**
Assigning mandatory tags to S3 can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Tagging and access control policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/tagging-and-policies.html)

## Assign Mandatory Tags to Network Security Group
**Risk:** High

**Target:** Security Group

**Compliance:**

**Description**
Assigning mandatory tags to Network Security Group center can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Work with security groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-security-groups.html)


## Assign Mandatory Tags to EBS snapshots
**Risk:** High

**Target:** Snapshot

**Compliance:**

**Description**
Assigning mandatory tags to EBS Snapshots center can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Create Amazon EBS snapshots](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-creating-snapshot.html)

## Assign Mandatory Tags to Cloud Formation Stacks
**Risk:** High

**Target:** Stack

**Compliance:**

**Description**
Assigning mandatory tags to Cloud Formation Stacks can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Required-tags](https://docs.aws.amazon.com/config/latest/developerguide/required-tags.html)

## Assign Mandatory Tags to Subnets
**Risk:** High

**Target:** Subnet

**Compliance:**

**Description**
Assigning mandatory tags to Subnets can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[AWS::EC2::Subnet](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-ec2-subnet.html)

## Assign Mandatory Tags to VPNGateway
**Risk:** High

**Target:** VPN Gateway

**Compliance:**

**Description**
Assigning mandatory tags to VPN Gateway can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[VpnGateway]
(https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_VpnGateway.html)

## Assign Mandatory Tags to EBS Volumes
**Risk:** High

**Target:** Volume

**Compliance:**

**Description**
Assigning mandatory tags to EBS Volumes can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Tag your Amazon EC2 resources](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Tags.html)

## Assign Mandatory Tags to VPC
**Risk:** High

**Target:** VPC

**Compliance:**

**Description**
Assigning mandatory tags to VPC can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Tag your Amazon EC2 resources](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Tags.html)

## Configure AWS Backup Vault Access Policy

**Risk:** High

**Target:** Backup Vault

**Compliance:**

**Description**
Implementing an Amazon Backup vault access policy not only safeguards AWS backups but also provides better control over user permissions. This added layer of protection maintains the integrity of your data and ensures a reliable recovery process when needed.

**Resolution**
[Setting access policies on backup vaults](https://docs.aws.amazon.com/aws-backup/latest/devguide/creating-a-vault-access-policy.html)


## Ensure that All CloudWatch Events from all Accounts are sent to the 'Dedicated ACCOUNTID' Default Event Bus

**Risk:** High

**Target:** Account

**Compliance:**

**Description**
Sending all CloudWatch Events from all accounts to a dedicated ACCOUNTID default event bus offers advantages such as centralized monitoring and management, simplified cross-account event handling, improved security and governance, efficient incident response, streamlined troubleshooting, and cost optimization. By centralizing events, you can better track activities, maintain consistent security policies, and manage resources more effectively across multiple AWS accounts.

**Resolution**
[Sending and Receiving Events Between AWS Accounts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/events/CloudWatchEvents-CrossAccountEventDelivery.html)


## Assign Mandatory Tags to EC2 Instance

**Risk:** High

**Target:** EC2

**Compliance:**

**Description**
Assigning mandatory tags to EC2 Instance can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Tag your Amazon EC2 resources](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Tags.html)

## Assign Mandatory Tags to Elasticache
**Risk:** High

**Target:** ElastiCache

**Compliance:**

**Description**
Assigning mandatory tags to Elasticache can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Tag Elasticache](https://docs.aws.amazon.com/AmazonElastiCache/latest/APIReference/API_Tag.html)

## Assign Mandatory Tags to AWS Key Management Services
**Risk:** High

**Target:** Key Management Services

**Compliance:**

**Description**
Assigning mandatory tags to AWS Key Management Services can help with cost management, resource management, access management, and automation. Mandatory tags can streamline operations and reduce the risk of mismanaging resources.

**Resolution**
[Tagging Keys](https://docs.aws.amazon.com/kms/latest/developerguide/tagging-keys.html)

## Deny Public Access to RDS Database Endpoints

**Risk:** Critical

**Target:** RDS DB

**Compliance:**

**Description**
To enhance the security of your RDS database instances in AWS, it is recommended to enable "Deny Public Access to RDS Database Endpoints." This security measure prevents internet-based attacks like SQL injection and brute-force attacks and helps ensure compliance with security standards such as PCI DSS. You can activate this measure by adjusting the "Public accessibility" setting of your RDS instance, which restricts access to your database to only within your VPC or via a VPN connection.

**Resolution:** [Security in Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.html)







## Enable Aqua ECR Vulnerability Scan

**Risk:** High

**Target:** ECR

**Compliance:**

**Description**
Aqua Security's container security platform can scan images stored in a client's Amazon Elastic Container Registry (ECR) to identify any images not scanned for vulnerabilities. There are four possible reasons for a resource (image) not being scanned: it is not present in the ECR repository, it does not have the latest tag, it has no vulnerabilities, or its metadata has not been collected by cloud discovery. The primary objective of this process is to ensure that all images in the ECR repository are scanned for vulnerabilities, thereby mitigating potential security risks.

**Resolution**

[Connecting an Amazon ECR registry](https://support.aquasec.com/support/solutions/articles/16000113789-connecting-an-amazon-ecr-registry)


## Aqua Found High ECR Vulnerabilities

**Risk:** High

**Target:** ECR

**Compliance:**

**Description**
Vulnerabilities in images created or updated within a configurable threshold timeline of 10 days are scanned using Aqua's vulnerability data to gather key information about the vulnerabilities, including the CVE number, NVD URL, solution, resource, Aqua severity classification, and description.

Scanning and remediating high-vulnerability images in AWS can proactively identify and mitigate potential security threats, minimizing the risk of security breaches and other damage to the cloud infrastructure.

**Resolution**

[Aqua Vulnerability Database](https://avd.aquasec.com/nvd/2023)


## Aqua Found Critical ECR Vulnerabilities

**Risk:** Critical

**Target:** ECR

**Compliance:**

**Description**
Vulnerabilities in images created or updated within a configurable threshold timeline of 10 days are scanned using Aqua's vulnerability data to gather key information about the vulnerabilities, including the CVE number, NVD URL, solution, resource, Aqua severity classification, and description.

Scanning and remediating critical-vulnerability images in AWS can proactively identify and mitigate potential security threats, minimizing the risk of security breaches and other damage to the cloud infrastructure.

**Resolution**
[Aqua Vulnerability Database](https://avd.aquasec.com/nvd/2023)


## Aqua Found Medium ECR Vulnerabilities
**Risk:** Medium

**Target:** ECR

**Compliance:**

**Description**
Vulnerabilities in images created or updated within a configurable threshold timeline of 10 days are scanned using Aqua's vulnerability data to gather key information about the vulnerabilities, including the CVE number, NVD URL, solution, resource, Aqua severity classification, and description.

Scanning and remediating medium vulnerability images in AWS can proactively identify and mitigate potential security threats, minimizing the risk of security breaches and other damage to the cloud infrastructure.


**Resolution**

[Aqua Vulnerability Database](https://avd.aquasec.com/nvd/2023)
