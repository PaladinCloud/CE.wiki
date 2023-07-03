![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
This document describes the detailed installation process of Paladin Cloud on AWS Cloud. If you want a Quick Installation, click [here](https://github.com/PaladinCloud/CE/wiki/Quick-Installation-Guide#quick-installation-guide).

## Install and Deploy Paladin Cloud
Please note that if the AMI, **PaladinCloud-Installer**, is unavailable in your region, copy the AMI from any other region (listed in the table below) before launching the machine. 

### Region-Specific AMI IDs

|Region | AMI ID |
|:----: | :---:  |
| Us-east-1(N. Virginia) | ami-08df36c73fe3accdd |
| Us-east-2(Ohio) | ami-05f2b1603cd47216c |
| Us-west-1(N. California) | ami-04f5c62859403bd70 |
| Us-west-2(Oregon) | ami-0ec42780754662b56 |

**Note:** Please review the release notes on the Release [page](https://github.com/PaladinCloud/CE/releases/latest) before starting the installation.

### Create EC2 Instance from AMI
1. Go to the AWS Management Console.
2. Login using your credentials.
3. In the navigation bar at the top of the screen, Search **EC2** in the search box and select **EC2** from the displayed results.
This opens the EC2 dashboard.
4. From the left pane, go to **Images -> AMIs**
5. Select **Public Images** from the drop-down list before the search bar.
6. In the search bar on top, enter the AMI ID you selected from the [region-specific AMI ID table](https://github.com/PaladinCloud/CE/wiki/Standard-Installation-Guide/_edit#region-specific-ami-ids).
7. Select the **AMI ID** from the displayed results and click **Launch Instance from AMI**. 

   This opens the **Launch an Instance** page.
8. Name the Instance under the **Name and Tag** text box.
9. Scroll down to the **Application and OS Images (Amazon Machine Image)** section and select the AMI from under **AMI from Catalog**.
10. Under **Instance Type**, select **t2.large** or any instance greater than **t2.large**.
11. Scroll to **Key pair (Log in)** section and click **Create new key pair**.
12. For name, enter a descriptive name for the key pair.
13. For **Key pair type**, choose **RSA**.
14. For **Private Key file format**, choose **.pem** 
15. Click **Create key pair**.
A .pem file is generated with the name you gave for the new Key pair. This is generally available under the **Downloads** folder in your system.
16. Under the **Launch Instance Page,** scroll down to **Configure Storage** and ensure the configured storage is set to **25GB**.
17. Click **Launch Instance** on the right.
Once the Instance is launched successfully, you will get a confirmation message along with the Instance ID.'

### Connect to EC2 Instance
1. Once the instance is launched successfully, click the Instances tab on the left and click **Instances**.
   This opens the **Instances** page.
2. Select the Instance you created from the displayed list of Instances.
You can see the progress of **Instance State** and **Status Check.**
3. Once the **Instance State** changes to **Running**, and **Status Check** changes to **Passed**, click **Connect** on the top of the page.
   This opens the Connect to Instance page.
4. Click **SSH client** tab and copy the **.pem** command.
5. Open your Terminal and change the directory with the command cd, where you downloaded your .pem file (generally, it is in the Downloads folder). 
6. Paste the copied command under downloads, change the user from **root** to **ec2-user**, then press **Enter**.

There are two options to change the user from root to ec2-user. One option is changing it in the terminal by copying the example from the SSH client tab, replacing **root** with **ec2-user**, and pasting the command.

The second option is to go back to EC2 Instance connect on the AWS console, and under **user**, type **ec2-user** and click connect.**

7. After pressing **Enter**, a question will prompt to add the host to your **known_hosts** file. Enter **Yes**.
8. You are now logged into your AWS EC2 Instance.

## Install Paladin Cloud
1. Navigate to Releases and copy the latest release(tag) number from here [page](https://github.com/PaladinCloud/CE/releases/latest).

2. Clone the repository in EC2.
```
  git clone --branch  chore/s3_fix_v2.0.2 https://github.com/PaladinCloud/CE.git
   ```
 
3. Change the directory to the **installer** directory using the command **cd CE/installer**. 

4. Create a **settings/local.py** file by copying from **settings/default.local.py** 

   ```cp settings/default.local.py settings/local.py```

5. Update the **settings/local.py** file with the necessary values. Follow the steps below to copy the values:

     1. Obtain the required values from the AWS Console:
         1. Go to the AWS Console.
         1. Navigate to **EC2 -> Instances** and select the instance you created.
         1. In the Instance Summary, click the VPC link.
         1. From the list of VPCs, choose the desired VPC to display its details.
         1. Go to the Resource Map tab and note the VPC ID and at least two subnets.
         1. Switch to the CIDRs tab and copy the CIDR number.
         1. Additionally, take note of the AWS region displayed at the top of the page.

   2. Update the settings/local.py file with the obtained values:
         1. Fill in the VPC information:

           ``VPC = {``
              ``"ID": "Type_you_VPCID_Here",``
              ``"CIDR_BLOCKS": ["Type_your_CIDR Blocks_Number_Here"],``
              ``"SUBNETS": ["Type_The_Subnets_Here"]``
           ``}``

        2. Fill in the AWS region:

           `AWS_REGION = "AWS_REGION_WHERE_YOU_ARE_TRYING_TO_DEPLOY"`

**Note:** Make sure to replace the placeholders ("Type_your_VPCID_Here," "Type_your_CIDR_Blocks_Number_Here," "Type_The_Subnets_Here," and "AWS_REGION_WHERE_YOU_ARE_TRYING_TO_DEPLOY") with the actual values you obtained from the AWS Console.

   3. Add the authentication mechanism you wish to choose in local.py. Click [here](https://github.com/PaladinCloud/CE/wiki/Select-AWS-Authentication-Mechanism) for detailed information on authentication steps.
   4. Specify the mandatory tags per your organization policy in the **local.py** to ensure that all the installation resources are tagged accordingly.

**Note:** Mandatory tags are the resources you wish to monitor (for example, Application, Environment, Resource, etc.) available in local.py. Enforcing mandatory tags enables you to establish consistent resource management, cost control, compliance, and security practices. 

6. Update the respective cloud account ([AWS](https://github.com/PaladinCloud/CE/wiki/Add-an-AWS-Account), [Azure](https://github.com/PaladinCloud/CE/wiki/Add-an-Azure-Subscription), and [GCP](https://github.com/PaladinCloud/CE/wiki/Add-a-GCP-Project)) details in local.py to monitor them using Paladin Cloud. 

**Note:** By default, the Paladin Cloud application is not accessible from outside VPC. If you wish to
          make it publicly accessible (SECURITY RISK), please follow your organization&#39;s policy to expose a website to the Internet. 
Amazon Cognito requires an SSL for the callback to function, so an SSL is required.
Since Paladin Cloud installs in AWS, at a minimum, you will need to add the ```Account ID``` and ```Account Name``` for the AWS account Paladin Cloud is installed in.

Paladin Cloud supports three modes of deployment: HTTP, HTTPS internal, and HTTPS external. You can select the suitable mode of deployment.

7. Click [here](https://github.com/PaladinCloud/CE/wiki/Deploy-Paladin-Cloud) to check and copy the configuration for the deployment mode you want to select.

8. Add a Cognito Admin User Email ID and a unique domain name
```
   COGNITO_ADMIN_EMAIL_ID = "" #email_id of admin user 
   COGNITO_DOMAIN = ""         #example xyzpaladincloud
```

An email with an auto-generated password will be sent to the admin email id after the installation is completed. 

9. Run the installer.

**Note:** This step takes time as the AWS resources need to be provisioned.
 ```
     sudo python3 manager.py install
 ```
10. Installation logs are available in the log directory.
 ```
    tail -f log/debug.log -> To see the debug log
    tail -f log/error.log -> To see the error log
    tail -f log/terraform_install.log -> To see Terraform Installation log
    tail -f log/terraform_destroy.log -> To see Terraform Destroy log
 ```
Once the installation process is finished, a window named "output" is displayed on the screen. This window contains vital information about the URL, hostname, and other essential credentials.

11. Go to the URL mentioned in the window and click **Login**

12. Enter the admin email id and password you received on the admin email id and click **Sign In**.

You will be prompted to create a new password. Once you create the password, you can access the web application. 

Click [here](https://github.com/PaladinCloud/CE/wiki/Connect-to-the-Portal-after-Installation) for the steps to connect to the portal. 

13. In case of any failures, please check the troubleshooting steps [here](https://github.com/PaladinCloud/CE/wiki/Paladin-Cloud-Installation-(On-AWS-Cloud)#troubleshooting).
