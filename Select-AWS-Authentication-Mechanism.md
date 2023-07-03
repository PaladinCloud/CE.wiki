![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
This document describes the forms of the authentication mechanisms and the process of adding and selecting the chosen form of authentication mechanism.
Authentication information is added in the **local.py** before installation. To provide an authentication method in the local.py, you may choose from the following three forms of AWS authentication mechanisms:

* Key Pair Authentication (Using access Key and secret key)
* Assume Role Authentication (Assuming IAM role)
* Role Attached to EC2 (Using IAM role attached to the Instance)

## Using Access Key and Secret Key
If you are following authentication mechanism 1 (Key Pair Authentication (Using access Key and secret key)) follow this step
1. Update the **settings/local.py** file with the following values:

	`AWS_ACCESS_KEY = "Type_the_AWS_Access_Key_Here"`

	`AWS_SECRET_KEY = "Type_the_AWS_Secret_Key_Here"`

If you do not have Access or Security keys, you can obtain them in the AWS Console. Follow the steps below to generate the access and Secret keys:

1. Go to the AWS Console.

1. Click the down arrow beside the user name in the top right corner.

1. From the dropdown menu, select **Security Credentials.**

1. In the **Access keys** section, click **Create access key.**

1. Select "Third Party Service" on the next screen as the access key type.

1. Set a description tag.

1. Click the **Create** button to generate the access and secret keys.

The access and secret keys will be generated and displayed on the screen. These keys are visible only once, so make sure to download the provided .csv file or copy the keys to a secure location.

**Note:** Keeping these access keys secure is crucial, as they provide access to your AWS resources and services. Treat them like passwords, and do not share them with unauthorized individuals.


## Assuming IAM Role
If you are following authentication mechanism 2 ( Assume Role Authentication (Assuming IAM role)) follow this step:
1. Update the **settings/local.py** file with the following values:

	`AWS_ASSUME_ROLE_ARN = "Type_the_AWS_Assume_Role_ARN_here"`

## Using IAM Role Attached to the Instance
If you are following authentication mechanism 3 (Role Attached to EC2 (Using IAM role attached to the Instance)), follow these steps:
1. Log in to the AWS console where you have created the EC2 machine for Paladin Cloud installation.
2. Select **EC2 instance** -> **Action**-> **Security**-> **Modify IAM Role**. 

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/AWS_Authentication_ModifyIAMrole.png" Width="800">


3. Select the **IAM Role** and click **Update IAM Role**.

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/AWS_Authentication_SelectPaladinIAM.png" Width="600">

## Selecting Authentication Type
You can update **local.py** with the respective authentication type. It will also be prompted during the Installation, as shown in the image below. 
1. Once you run the Installer command, it displays the **Paladin Cloud Infra Setup and Deployment** window.

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/AWS_Authentication_PaladinInfraSetup.png" Width="600">

2. Under **Select AWS Authentication Mechanism**, choose the authentication mechanism you want to use and type the corresponding number (1, 2, or 3) to continue creating AWS services. 

### Using the Access Key and Secret Key
If you have not updated the **local.py** with the access and secret keys values, you can do it on this screen too.
For selecting Using the access key and secret key, 
1. Type **1** and press **Enter**. 
2. Enter the **region** and press **Enter**.
3. Enter the **AWS access key** and press **Enter**.
4. Enter the **AWS secret key** and press **Enter**.

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/AWS_Authentication_UsingSecretKey.png" Width="600">

### Assuming IAM Role
For selecting **Assuming an IAM role**,
1. Type **2** and press **Enter**.
2. Enter the **region** and press **Enter**.
3. Enter the IAM role to be assumed and press **Enter**.

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/AWS_Authentication_AssumeIAMRole.png" Width="600">

### Using IAM Role Attached to this Instance
For selecting **Using IAM role attached to this instance**,
1. Type **3** and press **Enter**.




