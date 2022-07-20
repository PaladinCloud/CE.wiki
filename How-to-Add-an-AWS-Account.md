### Adding New AWS Accounts to Monitor
1. **IAM Role Changes** - the account where Paladin is installed is called the **base account**. The accounts that are monitored by Paladin are called the **client account**.

  * Client Account Change: Create an IAM role named **paladincloud_ro** and attach ReadOnlyAccess, AmazonGuardDutyReadOnlyAccess & AWSSupportAccess policies. Allow **paladincloud_ro** from the base account to assume this role. Sample trust configuration for **paladincloud_ro** role is here
    ```
    {
      "Version":"2012-10-17",
      "Statement":[
       {"Effect":"Allow",
       "Principal":{
         "AWS":["arn:aws:iam::Base_Account_ID:role/paladincloud_ro"]
         },
         "Action":"sts:AssumeRole"
         }]
    }
  * Base Account Change: Fetch client account **paladincloud_ro** role arn and update **paladincloud_ro** policy which is associated with paladincloud_ro in the Base account.

    Sample **paladincloud_ro** policy:
    ```
    {
      "Version":"2012-10-17",
      "Statement":[
        {"Sid":"",
        "Effect":"Allow",
        "Action":"sts:AssumeRole",
        "Resource":["arn:aws:iam::Client_Account_ID_1:role/paladincloud_ro","arn:aws:iam::Client_Account_ID_2:role/paladincloud_ro"]
        }]
    }
    ```
2. **Cloudwatch Rule Changes**

  * Update "**accountinfo**" value (in Constant (JSON text) of cloudwatch rule) with new client account ids in cloudwatch rule named "**AWS-Data-Collector**".

    Sample configuration is:

```
        {"encrypt":false,"value":"Base_Account_ID,Client_Account_ID_1,Client_Account_ID_2","key":"accountinfo"}
```

3. Please note the default job interval for running the collector is **6** hours unless it is changed during the installation. You can see the job schedule in the cloudwatch rule "**AWS-Data-Collector**".
