<details>
  <summary>Analytics</summary>

1. [**Deny public access to OpenSearch**](#deny-public-access-to-opensearch)
1. [**Encrypt OpenSearch data at rest**](#encrypt-opensearch-data-at-rest)
1. [**Encrypt OpenSearch data in transit**](#encrypt-opensearch-data-in-transit)
1. [**Use Customer Managed Key to encrypt OpenSearch data at rest**](#Use-customer-managed-key-to-encrypt-opensearch-data-at-rest)
1. [**Enable EMR data encryption**](#enable-emr-data-encryption)
1. [**Restrict OpenSearch to standard region**](#restrict-resource-to-default-region)
1. [**Restrict EMR to standard region**](#restrict-resource-to-default-region)

</details>
<details>
  <summary>Compute</summary>

1. [**Deny EC2 public access on SSH port 22**](#deny-ec2-public-access-on-ssh-port-22)
1. [**Deny EC2 public access on HTTP port 80**](#deny-ec2-public-access-on-http-port-80)
1. [**Deny EC2 public access on NETBIOS port 138**](#deny-ec2-public-access-on-port-138)
1. [**Deny EC2 public access on SQL port 1434**](#deny-ec2-public-access-on-sql-port-1434)
1. [**Deny EC2 public access on MySQL port 3306**](#deny-ec2-public-access-on-mysql-port-3306)
1. [**Deny EC2 public access on RDP port 3389**](#deny-ec2-public-access-on-rdp-port-3389)
1. [**Deny EC2 public access on PostgreSQL port 5432**](#deny-ec2-public-access-on-postgresql-port-5432)
1. [**Deny EC2 public access on port 8080**](#deny-ec2-public-access-on-port-8080)
1. [**Deny EC2 public access on ALL ports**](#deny-ec2-public-access-on-all-ports)
1. [**Deny Lambda functions Administrative Privilege**](#deny-lambda-functions-administrative-privilege)
1. [**Restrict EC2 to standard region**](#restrict-resource-to-default-region)
1. [**Restrict Lambda to standard region**](#restrict-resource-to-default-region)
</details>
<details>
  <summary>Cryptography and PKI</summary>

1. [**Remove Expired ACM Certificates**](#remove-expired-acm-certificates)
1. [**Restrict KMS to standard region**](#restrict-resource-to-default-region)

</details>
<details>
  <summary>Database</summary>

1. [**Deny public access to RDS snapshots**](#deny-public-access-to-rds-snapshots)
1. [**Encrypt RDS snapshot**](#encrypt-rds-snapshot)
1. [**Deny public access to RDS database**](#deny-public-access-to-rds-database)
1. [**Encrypt ElastiCache for Redis data**](#encrypt-elastiCache-for-redis-data)
1. [**Deny public access to Redshift**](#deny-public-access-to-redshift)
1. [**Restrict Dynamodb to standard region**](#restrict-resource-to-default-region)
1. [**Restrict RDS Snapshot to standard region**](#restrict-resource-to-default-region)
1. [**Restrict RDS to standard region**](#restrict-resource-to-default-region)
1. [**Restrict RedShift to standard region**](#restrict-resource-to-default-region)

</details>
<details>
  <summary>Front-End Web & Mobile</summary>

1. [**Restrict SNS Topic to standard region**](#restrict-resource-to-default-region)

</details>
<details>
  <summary>Machine Learning</summary>

1. [**Encrypt Comprehend analysis Results**](#encrypt-comprehend-analysis-results)

</details>
<details>
  <summary>Management and Governance</summary>

1. [**Enable Multi Region CloudTrail**](#enable-multi-region-cloudtrail)
1. [**Enable CloudTrail Global Services**](#enable-cloudtrail-global-services)

</details>
<details>
  <summary>Networking & Content Delivery</summary>

1. [**Enable VPC flow Logs**](#enable-vpc-flow-logs)
1. [**Deny Security Group public access to SSH port 22**](#deny-security-group-public-access-to-ssh-port-22)
1. [**Deny Security Group public access to RDP port 3389**](#deny-security-group-public-access-to-rdp-port-3389)
1. [**Deny Security Group public access on Redis port 6379**](#deny-security-group-public-access-on-redis-port-6379)
1. [**Deny Security Group public access on Memcached port 11211**](#deny-security-group-public-access-on-memcached-port-11211)
1. [**Unused Security Group**](#unused-security-group)
1. [**Unused ELB**](#unused-elb)
1. [**Unused ElasticIP**](#unused-elasticip)
1. [**Deny public access in Default Security Group**](#deny-public-access-in-default-security-group)
1. [**Protect public API with key source**](#protect-public-api-with-key-source)
1. [**Enable CLB Secure Listener**](#enable-clb-secure-listener)
1. [**Restrict API to standard region**](#restrict-resource-to-default-region)
1. [**Restrict ELB to standard region**](#restrict-resource-to-default-region)
1. [**Restrict ASG to standard region**](#restrict-resource-to-default-region)
1. [**Restrict CLB to standard region**](#restrict-resource-to-default-region)
1. [**Restrict ElasticIP to standard region**](#restrict-resource-to-default-region)
1. [**Restrict ENI to standard region**](#restrict-resource-to-default-region)
1. [**Restrict LaunchConfig to standard region**](#restrict-resource-to-default-region)
1. [**Restrict SecurityGroup to standard region**](#restrict-resource-to-default-region)
1. [**Restrict Subnet to standard region**](#restrict-resource-to-default-region)
1. [**Restrict VPC to standard region**](#restrict-resource-to-default-region)
</details>
<details>
  <summary>Security, Identity, and Compliance</summary>

1. [**Enable MFA for Root User**](#enable-mfa-for-root-user)
1. [**Rotate IAM access keys every 90 days**](#rotate-iam-access-keys-every-90-days)
1. [**Enable IAM password policy**](#enable-iam-password-policy)
1. [**Deny public access in Default Security Group**](#deny-public-access-in-default-security-group)
</details>
<details>
  <summary>Storage</summary>

1. [**Encrypt EBS Volume**](#encrypt-ebs-volume)
1. [**Deny public access to EBS snapshots**](#deny-public-access-to-ebs-snapshots)
1. [**Restrict EBS to standard region**](#restrict-resource-to-default-region)
1. [**Restrict EFS to standard region**](#restrict-resource-to-default-region)
1. [**Restrict S3 to standard region**](#restrict-resource-to-default-region)
1. [**Unused EBS**](#unused-ebs)</details>

<details>
  <summary>Tagging</summary>

1. [**Assign ASG mandatory tags to ASG**](#assign-asg-mandatory-tags)
1. [**Assign CloudFormation mandatory tags**](#assign-cloudformation-mandatory-tags)
1. [**Assign CloudFront mandatory tags**](#assign-cloudfront-mandatory-tags)
1. [**Assign DynamoDB mandatory tags**](#assign-dynamodb-mandatory-tags) 
1. [**Assign EBS Snapshot mandatory tags**](#assign-ebs-snapshot-mandatory-tags)
1. [**Assign EBS Volume mandatory tags**](#assign-ebs-volume-mandatory-tags)
1. [**Assign EC2 Instance mandatory tags**](#assign-ec2-mandatory-tags)
1. [**Assign EFS mandatory tags**](#assign-efs-mandatory-tags)
1. [**Assign ElastiCache mandatory tags**](#assign-elasticache-mandatory-tags)
1. [**Assign ELB mandatory tags to ELB**](#assign-elb-mandatory-tags)
1. [**Assign EMR mandatory tags to EMR**](#assign-emr-mandatory-tags)
1. [**Assign KMS mandatory tags to KMS**](#assign-kms-mandatory-tags)
1. [**Assign Lambda mandatory tags**](#assign-lambda-mandatory-tags)
1. [**Assign OpenSearch mandatory tags**](#assign-opensearch-mandatory-tags)
1. [**Assign RDS mandatory tags**](#assign-rds-mandatory-tags)
1. [**Assign Redshift mandatory tags**](#assign-redshift-mandatory-tags)
1. [**Assign S3 mandatory tags**](#assign-s3-mandatory-tags)
1. [**Assign Security Group mandatory tags**](#assign-security-group-mandatory-tags)
1. [**Assign SQL Database mandatory tags**](#assign-sql-database-mandatory-tags)
1. [**Assign SQL Server mandatory tags**](#assign-sql-server-mandatory-tags)
1. [**Assign Subnet mandatory tags**](#assign-subnet-mandatory-tags)
1. [**Assign VPC mandatory tags**](#assign-vpc-mandatory-tags)
1. [**Assign VPN mandatory tags**](#assign-vpn-mandatory-tags)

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
Elastic Compute Cloud (EC2) supports encryption at rest when using the Elastic Block Store (EBS) service. While disabled by default, forcing encryption at EBS volume creation is supported.  Enable Encryption and use a Customer Managed KMS key.

**Resolution**<br/>
[Enable EBS Encryption](https://docs.aws.amazon.com/cli/latest/reference/ec2/enable-ebs-encryption-by-default.html)

## Enable Multi Region CloudTrail
**Risk:** Medium

**Description**<br/>
AWS CloudTrail is an AWS service that helps you enable governance, compliance, and operational and risk auditing of your AWS account. Actions taken by a user, role, or an AWS service are recorded as events in CloudTrail. Events include actions taken in the AWS Management Console, AWS Command Line Interface, and AWS SDKs and APIs.

**Resolution**<br/>
Set ```IsMultiRegionTrail:true``` in [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html) configuration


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


## Deny public access to EBS snapshots
**Risk:** High

**Target:** [Elastic Block Storage](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEBS.html) 

**Description**<br/>
An EBS snapshot may contain sensitive or customer information. Best practice is to keep your snapshots private.

**Resolution**<br/>
[Make the snapshot private](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-modifying-snapshot-permissions.html)


## Deny public access to RDS snapshots
**Risk:** High

**Target:** [RDS Databases](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/database.html) 

**Description**<br/>
An RDS snapshot may contain sensitive or customer information. Best practice is to keep your snapshots private.

**Resolution**<br/>
[Make the snapshot private](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ShareSnapshot.html#USER_ShareSnapshot.Sharing)


## Encrypt RDS snapshot
**Risk:** High

**Target:** [RDS Databases](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/database.html) 

**Description**<br/>
An RDS snapshot may contain sensitive or customer information. Best practice is encrypt to prevent data exfiltration.

**Resolution**<br/>
[Encrypt the snapshot](https://aws.amazon.com/premiumsupport/knowledge-center/encrypt-rds-snapshots/)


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


## Remove Expired ACM Certificates 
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


## Deny EC2 public access on ALL ports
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


## Rotate IAM access keys every 90 days
**Risk:** High

**Target:** [IAM access keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html)

**Description**<br/>
Access keys of IAM accounts should be rotated every 90 days to decrease the likelihood of accidental exposures and protect AWS resources against unauthorized access

**Resolution**<br/>
[Rotate your keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_RotateAccessKey)


## Enable EMR data encryption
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


## Deny public access to RDS database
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


## Enable CLB Secure Listener
**Risk:** **Critical**

**Target:** [Classic Load Balancer]
(https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/introduction.html)

**Description**<br/>
Use HTTPs or TLS to access your classic load balancer

**Resolution**<br/>
[Secure CLB Listenerp](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-create-https-ssl-load-balancer.html)


## Encrypt OpenSearch data at rest
**Risk:** **Critical**

**Target:** [Open Search]
(https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)

**Description**<br/>
Always encrypt Open Search data at rest

**Resolution**<br/>
[Encrypt OpenSearch data at rest](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/encryption-at-rest.html)


## Encrypt OpenSearch data in transit
**Risk:** **Critical**

**Target:** [Open Search]
(https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)

**Description**<br/>
Secure your clusters by enabling secure node to node communications 

**Resolution**<br/>
[Encrypt OpenSearch data in transit](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ntn.html)


## Use Customer Managed Key to encrypt OpenSearch data at rest
**Risk:** **Critical**

**Target:** [Open Search]
(https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)

**Description**<br/>
Always use Customer Managed Keys to secure OpenSearch

**Resolution**<br/>
[Create Customer Managed Key](https://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html)


## Assign ASG mandatory tags
**Risk: High**<br/>

**Operates on:** [Auto Scale Group](https://docs.aws.amazon.com/autoscaling/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign EMR mandatory tags
**Risk: High**<br/>

**Operates on:** [Elastic Map Reduce](https://docs.aws.amazon.com/emr/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign KMS mandatory tags
**Risk: High**<br/>

**Operates on:** [Key management Service](https://docs.aws.amazon.com/kms/)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign ELB mandatory tags
**Risk: High**<br/>

**Operates on:** [Elastic Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign CloudFormation mandatory tags
**Risk: High**<br/>

**Operates on:** [CloudFormation](https://docs.aws.amazon.com/cloudformation/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign CloudFront mandatory tags
**Risk: High**<br/>

**Operates on:** [CloudFront](https://docs.aws.amazon.com/cloudfront/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign DynamoDB mandatory tags
**Risk: High**<br/>

**Target:** [DynamoDB](https://docs.aws.amazon.com/dynamodb/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign EBS Snapshot mandatory tags
**Risk: High**<br/>

**Target:** [EBS Snapshot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign EBS Volume mandatory tags
**Risk: High**<br/>

**Target:** [EBS Volume](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEBS.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign EC2 Instance mandatory tags
**Risk: High**<br/>

**Target:** [EC2](https://docs.aws.amazon.com/ec2/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign EFS mandatory tags
**Risk: High**<br/>

**Target:** [EFS](https://docs.aws.amazon.com/efs/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign OpenSearch mandatory tags
**Risk: High**<br/>

**Target:** [OpenSearch](https://docs.aws.amazon.com/opensearch-service/?id=docs_gateway)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign ElastiCache mandatory tags
**Risk: High**<br/>

**Target:** [Elasticache](https://docs.aws.amazon.com/elasticache/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.



## Assign Lambda mandatory tags
**Risk: High**<br/>

**Target:** [Lambda](https://docs.aws.amazon.com/lambda/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign RDS mandatory tags
**Risk: High**<br/>

**Target:** [RDS](https://docs.aws.amazon.com/rds/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Redshift mandatory tags
**Risk: High**<br/>

**Target:** [Reshift](https://docs.aws.amazon.com/redshift/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign S3 mandatory tags
**Risk: High**<br/>

**Target:** [Simple Storage Service](https://docs.aws.amazon.com/s3/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Security Group mandatory tags
**Risk: High**<br/>

**Target:** [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign SQL Server mandatory tags
**Risk: High**<br/>

**Target:** [RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign SQL Database mandatory tags
**Risk: High**<br/>

**Target:** [RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Subnet mandatory tags
**Risk: High**<br/>

**Target:** [Subnet](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign VPC mandatory tags
**Risk: High**<br/>

**Target:** [VPC](https://docs.aws.amazon.com/vpc/index.html)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign VPN mandatory tags
**Risk: High**<br/>

**Target:** [VPN](https://docs.aws.amazon.com/vpn/?id=docs_gateway)<br/>
**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Restrict Resource to default Region
**Risk: medium**

**Target:** All Resources<br/>

**Description**<br/>
restrict resource execution to default regions to avoid latency and cross region execution

**Resolution**<br/>
[Choose Default Region](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/select-region.html)
Update identified resource region

## Unused ELB
**Risk:** Medium

**Target:** Elastic Load Balancer](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/load-balancer-types.html)

**Description**<br/>
Cleaning up unused ELB resources saves money and prevents misuse.

**Resolution:**
[Delete ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-delete.html)

## Unused EBS
**Risk:** medium

**Target:** [EBS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEBS.html)

**Description**<br/>
Cleaning up unused EBS saves money and prevents misuse.

**Resolution:**
[Delete EBS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-deleting-volume.html)

## Unused ElasticIP
**Risk: high** 

**Target:** [ElasticIP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)

**Description**<br/>
Cleaning up unused ElasticIP saves money and prevents misuse.

**Resolution:**
[Disassociate an ElasticIP](https://docs.aws.amazon.com/cli/latest/reference/ec2/disassociate-address.html)


## Encrypt Comprehend analysis Results
**Risk:** medium

**Target:** [Comprehend](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html)

**Description**<br/>
Ensure that AWS Comprehend analysis job results stored in Amazon S3 are encrypted at rest.

**Resolution:**
[Enable Encryption](https://docs.aws.amazon.com/comprehend/latest/dg/kms-in-comprehend.html)


## Unused ElasticIP
**Risk: high** 

**Target:** [ElasticIP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)

**Description**<br/>
Cleaning up unused ElasticIP saves money and prevents misuse.

**Resolution:**
[Disassociate an ElasticIP](https://docs.aws.amazon.com/cli/latest/reference/ec2/disassociate-address.html)
