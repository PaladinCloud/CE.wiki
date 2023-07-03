![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
### Adding GCP projects to Monitor

* Paladin Cloud utilizes Service Accounts to enable GCP data collection. A Service Account must be provisioned in one project and needs to have **read access** to the services in the project(s) to be monitored.

* Please follow the steps below to obtain credentials from the GCP project to be added to local.py

**Phase 1**

1. Log in to the GCP console 

2. Navigate to IAM & Admin

3. Select **Service Account** 

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/GCP_ServiceAccount.png" width="800">

4. Update the service account name and click **Done** 

5. Under **Grant this service account access to the project** choose **Owner**

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/GCP_Project_Choose_Owner.png" width="800">

6. Click **Done**

7. Click the service account you have created, and under **Add Keys**, click **Create new key**

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/GCP_Create_New_Key.png" width="800"> 


8. Select **JSON**
<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/GCP_Select_JSON.png" width="800"> 

The downloaded file contains the GCP credential, which needs to be updated in local.py

**Phase 2 Enabling API's**

1. Search for API and service 

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/GCP_Search_API_Service.png" width="800"> 


<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/GCP_Enable_APIs_Services.jpg" width="800">

2. Enable the below-listed APIs 

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/GCP_ListofAPIs.png" width="400">


* To enable GCP Compliance in Paladin Cloud, configure the below parameters in local.py follows:

        - Step1: Set ENABLE_GCP = True
        - Step2: Add GCP projects as shown below:
        ```
        GCP_PROJECT_IDS = ["project-1-id", "project-2-id", "project-3-id"]
        ```
        - Step3: Add GCP auth json file as shown below:

        ```
        GCP_CREDENTIALS = {
        'type': 'service_account',
        'project_id': 'project-id',
        'private_key_id': 'private-key-id',
        'private_key': '-----BEGIN PRIVATE KEY-----\n-----END PRIVATE KEY-----\n',
        'client_email': 'client-email',
        'client_id': 'client-id',
        'auth_uri': 'https://accounts.google.com/o/oauth2/auth',
        'token_uri': 'https://accounts.google.com/o/oauth2/token',
        'auth_provider_x509_cert_url': 'https://www.googleapis.com/oauth2/v1/certs',
        'client_x509_cert_url': 'https://www.googleapis.com/robot/v1/metadata/x509/client-email'
        }
        ```
After making the above changes, you can run the install command if you are installing it for the first time or redeploy the command if you already installed Paladin Cloud.
