![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
This document describes the quick installation process of Paladin Cloud on AWS Cloud. If you need detailed instructions, use the [Standard Installation Guide](https://github.com/PaladinCloud/CE/wiki/Standard-Installation-Guide#standard-installation-guide).

# Install and Deploy Paladin Cloud
Please note that if the AMI, **PaladinCloud-Installer**, is unavailable in your region, copy the AMI from any other region (listed in the table below) before launching the machine. 

### Region-Specific AMI IDs

|Region | AMI ID |
|:----: | :---:  |
| Us-east-1(N. Virginia) | ami-08df36c73fe3accdd |
| Us-east-2(Ohio) | ami-05f2b1603cd47216c |
| Us-west-1(N. California) | ami-04f5c62859403bd70 |
| Us-west-2(Oregon) | ami-0ec42780754662b56 |

1. Create EC2 Instance from AMI.
2. Connect to EC2 Instance.
3. Once logged in to your AWS Instance, change the directory using the command CD to the **CE** directory.
4. Navigate to **Releases** and copy the latest release(tag) number from here [page](https://github.com/PaladinCloud/CE/releases/latest).
5. Clone the repository.
```
  git clone --branch  chore/s3_fix_v2.0.2 https://github.com/PaladinCloud/CE.git
   ```
6. Change the directory to the **installer** directory using the command **cd CE/installer**. Create a **settings/local.py** file by copying from **settings/default.local.py**
7. Update **settings/local.py** file with the following values:

```
   VPC = {
    "ID": "vpc-1",
    "CIDR_BLOCKS": ["10.0.0.0/16"],
    "SUBNETS": ["subnet-1", "subnet-2"]
   }
   AWS_REGION = "AWS_REGION_WHERE_YOU_ARE_TRYING_TO_DEPLOY"
```
   - Add the authentication mechanism you wish to choose in local.py. Click [here](https://github.com/PaladinCloud/CE/wiki/Select-AWS-Authentication-Mechanism) for detailed information on authentication steps.

   - Specify the mandatory tags as per your organization policy in the **local.py** to ensure that all the installation resources are tagged accordingly. 

8. Update the respective cloud account ([AWS](https://github.com/PaladinCloud/CE/wiki/Add-an-AWS-Account), [Azure](https://github.com/PaladinCloud/CE/wiki/Add-an-Azure-Account), and [GCP](https://github.com/PaladinCloud/CE/wiki/Add-a-GCP-Account) details in local.py to monitor them using Paladin Cloud. Since Paladin Cloud installs in AWS, at a minimum, you should add the ```Account ID``` and ```Account Name``` for the AWS account Paladin Cloud is installed in.

**Note:** By default, the Paladin Cloud application is not accessible from outside VPC. If you wish to
          make it publicly accessible (SECURITY RISK), please follow your organization&#39;s policy to expose a website to the Internet. 
Amazon Cognito requires an SSL for the callback to function, so an SSL is required.

Paladin Cloud supports three modes of deployment: HTTP, HTTPS internal, and HTTPS external. You can select the suitable mode of deployment.

9. Click [here](https://github.com/PaladinCloud/CE/wiki/Deploy-Paladin-Cloud) to check and copy the configuration for the deployment mode you want to select.
10. Add a Cognito Admin User Email ID and a unique domain name
```
   COGNITO_ADMIN_EMAIL_ID = "" #email_id of admin user 
   COGNITO_DOMAIN = ""         #example xyzpaladincloud
```
An email with an auto-generated password will be sent to the admin email id after the installation is completed.

11. Run the installer.

 ```
     sudo python3 manager.py install
 ```
12. When prompted for Installation, choose one of the authentication mechanisms. Click [here](https://github.com/PaladinCloud/CE/wiki/Select-AWS-Authentication-Mechanism) for detailed steps on choosing an authentication type. 

**Note:** This step takes time as the AWS resources need to be provisioned.

Once the installation process is finished, a window named "output" is displayed on the screen. This window contains vital information about the URL, hostname, and other essential credentials.

13. Go to the URL mentioned in the window and click **Login**

14. Enter the admin email id and password you received on the admin email id and click **Sign In**.

You will be prompted to create a new password. Once you create the password, you can access the web application. 

Click [here](https://github.com/PaladinCloud/CE/wiki/Connect-to-the-Portal-after-Installation) for the steps to connect to the portal. 

15. In case of any failures, please check the troubleshooting steps [here](https://github.com/PaladinCloud/CE/wiki/Paladin-Cloud-Installation-(On-AWS-Cloud)#troubleshooting).

