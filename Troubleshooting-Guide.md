![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
This guide provides resolutions to frequently encountered issues when using Paladin Cloud. For community support, post in the #installation channel on Paladin Cloud's [Slack instance](http://paladincloudcommunity.slack.com/).

### **Error: Invalid VPC ID**

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/TroubleShoot_InvalidVPCiD.png" width="800">



**Solution:** You get this error when the VPC configuration is incorrect. Please check for and update the missing semi-colon in local.py


### **Error: Unable to locate credentials**

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/Troubleshoot_UnableToLocateCredentials.png" width="800">


**Solution:** 
* Check if the IAM role is attached to the EC2 instance
* Check the error.log file 


### **Error: Resource existence check failed.**

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/TroubleShoot_ResourceExistenceCheckFailed.png" width="800">


**Solution:** This means there is already an installation of Paladin Cloud. Delete all existing resources to replace the existing instance or go to local.py and change the value of RESOURCE_NAME_PREFIX to create a second instance.


### **Error: Target Group Not Found**

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/TroubleShoot_Redeployment.png" width="800">

**Solution:** Please run the sudo redeploy command again.


### **Error: S3 Error during Installation**

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/TroubleShooting_S3Error.png" width="800">

**Solution:**
1. Run the command sudo python3 manager.py destroy.
2. Remove the existing **CE** directory by running **rm -rf CE**. Before deleting the directory, copy the **local.py** file.
3. Clone the repository using git clone https://github.com/PaladinCloud/CE.git.
4. Checkout the branch **chore/s3_fix_v2.0.2** using git checkout **chore/s3_fix_v2.0.2**.
5. Navigate to the **CE/installer** directory.
6. Update the **local.py** file in the **settings** directory.
7. Run **sudo python3 manager.py install**.


### **Error: "Please wait while we fetch your access roles..."**

**Solution 1:** If deploying as HTTP, ensure the SSL certificate ARN in local.py is updated for internal deployment with HTTP and a self-signed certificate. Click [here](https://github.com/PaladinCloud/CE/wiki/Deploy-Paladin-Cloud#internal-deployment-with-http-and-self-signed-certificate) for more information on deploying Paladin Cloud with HTTP and Self Signed Certificate.

**Solution 2:** Verify that all tasks in ECS are running.

**Solution 3:** If the AWS service quota limit for AWS Fargate VCPU is less than 18, the task will not be in a running state. Check the service quota limit and request an increase.


### **Error: Not seeing violations immediately after installation**

**Solution:** 
Violations typically take about 30 minutes to appear. If you do not see the violations even after 30 mins, follow the steps given below:

**For AWS:**
Check the collector logs for the error **"error getting credentials for account"** by following these steps:
1. Go to AWS Console -> Batch -> Job -> Search.
2. Select **Paladin Cloud Data** from the dropdown and click **AWS-Data-Collector-job**.
3. Click the link under the **Log stream name** to view log events.
4. Search for **Error getting Credentials for the account**.
If the error is found, verify the IAM role in the target account and the IAM policy in the base account.
 
**For Azure:**
1. Navigate to batch job, select the Paladin data queue, and search for **pacbot-azure-discovery-job**
2. Open the job details and click **log stream**. This will open the CloudWatch logs for the Azure data collection job
3. Search for **com.microsoft.aad.adal4j.AcquireTokenCallable failed** or **com.microsoft.aad.adal4j.AuthenticationException**
 
If the account setup is wrong, you'll find the following in the logs:<br>

`2023-05-12 07:25:08  [pool-1-thread-1] ERROR c.m.aad.adal4j.AuthenticationContext - [Correlation ID: 4da4f6c0-fb54-44fc-bb70-8e03d14a18f8] Execution of class com.microsoft.aad.adal4j.AcquireTokenCallable failed.`
`com.microsoft.aad.adal4j.AuthenticationException: {`
    `"error": "invalid_client",`
    `"error_uri": "https://login.microsoftonline.com/error?code=7000215"`
`}`	
</br>

4. In this case, refer to the plugin configuration screen to correctly setup the Azure account, and make sure the client secret has not expired
	a. Go to Azure active directory
	b. Navigate to App registration and register a new application
	c. Once registered, click on Client credentials and create a new client secret
	d. Get the client secret value, clientId and tenantId

**For GCP** 
1. Navigate to batch job, select the paladin-data queue, and search for **pacbot-gcp-discovery-job**
2. Open the job details and click the log stream. This opens the CloudWatch logs for the GCP data collection job
3. Search for GCPCredentialsProvider - Error or java.io.IOException: Invalid PKCS#8 data

If the account setup is wrong, you'll find the following in the logs<br>
   `2023-05-12 07:31:53  [main] ERROR c.t.p.g.i.a.GCPCredentialsProvider - Error:: {}`
`java.io.IOException: Invalid PKCS#8 data.`
</br>

4. In this case, refer to the plugin configuration screen to correctly setup the GCP account, and make sure service account keys have not expired
	a. Go to GCP IAM, navigate to the service account
	b. Grant this service account owner access to the project
	c. Create a key for the service account in JSON format
	d. Copy the contents of the JSON key file

### **Error: Error - Unable to create a load balancer with this ARN**

**Solution:** Ensure that the ARN is not in a pending state for the ACM certificate. The installation will fail if the certificate is not valid.


### **Error: Maven build failure error**

**Solution:** If you previously destroyed/uninstalled Paladin Cloud and encounter Maven errors during reinstallation:
If you see **BUILD FAILURE** in the Maven build.log file, follow these steps:
1. Go to **webapp/src/config/configuration.ts** and replace **configuration.ts** with the latest release from [here](https://github.com/PaladinCloud/CE/blob/2.0.2/webapp/src/config/configurations.ts).
 
After making the changes, return to the installer directory and redeploy Paladin Cloud. 
Refer to the [Deploy Paladin Cloud documentation](https://github.com/PaladinCloud/CE/wiki/Deploy-Paladin-Cloud).


### **Do I have to redeploy Paladin Cloud when adding new accounts?**
No, you don't need to redeploy. Instead, you can perform an upgrade that takes around 5 minutes. Redeployment takes 30-45 minutes.
For upgrading Paladin Cloud, refer to [Upgrading Paladin Cloud](https://github.com/PaladinCloud/CE/wiki/Five-Main-Commands-of-Paladin-Cloud#upgrade). 


Along with the above errors, please verify the following:
* Verify that the permissions required by the installer are correct.
* Verify that the Dependencies are installed properly.
* Verify that EC2 Instance VPC and VPC for Paladin Cloud installation are the same. 
* Please look at the common causes of the failures in the FAQs document [here](https://github.com/PaladinCloud/CE/wiki/Installation-FAQs).
* If the issues persist, contact CommunitySupport@PaladinCloud.io or raise an issue [here](https://github.com/PaladinCloud/CE/issues/new/choose).

