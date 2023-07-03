![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----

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
* The Paladin Cloud installer is developed using Python and Terraform. You need an EC2 instance to start the installation. The Standard Installation Guide gives [detailed steps for creating an EC2 Instance](https://github.com/PaladinCloud/CE/wiki/Standard-Installation-Guide#create-ec2-instance-from-ami). We have a public AMI 
PaladinCloud-Installer with all the required prerequisites installed. Refer to the table below for region-specific AMI ids. Please use the same to launch the installer machine. 
* If the AMI PaladinCloud-Installer is not available in your region, please copy the AMI from any of the regions (listed in the table below) before launching the machine. 

**Note:** Please let us know if your region is not on the list. We will make it available for your region soon.

### Region-Specific AMI IDs

|Region | AMI ID |
|:----: | :---:  |
| Us-east-1(N. Virginia) | ami-08df36c73fe3accdd |
| Us-east-2(Ohio) | ami-05f2b1603cd47216c |
| Us-west-1(N. California) | ami-04f5c62859403bd70 |
| Us-west-2(Oregon) | ami-0ec42780754662b56 |

* Use the following configuration:
```
 Recommended instance type: t2.large (Minimum 8GB memory and 25GB disk space) or more
    VPC: Same as where Paladin Cloud is desired to be installed. 
    **This is required for the installer script to connect to MySQL DB**
```
* AWS IAM Permission Installer needs an IAM account to launch and configure the AWS resources. Create an IAM User, IAM Role, or Assume Role with full access to the AWS services [listed below](https://github.com/PaladinCloud/CE/wiki/Paladin-Cloud-Installation-(On-AWS-Cloud)#list-of-aws-services) or temporarily assign Power user/Administrator permission. After the installation, you may remove the IAM User, IAM Role, or Assume role (which you created). Click [here](https://github.com/PaladinCloud/CE/wiki/Select-AWS-Authentication-Mechanism) to see the Authentication Mechanism options. 

* Make sure that the docker service is running during the installation time.
To check if the docker service is running, go to the EC2 terminal and run the following command:

`sudo systemctl docker status`

If the docker is running, it will show 'active (running)' and if the docker is not running, please run the following command:

`sudo systemctl start docker`

* The installer box or machine from where the installation is happening should be on the same VPC or should be able to connect to MySQL DB created by the installer.
* You need to have a minimum of one VPC and two subnets
* You also need an SSL certificate in ACM. Click [here](https://github.com/PaladinCloud/CE/wiki/How-to-Obtain-a-Self-Signed-Certificate) for information on getting the SSL certificate.


**Note:** Our AMI is on AWS Linux, and we continuously test our application using Amazon AWS Linux-based installer boards. If you want any other OS flavor, please raise a ticket [here](https://github.com/PaladinCloud/CE/issues/new/choose).

Our Installation Guide is available in two formats: Quick Installation and Standard Installation.

## Quick Installation Guide
Click [here](https://github.com/PaladinCloud/CE/wiki/Quick-Installation-Guide#quick-installation-guide) for the Quick Installation Guide with minimal instructions for those already comfortable with performing such installations.

## Standard Installation Guide
Click [here](https://github.com/PaladinCloud/CE/wiki/Standard-Installation-Guide#standard-installation-guide) for the Standard Installation Guide with detailed step-by-step instructions to install Paladin Cloud.

## Status
If you need to check the status after deployment, use the following command:

`$ sudo python3 manager.py status`

This command gives the list of resources deployed in AWS. It also gives DB details, user, password, and ALB URL.

## Redeploy Paladin Cloud
Please use the redeploy option to make changes and rerun the Install. Click [here](https://github.com/PaladinCloud/CE/wiki/Upgrade-or-Redeploy-Paladin) for steps to Redeploy Paladin Cloud.
 
## Uninstall
If you need to remove Paladin Cloud, run the following command to uninstall Paladin Cloud.

`$ sudo python3 manager.py destroy`
 
**Note:** This command will terminate all the AWS resources created during installation.

## Troubleshooting
Please refer to the [Troubleshooting Guide](https://github.com/PaladinCloud/CE/wiki/Troubleshooting-Guide) for a list of common errors and their resolutions. For community support, post in the #installation channel on Paladin Cloud's [Slack instance](http://paladincloudcommunity.slack.com/).


## Monitoring other Cloud Providers
Paladin Cloud can monitor multiple AWS accounts. It can also monitor your Azure or GCP clouds. To enable these, please review the below guides.

* [How to Connect to an AWS Account](https://github.com/PaladinCloud/CE/wiki/Add-an-AWS-Account)
* [How to Connect to an Azure Account](https://github.com/PaladinCloud/CE/wiki/Add-an-Azure-Account)
* [How to Connect to a GCP Account](https://github.com/PaladinCloud/CE/wiki/Add-a-GCP-Account)

## Limitations
AWS Fargate is not available in all AWS regions. Please visit [AWS Region Table](https://github.com/PaladinCloud/CE/wiki/Installation/_edit#region-specific-ami-ids) for more information on AWS regions and services.

## List of AWS Services
* CloudWatchFullAccess
*  AmazonEC2FullAccess
*  IAMFullAccess
*  AmazonRDSFullAccess
*  AmazonS3FullAccess
*  AmazonESFullAccess
*  AmazonEC2ContainerRegistryFullAccess
*  AWSBatchFullAccess
*  AmazonECS_FullAccess
*  AWSLambda_FullAccess
*  AmazonCognitoPowerUser


## Important Links
* [Upgrade Redeploy Paladin Cloud](https://github.com/PaladinCloud/CE/wiki/Upgrade-or-Redeploy-Paladin-Cloud)
* [Scale Up Paladin Cloud Infrastructure](https://github.com/PaladinCloud/CE/wiki/Scale-Paladin-Cloud-Infrastructure)
* [List of AWS Resources Created by the Installer](https://github.com/PaladinCloud/CE/wiki/List-of-AWS-Resources-Created-by-the-Installer)
* [Changing the Scheduler Interval for Running the Jobs and Rules](https://github.com/PaladinCloud/CE/wiki/Changing-the-Scheduler-Interval-for-Running-the-Jobs-and-Rules)
* [How to Add and Select AWS Authentication Mechanism](https://github.com/PaladinCloud/CE/wiki/Select-AWS-Authentication-Mechanism)
* [Connecting to the Portal after the Installation](https://github.com/PaladinCloud/CE/wiki/Connect-to-the-Portal-after-Installation)
* [Five Main Commands of Paladin Cloud](https://github.com/PaladinCloud/CE/wiki/Five-Main-Commands-of-Paladin-Cloud)

<img referrerpolicy="no-referrer-when-downgrade" src="https://static.scarf.sh/a.png?x-pxid=fc54180c-b731-4811-bd0b-c2f05d336bad" />
