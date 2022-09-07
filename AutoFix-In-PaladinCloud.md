## AutoFix
AutoFix remediate cloud resources violation detected by PaladinCloud. PaladinCloud provides AutoFix feature which aims to reduce the mean time to respond/repair a policy violation. PaladinCloud provides autofixes to correct the resource misconfiguration along with the email notification on autofix done on cloud resources.
By default AutoFix for a policy is disabled, [Use How to enable Autofix ](https://github.com/PaladinCloud/CE/wiki/How-to-enable-Autofix)

## List of Policies provided with AutoFix 
 * ### AWS
     1. [Unused Security Groups](https://github.com/PaladinCloud/CE/wiki/AutoFix-In-PaladinCloud#unused-security-groups)
 * ### Azure
 * ### GCP

## Policy specific configuration for AutoFix
* ### Unused Security Groups
   [Policy definition link](https://github.com/PaladinCloud/CE/wiki/AWS-Policy#unused-security-groups) 

   **Configuration changes:**

     [UI changes](https://github.com/PaladinCloud/CE/wiki/How-to-enable-Autofix)

     **DB changes:** 
       Update the following properties in the pac_config_properties table

         `autofix.allowlist.accounts.Unused-Security-group_version-1_UnusedSecurityGroup_sg = Accounts for applying autofix for unused security `
         `group policy`
         `pacman.autofix.waittime.Unused-Security-group_version-1_UnusedSecurityGroup_sg = Enter the number of hours to wait before auto fix EX:24`
         `pacman.auto.fix.max.email.notifications.Unused-Security-group_version-1_UnusedSecurityGroup_sg =  Enter the number of auto generated `
         `notification email you want to send before autofix to the owner/user Ex:5`

     **IAM Role Changes**

       The account where PaladinCloud is installed is called base account. The accounts that are monitored by PaladinCloud is called client account.

        Client Account Change:
          Create an IAM role named paladincloud and attach an Inline policy to delete security group. Allow paladincloud from the base account to 
           assume  this role. Sample Inline policy and trust configuration for paladincloud role is here

           Inline Policy: 
                   `{
                       "Version": "2012-10-17",
                       "Statement": [
                        {
                         "Sid": "",
                         "Effect": "Allow",
                         "Action": "ec2:DeleteSecurityGroup",
                         "Resource": "*"
                       }
                     ]
    
                   }`

           Trust configuration: 
              `{
                "Version":"2012-10-17",
                "Statement":[
                  {"Effect":"Allow",
                   "Principal":{
                     "AWS":["arn:aws:iam::Base_Account_ID:role/paladincloud"]
                    },
                  "Action":"sts:AssumeRole"
                 }]
              }`

        Base Account Change: Fetch client account paladincloud role arn and update / add paladincloud policy which is associated with paladincloud role in Base account. Sample paladincloud policy
          
         `{
           "Version":"2012-10-17",
            "Statement":[
            {"Sid":"",
              "Effect":"Allow",
               "Action":"sts:AssumeRole",
               "Resource":["arn:aws:iam::Client_Account_ID_1:role/paladincloud","arn:aws:iam::Client_Account_ID_2:role/paladincloud"]
            }]
         }`