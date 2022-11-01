> # Paladin Installation (on AWS cloud)
## Overview
These instructions will install Paladin on AWS Cloud. Currently, Paladin is built to be deployed in AWS using managed services. There are 4 major components in Paladin:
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
  **PaladinCloud-Installer** with all the required prerequisites installed. Refer to the table below for region-specific AMI ids. Please use the same 
  to launch the installer machine. 
* If the AMI, **PaladinCloud-Installer** is not available in your region, please copy the AMI from any of the regions (listed in the table below) 
  before launching the machine. 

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

* AWS IAM Permission Installer needs an IAM account to launch and configure the AWS resources. Create an IAM account with full access to the AWS 
  services or temporarily assign Power user/Administrator permission. After the installation, you may remove the IAM account.
* Make sure that the docker service is running during the installation time.
* The installer box or machine from where the installation is happening should be on the same VPC or should be able to connect to MySQL DB.

**Note:** Our AMI is in AWS Linux and we continuously test our application using Amazon AWS Linux-based installer boards. If you want any other OS flavor, please raise a ticket [here](https://github.com/PaladinCloud/CE/issues/new/choose).

## Install and Deploy Paladin
The python installer script launches the above-listed AWS resources and configures them as required for the Paladin Cloud application. This also builds the application from the source code. The built JARs and Angular app are then deployed in AWS ECS.   
**Note:** Please review the release notes on the release [page](https://github.com/PaladinCloud/CE/releases/latest) before starting the installation.

### Create EC2 Instance from AMI
1. Go to the AWS Management Console.
2. Login using your credentials.
3. In the navigation bar at the top of the screen, Search **EC2** in the search box and select **EC2** from the displayed results.
This opens the EC2 dashboard.
4. From the left pane, go to **Images -> AMIs**
5. In the search bar on top, enter the AMI ID that you selected from the region-specific AMI ID table.
6. Select the **AMI ID** from the displayed results and click **Launch Instance from AMI**.
This opens the **Launch an Instance** page.
7. Name the Instance under the **Name and Tag** text box.
8. Scroll down to the **Application and OS Images (Amazon Machine Image)** section and select the AMI.
9. Under **Instance Type**, select **t2.large** or any instance greater than **t2.large**.
10. Scroll to **Key pair (Login)** section and click **Create new key pair**.
11. For name, enter a descriptive name for the key pair.
12. For **Key pair type**, choose **RSA**.
13. For **Private Key file format**, choose **.pem** 
14. Click **Create key pair**.
15. Ensure that the configure storage is set to **25gb**.
16. Click **Launch Instance**.
### Connect to EC2 Instance
1. Once the instance is launched successfully, click **View all instances**.
   This opens the **Instances** page.
2. Select the Instance from the displayed list of Instances.
3. Once the **Instance State** changes to **Running**, click **Connect**.
   This opens the Connect to Instance page.
4. Click **SSH client** and copy the **.pem** command.
5. Open your Terminal and change the directory with the command CD, where you downloaded your .pem file (generally, it is in the Downloads folder). 
6. Paste the copied command under downloads and press **Enter**.
7. After pressing **Enter**, a question will prompt to add the host to your **known_hosts** file. Enter **Yes**.
8. You are now logged into your AWS Instance.

### Install Paladin
1. Change the directory using the command CD to the CE directory.
2. Navigate to Releases and copy the latest release(tag) number from here [page](https://github.com/PaladinCloud/CE/releases/latest).
3. Fetch the tags
```
   git fetch --tags
   ```
4. Checkout to the tag number copied from the Releases [page](https://github.com/PaladinCloud/CE/releases/latest).
 ```
   git checkout <tag no>
   ```
   Example,
   ```
   git checkout 1.2.0
   ```
6. Create a **settings/local.py** file by copying from **settings/default.local.py**
7. Update **settings/local.py** file with the required values.

```
   VPC ID
   VPC CIDR
   SUBNET IDS (2 Subnets are required. Both the subnets should not be in the same AZ.)
```
8. Make authentication changes in **local.py** as required.

9. Specify the mandatory tags as per your organization policy in the **local.py** to ensure that all the installation resources are tagged 
          accordingly.

**Note:** By default, the Paladin Cloud application is not accessible from outside VPC. If you wish to
          make it publicly accessible (SECURITY RISK) please follow your organization&#39;s policy to expose a website to the Internet.

**Note:** To monitor Azure or GCP, please review the documentation [here](https://github.com/PaladinCloud/CE/wiki/Installation#monitoring-other-cloud-providers).

10. Update the AWS account details in **local.py**.

**Note:** Setting up SSL before the installation will save up to thirty minutes of time. Click [here](https://github.com/PaladinCloud/CE/wiki/How-to-Setup-SSL#how-to-setup-ssl) for the steps to set up SSL before installation.

11. Run the installer.

**Note:** This step may take several minutes(approximately 15-20 minutes), as the AWS resources need to be provisioned.
 ```
     sudo python3 manager.py install
 ```
12. Installation logs are available in the log directory.
 ```
    tail -f log/debug.log -> To see the debug log
    tail -f log/error.log -> To see the error log
    tail -f log/terraform_install.log -> To see Terraform Installation log
    tail -f log/terraform_destroy.log -> To see Terraform Destroy log
 ```
13. Once the installation is complete, go to the Paladin ELB URL to access the web application.
14. Use the default credentials given at the end of the installer.
15. In case of any failures, please check the troubleshooting steps [here](https://github.com/PaladinCloud/CE/wiki/Installation/_edit#troubleshooting).
## Uninstall
Run the following command to uninstall Paladin.
```
    sudo python3 manager.py destroy
```
**Note:** This command will terminate all the AWS resources created during installation.

## Troubleshooting

* Verify that the permissions required by the installer are correct.

* Verify that the Dependencies are installed properly.

* Please look at the common causes of the failures in the FAQs document [here](https://github.com/PaladinCloud/CE/wiki/Installation-FAQs).
* If the issues persist, contact CommunitySupport@PaladinCloud.io or raise an issue [here](https://github.com/PaladinCloud/CE/issues/new/choose).

## Monitoring other Cloud Providers
Paladin can monitor multiple AWS accounts. It can also monitor your Azure or GCP clouds. For enabling these, please review the below guides.

* [How to Connect to an AWS Account](https://github.com/PaladinCloud/CE/wiki/How-to-Add-an-AWS-Account)
* [How to Connect to an Azure Account](https://github.com/PaladinCloud/CE/wiki/How-to-Add-an-Azure-Account)
* [How to Connect to a GCP Account](https://github.com/PaladinCloud/CE/wiki/How-to-Add-a-GCP-Account)

## Limitations
AWS Fargate is not available in all AWS regions. Please visit [AWS Region Table](https://github.com/PaladinCloud/CE/wiki/Installation/_edit#region-specific-ami-ids) for more information on AWS regions and services.

## Important Links
* [How to Setup SSL](https://github.com/PaladinCloud/CE/wiki/How-to-Setup-SSL#how-to-setup-ssl)
* [Upgrade Redeploy Paladin](https://github.com/PaladinCloud/CE/wiki/How-to-Upgrade-Redeploy-Paladin#upgraderedeploy-paladin)
* [Scale Up Paladin Infrastructure](https://github.com/PaladinCloud/CE/wiki/How-to-Scale-Paladin-Infrastructure#how-to-scale-paladin-infrastructure)
* [List of AWS Resources Created by the Installer](https://github.com/PaladinCloud/CE/wiki/List-of-AWS-Resources-Created-by-the-Installer#list-of-aws-resources-created-by-the-installer)
* [Changing the Scheduler Interval for Running the Jobs and Rules](https://github.com/PaladinCloud/CE/wiki/Changing-the-Scheduler-Interval-for-Running-the-Jobs-and-Rules#changing-the-scheduler-interval-for-running-the-jobs-and-rules)