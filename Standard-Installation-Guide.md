This document describes the detailed installation process of Paladin Cloud on AWS Cloud. If you want a Quick Installation, click [here](https://github.com/PaladinCloud/CE/wiki/Quick-Installation-Guide#quick-installation-guide).

## Install and Deploy Paladin Cloud
Please note that if the AMI, **PaladinCloud-Installer**, is unavailable in your region, copy the AMI from any other region (listed in the table below) before launching the machine. 

### Region-Specific AMI IDs

|Region | AMI ID |
|:----: | :---:  |
| Us-east-1(N. Virginia) | ami-08fe6537d003e100d |
| Us-east-2(Ohio) | ami-0c72761d90a289a72 |
| Us-west-1(N. California) | ami-0a27b07625c74cf3c |
| Us-west-2(Oregon) | ami-03e2babb4296bdd60 |

**Note:** Please review the release notes on the Release [page](https://github.com/PaladinCloud/CE/releases/latest) before starting the installation.

### Create EC2 Instance from AMI
1. Go to the AWS Management Console.
2. Login using your credentials.
3. In the navigation bar at the top of the screen, Search **EC2** in the search box and select **EC2** from the displayed results.
This opens the EC2 dashboard.
4. From the left pane, go to **Images -> AMIs**
5. In the search bar on top, enter the AMI ID you selected from the region-specific AMI ID table.
6. Select the **AMI ID** from the displayed results and click **Launch Instance from AMI**. 

   This opens the **Launch an Instance** page.
7. Name the Instance under the **Name and Tag** text box.
8. Scroll down to the **Application and OS Images (Amazon Machine Image)** section and select the AMI.
9. Under **Instance Type**, select **t2.large** or any instance greater than **t2.large**.
10. Scroll to **Key pair (Log in)** section and click **Create new key pair**.
11. For name, enter a descriptive name for the key pair.
12. For **Key pair type**, choose **RSA**.
13. For **Private Key file format**, choose **.pem** 
14. Click **Create key pair**.
15. Ensure the configured storage is set to **25GB**.
16. Click **Launch Instance**.

### Connect to EC2 Instance
1. Once the instance is launched successfully, click **View All Instances**.
   This opens the **Instances** page.
2. Select the Instance from the displayed list of Instances.
3. Once the **Instance State** changes to **Running**, click **Connect**.
   This opens the Connect to Instance page.
4. Click **SSH client** and copy the **.pem** command.
5. Open your Terminal and change the directory with the command cd, where you downloaded your .pem file (generally, it is in the Downloads folder). 
6. Paste the copied command under downloads, change the user from **root** to **ec2-user**, then press **Enter**.
7. After pressing **Enter**, a question will prompt to add the host to your **known_hosts** file. Enter **Yes**.
8. You are now logged into your AWS Instance.

## Install Paladin Cloud
1. Navigate to Releases and copy the latest release(tag) number from here [page](https://github.com/PaladinCloud/CE/releases/latest).
2. Change the directory using the command cd to the **CE** directory.
3. Fetch the tags.
```
  git fetch --tags
   ```
4. Checkout to the tag number copied from the Releases [page](https://github.com/PaladinCloud/CE/releases/latest).
 ```
   git checkout <tag no>
   ```
   Example,
   ```
     git checkout chore/s3_fix_v2.0.2

   ```

**Note:** For the release 2.0.2, please checkout to **chore/s3_fix_v2.0.2** branch

 
5. Change the directory using the command cd to the **installer** directory. Then create a **settings/local.py** file by copying from **settings/default.local.py** 

   ```cp settings/default.local.py settings/local.py```

6. Update **settings/local.py** file with the following values:

   1. Fill in the VPC information:

      ``VPC = {``
         ``"ID": "Type_you_VPCID_Here",``
         ``"CIDR_BLOCKS": ["Type_your_CIDR Blocks_Number_Here"],``
         ``"SUBNETS": ["Type_The_Subnets_Here"]``
      ``}``

   2. Fill in the AWS region:

      `AWS_REGION = "AWS_REGION_WHERE_YOU_ARE_TRYING_TO_DEPLOY"`

   3. Add the authentication mechanism you wish to choose in local.py. Click [here](https://github.com/PaladinCloud/CE/wiki/Select-AWS-Authentication-Mechanism) for detailed information on authentication steps.
   4. Specify the mandatory tags per your organization policy in the **local.py** to ensure that all the installation resources are tagged accordingly.


7. Update the respective cloud account ([AWS](https://github.com/PaladinCloud/CE/wiki/Add-an-AWS-Account), [Azure](https://github.com/PaladinCloud/CE/wiki/Add-an-Azure-Subscription), and [GCP](https://github.com/PaladinCloud/CE/wiki/Add-a-GCP-Project)) details in local.py to monitor them using Paladin Cloud. 

**Note:** By default, the Paladin Cloud application is not accessible from outside VPC. If you wish to
          make it publicly accessible (SECURITY RISK), please follow your organization&#39;s policy to expose a website to the Internet. 
Amazon Cognito requires an SSL for the callback to function, so an SSL is required.
Since Paladin Cloud installs in AWS, at a minimum, you will need to add the ```Account ID``` and ```Account Name``` for the AWS account Paladin Cloud is installed in.

Paladin Cloud supports three modes of deployment: HTTP, HTTPS internal, and HTTPS external. You can select the suitable mode of deployment.

8. Click [here](https://github.com/PaladinCloud/CE/wiki/Deploy-Paladin-Cloud) to check and copy the configuration for the deployment mode you want to select.

9. Add a Cognito Admin User Email ID and a unique domain name
```
   COGNITO_ADMIN_EMAIL_ID = "" #email_id of admin user 
   COGNITO_DOMAIN = ""         #example xyzpaladincloud
```

An email with an auto-generated password will be sent to the admin email id after the installation is completed. 

10. Run the installer.

**Note:** This step may take approximately 15-20 minutes as the AWS resources need to be provisioned.
 ```
     sudo python3 manager.py install
 ```
11. Installation logs are available in the log directory.
 ```
    tail -f log/debug.log -> To see the debug log
    tail -f log/error.log -> To see the error log
    tail -f log/terraform_install.log -> To see Terraform Installation log
    tail -f log/terraform_destroy.log -> To see Terraform Destroy log
 ```
Once the installation process is finished, a window named "output" is displayed on the screen. This window contains vital information about the URL, hostname, and other essential credentials.

12. Go to the URL mentioned in the window and click **Login**

13. Enter the admin email id and password you received on the admin email id and click **Sign In**.

You will be prompted to create a new password. Once you create the password, you can access the web application. 

Click [here](https://github.com/PaladinCloud/CE/wiki/Connect-to-the-Portal-after-Installation) for the steps to connect to the portal. 

14. In case of any failures, please check the troubleshooting steps [here](https://github.com/PaladinCloud/CE/wiki/Paladin-Cloud-Installation-(On-AWS-Cloud)#troubleshooting).
