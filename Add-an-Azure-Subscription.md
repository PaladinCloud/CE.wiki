### Adding Azure Subscriptions to Monitor

* Paladin utilizes Service Principals to enable Azure data collection. A Service Principal must be provisioned in each tenant to have read access to the services in subscriptions to be monitored.

  * To enable Azure Compliance in Paladin, configure the client ID and secret ID of the service principal in each tenant as follows:

    - Step1: Set ENABLE_AZURE = True in local.py
    - Sep2: Add Azure tenants as shown below

      ```
      AZURE_TENANTS = [
      {
      'tenantId': "t111",
      'clientId': "c111",
      'secretId': "s111"
      },
      {
      'tenantId': "t222",
      'clientId': "c222",
      'secretId': "s222"
      },
      ]
      ```
  * After making the above changes, you can run the install command if you are installing it for the first time or redeploy command if you already installed Paladin Cloud.