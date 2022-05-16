### Adding New AWS Accounts to Paladin to Monitor
1. **IAM Role Changes** - the account where Paladin is installed is called the **base account**. The accounts that are monitored by Paladin are called the **client account**.

  * Client Account Change: Create an IAM role named **paladin_ro** and attach ReadOnlyAccess, AmazonGuardDutyReadOnlyAccess & AWSSupportAccess policies. Allow **paladin_ro** from the base account to assume this role. Sample trust configuration for **paladin_ro** role is here
    ```
    {
      "Version":"2012-10-17",
      "Statement":[
       {"Effect":"Allow",
       "Principal":{
         "AWS":["arn:aws:iam::Base_Account_ID:role/pacbot_ro"]
         },
         "Action":"sts:AssumeRole"
         }]
    }
    ```
  * Base Account Change: Fetch client account **paladin_ro**role arn and update **paladin_ro**policy which is associated with pacman_role in Base account.

    Sample **paladin_ro** policy:
        ```
        {
          "Version":"2012-10-17",
          "Statement":[
            {"Sid":"",
            "Effect":"Allow",
            "Action":"sts:AssumeRole",
            "Resource":["arn:aws:iam::Client_Account_ID_1:role/pacman_ro","arn:aws:iam::Client_Account_ID_2:role/pacbot_ro"]
            }]
        }
        ```
1. **Cloudwatch Rule Changes**

  * Update "**accountinfo**" value (in Constant (JSON text) of cloudwatch rule) with new client account ids in cloudwatch rule named "**AWS-Data-Collector**".

    Sample configuration is<br/>
        ```{"encrypt":false,"value":"Base_Account_ID,Client_Account_ID_1,Client_Account_ID_2","key":"accountinfo"}```
