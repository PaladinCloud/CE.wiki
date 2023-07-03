![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
### Adding New AWS Accounts to Monitor
1. **IAM Role Changes** - the account where Paladin Cloud is installed is called the **base account**. The accounts monitored by Paladin Cloud are called the **client account**.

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
2. **AWS account setting in settings/local.py**

* In the "settings/local.py" file update "**AWS_ACCOUNT_DETAILS**" value with the base account and new client account. The JSON should be updated with the account ids and account names.

  A sample configuration is:

```
   AWS_ACCOUNT_DETAILS =[ { 'accountId': "Base_Account_ID", 'accountName': "Base_Account_Name" }, { 'accountId': "Client_Account_ID_1", 'accountName': "Client_Account_Name_1" }, { 'accountId': "Client_Account_ID_2", 'accountName': "Client_Account_Name_2" } ]
```
3. **Cloudwatch Rule Changes**

  * If you don't want to redeploy, cloudwatch rules must be modified with the AWS accountInfo. Update "**accountinfo**" value (in Constant (JSON text) of cloudwatch rule) with new client account info in cloudwatch rule named "**AWS-Data-Collector**". Account info should contain the account id and account name.

    A sample configuration is:

```
   {"encrypt":false,"value":"Base_Account_ID:Base_Account_Name,Client_Account_ID_1:Client_Account_Name_1,Client_Account_ID_2:Client_Account_Name_2","key":"accountinfo"}
```
  * Please note that this change will be temporary and will be lost in the next redeploy.
  * **This step is not required if you are redeploying with the updated settings in step 2**.


4. Please note the default job interval for running the collector is **6** hours unless it is changed during the installation. You can see the job schedule interval in "settings/local.py".
