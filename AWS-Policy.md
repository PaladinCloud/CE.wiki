<details>
  <summary>Account</summary>

1. [**Enable MFA for Root User**](#enable-mfa-for-root-user)
</details>
<details>
  <summary>Storage</summary>

1. [**Encrypt EBS Volumes**](#encrypt-ebs-volume)
</details>

## Enable MFA for Root User
**Risk: Critical**

**Secures:** [Account](https://docs.aws.amazon.com/accounts/latest/reference/managing-accounts.html)<br/>

**Description**<br/>
The 'root' user account is the most privileged user in an AWS account. Multi-factor Authentication (MFA) adds an extra layer of protection on top of a username and password. 

**Reason**<br/>
To enhance the security of your root user credentials, we recommend that you follow the security best practice to activate multi-factor authentication (MFA) for your AWS account. Because the root user can perform sensitive operations in your account, adding this additional layer of authentication helps you to better secure your account. Multiple types of MFA are available.

**Remediation**<br/>
[Enable the MFA for 'root' account user](https://docs.aws.amazon.com/accounts/latest/reference/root-user-mfa.html)

## Encrypt EBS Volume
**Risk: Critical**

**Secures:** [Elastic Block Storage](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volumes.html)<br/>

**Description**<br/>
Elastic Compute Cloud (EC2) supports encryption at rest when using the Elastic Block Store (EBS) service. While disabled by default, forcing encryption at EBS volume creation is supported.

**Reason**<br/>
Encrypting data at rest reduces the likelihood that it is unintentionally exposed and can nullify the impact of disclosure if the encryption remains unbroken.

**Remediation**<br/>
[Enable EBS Encryption per Region](https://docs.aws.amazon.com/cli/latest/reference/ec2/enable-ebs-encryption-by-default.html)

## Enable CloudTrail for all Regions
**Risk: Critical**

**Description**<br/>
AWS CloudTrail is an AWS service that helps you enable governance, compliance, and operational and risk auditing of your AWS account. Actions taken by a user, role, or an AWS service are recorded as events in CloudTrail. Events include actions taken in the AWS Management Console, AWS Command Line Interface, and AWS SDKs and APIs.

**Reason**<br/>
Visibility into your AWS account activity is a key aspect of security and operational best practices. You can use CloudTrail to view, search, download, archive, analyze, and respond to account activity across your AWS infrastructure. 

**Remediation**<br/>
[Create your CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html)




