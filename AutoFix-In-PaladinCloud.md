## Autofix
AutoFix remediate cloud resources violation detected by PaladinCloud. PaladinCloud provides AutoFix feature which aims to reduce the mean time to respond/repair a policy violation. PaladinCloud provides autofixes to correct the resource misconfiguration along with the email notification on autofix done on cloud resources.

## To enable AutoFix
Login to PaladinCloud UI with admin user credentials. Navigate to **Admin** >> **Rules**
![image](https://user-images.githubusercontent.com/104547029/188762522-bcfc2577-5964-47e0-b920-f7cfac1d26c9.png)

Select the rule and choose “Edit” option from “Action” dropdown
![image](https://user-images.githubusercontent.com/104547029/188762205-f02d32a1-1b3b-4d5b-bc64-f136c1bfe89a.png)

Check the “Enable Autofix” radio button and update 
![image](https://user-images.githubusercontent.com/104547029/188762361-193b79b5-08de-4d29-a3a9-63a808427788.png)
This will enable the autofix for the rule and it’ll be executed as per the autofix execution plan

## List of Rules provided with Autofix 
 * ### AWS
   1. [Unused Security Groups](https://github.com/PaladinCloud/CE/wiki/AWS-Policy#unused-security-groups)
 * ### Azure
 * ### GCP