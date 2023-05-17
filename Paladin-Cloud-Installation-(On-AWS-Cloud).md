# Overview
This document describes the installation process of Paladin Cloud. Currently, Paladin is built to be deployed in AWS using managed services. There are 4 major components in Paladin:
* Paladin Rule Engine
* Paladin Web Application (UI & APIs)
* Paladin Inventory Collector
* Paladin Data Management

```
Paladin Rule Engine                  : CloudWatch Rules, Lambda, AWS Batch

Paladin Web Application (UI & APIs)  : AWS ECS, Fargate

Paladin Inventory Collector          : Cloudwatch Rules, AWS Batch

Paladin Data Management              : AWS ElasticSearch, RDS, S3
```

## Prerequisites
* The Paladin installer is developed using Python and Terraform. You need an EC2 instance to start the installation. We have a public AMI 
PaladinCloud-Installer with all the required prerequisites installed. Refer to the table below for region-specific AMI ids. Please use the same to launch the installer machine. 
* If the AMI, PaladinCloud-Installer is not available in your region, please copy the AMI from any of the regions (listed in the table below) before launching the machine. 

**Note:** Please let us know if your region is not on the list. We will make it available for your region soon.

### Region-Specific AMI IDs

|Region | AMI ID |
|:----: | :---:  |
| Us-east-1(N. Virginia) | ami-08fe6537d003e100d |
| Us-east-2(Ohio) | ami-0c72761d90a289a72 |
| Us-west-1(N. California) | ami-0a27b07625c74cf3c |
| Us-west-2(Oregon) | ami-03e2babb4296bdd60 |

* Use the following configuration:
```
 Recommended instance type: t2.large (Minimum 8GB memory and 25GB disk space) or more
    VPC: Same as where Paladin Cloud is desired to be installed. 
    **This is required for the installer script to connect to MySQL DB**
```
* AWS IAM Permission Installer needs an IAM account to launch and configure the AWS resources. Create an IAM account with full access to the AWS services (listed below) or temporarily assign Power user/Administrator permission. After the installation, you may remove the IAM account. This permission/role is used to [select the authentication type](https://github.com/PaladinCloud/CE/wiki/Select-AWS-Authentication-Mechanism) within local.py before installation.
* Make sure that the docker service is running during the installation time.
* The installer box or machine from where the installation is happening should be on the same VPC or should be able to connect to MySQL DB.
* You need to have a minimum of one VPC and two subnets
* You also need an SSL certificate in ACM. Click [here](https://github.com/PaladinCloud/CE/wiki/Deploy-Paladin-Cloud) for information on getting the SSL certificate.


**Note:** Our AMI is in AWS Linux and we continuously test our application using Amazon AWS Linux-based installer boards. If you want any other OS flavor, please raise a ticket [here](https://github.com/PaladinCloud/CE/issues/new/choose).

Our Installation Guide is available in two formats: Quick Installation and Standard Installation.

## Quick Installation Guide
Click [here](https://github.com/PaladinCloud/CE/wiki/Quick-Installation-Guide#quick-installation-guide) for the Quick Installation Guide with minimal instructions for those already comfortable with performing such installations.

## Standard Installation Guide
Click [here](https://github.com/PaladinCloud/CE/wiki/Standard-Installation-Guide#standard-installation-guide) for the Standard Installation Guide with detailed step-by-step instructions to install Paladin Cloud.

## Status
If you need to check the status after deployment, use the following command:

`Sudo python3 manager.py status`

This command gives the list of resources deployed in AWS. It also gives DB details, user, password, and ALB URL.

## Redeploy Paladin Cloud
Please use the redeploy option to make changes and rerun the Install. Click [here](https://github.com/PaladinCloud/CE/wiki/Upgrade-or-Redeploy-Paladin) for steps to Redeploy Paladin Cloud.
 
## Uninstall
If you need to remove Paladin Cloud, run the following command to uninstall Paladin Cloud.

`Sudo python3 manager.py destroy`
 
**Note:** This command will terminate all the AWS resources created during installation.

## Troubleshooting
Below is a list of common errors and their resolutions. For community support, post in the #installation channel on Paladin Cloud's [Slack instance](http://paladincloudcommunity.slack.com/).

**Error message:** Invalid VPC ID

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/TroubleShoot_InvalidVPCiD.png" width="800">

You get this error when the VPC configuration is incorrect.
**Resolution:** Please check for and update the missing semi-colon in local.py

**Error message:** Unable to locate credentials

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/Troubleshoot_UnableToLocateCredentials.png" width="800">


**Resolution:** 
* Check if the IAM role is attached to the EC2 instance
* Check the error.log file 

**Error message:** Resource existence check failed.

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/TroubleShoot_ResourceExistenceCheckFailed.png" width="800">


**Resolution:** This means there is already an installation of Paladin Cloud. Delete all existing resources to replace the existing instance or go to local.py and change the value of RESOURCE_NAME_PREFIX to create a second instance.

**Error Message:** Target Group Not Found

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/TroubleShoot_Redeployment.png" width="800">

**Resolution:** Please run the sudo redeploy command again.

**Error Message:** S3 Error during Installation

**Resolution:**
1. Run the command sudo python3 manager.py destroy.
2. Remove the existing "CE" directory by running rm -rf CE. Before deleting the directory, copy the "local.py" file.
3. Clone the repository using git clone https://github.com/PaladinCloud/CE.git.
4. Checkout the branch "chore/s3_fix_v2.0.2" using git checkout chore/s3_fix_v2.0.2.
5. Navigate to the "CE/installer" directory.
6. Update the "local.py" file in the "settings" directory.
7. Run sudo python3 manager.py install.

**Error Message:** "Please wait while we fetch your access roles..." error
**Resolution 1:** If deploying as HTTP, ensure the SSL certificate ARN in local.py is updated for internal deployment with HTTP and a self-signed certificate. Click [here](https://github.com/PaladinCloud/CE/wiki/Deploy-Paladin-Cloud#internal-deployment-with-http-and-self-signed-certificate) for more information on deploying Paladin Cloud with HTTP and Self Signed Certificate.

**Resolution 2:** Verify that all tasks in ECS are running.

**Resolution 3:** If the AWS service quota limit for AWS Fargate VCPU is less than 18, the task will not be in a running state. Check the service quota limit and request an increase.


**Error:** Not seeing violations immediately after installation

**Resolution:** 
Violations typically take about 30 minutes to appear. If you do not see the violations even after 30 mins, follow the steps given below:

**For AWS:**
Check the collector logs for the error **"error getting credentials for account"** by following these steps:
1. Go to AWS Console -> Batch -> Job -> Search.
2. Select Paladin Cloud Data from the dropdown and click AWS-Data-Collector-job.
3. Click the link under the Log stream name to view log events.
4. Search for **Error getting Credentials for the account**.
If the error is found, verify the IAM role in the target account and the IAM policy in the base account.
 
**For Azure:**
1. Navigate to batch job, select the Paladin data queue, and search for pacbot-azure-discovery-job
2. Open the job details and click log stream. This will open the CloudWatch logs for the Azure data collection job
3. Search for com.microsoft.aad.adal4j.AcquireTokenCallable failed or com.microsoft.aad.adal4j.AuthenticationException
 
If the account setup is wrong, you'll find the following in the logs:
`2023-05-12 07:25:08  [pool-1-thread-1] ERROR c.m.aad.adal4j.AuthenticationContext - [Correlation ID: 4da4f6c0-fb54-44fc-bb70-8e03d14a18f8] Execution of class com.microsoft.aad.adal4j.AcquireTokenCallable failed.`
`com.microsoft.aad.adal4j.AuthenticationException: {`
    `"error": "invalid_client",`
    `"error_uri": "https://login.microsoftonline.com/error?code=7000215"`
`}`	

4. In this case, refer to the plugin configuration screen to correctly setup the Azure account, and make sure the client secret has not expired
	a. Go to Azure active directory
	b. Navigate to App registration and register a new application
	c. Once registered, click on Client credentials and create a new client secret
	d. Get the client secret value, clientId and tenantId

**For GCP** 
1. Navigate to batch job, select the paladin-data queue, and search for **pacbot-gcp-discovery-job**
2. Open the job details and click the log stream. This opens the CloudWatch logs for the GCP data collection job
3. Search for GCPCredentialsProvider - Error or java.io.IOException: Invalid PKCS#8 data

If the account setup is wrong, you'll find the following in the logs
   `2023-05-12 07:31:53  [main] ERROR c.t.p.g.i.a.GCPCredentialsProvider - Error:: {}`
`java.io.IOException: Invalid PKCS#8 data.`

4. In this case, refer to the plugin configuration screen to correctly setup the GCP account, and make sure service account keys have not expired
	a. Go to GCP IAM, navigate to the service account
	b. Grant this service account owner access to the project
	c. Create a key for the service account in JSON format
	d. Copy the contents of JSON key file

**Error Message:** Error - Unable to create a load balancer with this ARN.

**Resolution:** Ensure that the ARN is not in a pending state for the ACM certificate. The installation will fail if the certificate is not valid.


**Error:** Maven build failure error

**Resolution:** If you previously destroyed/uninstalled Paladin Cloud and encounter Maven errors during reinstallation:
If you see **BUILD FAILURE** in the Maven build.log file, follow these steps:
1. Go to **"webapp/src/config/configuration.ts"** and replace **"configuration.ts"** with the latest release from [here](https://github.com/PaladinCloud/CE/blob/2.0.2/webapp/src/config/configurations.ts).
 
After making the changes, return to the installer directory and redeploy Paladin Cloud. 
Refer to the [Deploy Paladin Cloud documentation](https://github.com/PaladinCloud/CE/wiki/Deploy-Paladin-Cloud).


**Question:** Do I have to redeploy Paladin Cloud when adding new accounts?
No, you don't need to redeploy. Instead, you can just perform an upgrade that takes around 5 minutes. Redeployment takes 30-45 minutes.
For upgrading Paladin Cloud, refer to [Upgrading Paladin Cloud] (https://github.com/PaladinCloud/CE/wiki/Five-Main-Commands-of-Paladin-Cloud#upgrade). 


Along with the above errors, please verify the following:
* Verify that the permissions required by the installer are correct.
* Verify that the Dependencies are installed properly.
* Verify that EC2 Instance VPC and VPC for Paladin Cloud installation are the same. 
* Please look at the common causes of the failures in the FAQs document [here](https://github.com/PaladinCloud/CE/wiki/Installation-FAQs).
* If the issues persist, contact CommunitySupport@PaladinCloud.io or raise an issue [here](https://github.com/PaladinCloud/CE/issues/new/choose).

## Monitoring other Cloud Providers
Paladin Cloud can monitor multiple AWS accounts. It can also monitor your Azure or GCP clouds. To enable these, please review the below guides.

* [How to Connect to an AWS Account](https://github.com/PaladinCloud/CE/wiki/Add-an-AWS-Account)
* [How to Connect to an Azure Account](https://github.com/PaladinCloud/CE/wiki/Add-an-Azure-Account)
* [How to Connect to a GCP Account](https://github.com/PaladinCloud/CE/wiki/Add-a-GCP-Account)

## Limitations
AWS Fargate is not available in all AWS regions. Please visit [AWS Region Table](https://github.com/PaladinCloud/CE/wiki/Installation/_edit#region-specific-ami-ids) for more information on AWS regions and services.

## Important Links
* [Upgrade Redeploy Paladin Cloud](https://github.com/PaladinCloud/CE/wiki/Upgrade-or-Redeploy-Paladin-Cloud)
* [Scale Up Paladin Cloud Infrastructure](https://github.com/PaladinCloud/CE/wiki/Scale-Paladin-Cloud-Infrastructure)
* [List of AWS Resources Created by the Installer](https://github.com/PaladinCloud/CE/wiki/List-of-AWS-Resources-Created-by-the-Installer)
* [Changing the Scheduler Interval for Running the Jobs and Rules](https://github.com/PaladinCloud/CE/wiki/Changing-the-Scheduler-Interval-for-Running-the-Jobs-and-Rules)
* [How to Add and Select AWS Authentication Mechanism](https://github.com/PaladinCloud/CE/wiki/Select-AWS-Authentication-Mechanism)
* [Connecting to the Portal after the Installation](https://github.com/PaladinCloud/CE/wiki/Connect-to-the-Portal-after-Installation)
* [Five Main Commands of Paladin Cloud](https://github.com/PaladinCloud/CE/wiki/Five-Main-Commands-of-Paladin-Cloud)