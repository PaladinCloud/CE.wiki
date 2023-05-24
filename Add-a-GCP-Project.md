### Adding GCP projects to Monitor

* Paladin Cloud utilizes Service Accounts to enable GCP data collection. A Service Account must be provisioned in one project and needs to have **read access** to the services in the project(s) to be monitored.

* Please follow the steps below to obtain credentials from the GCP project to be added to local.py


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
