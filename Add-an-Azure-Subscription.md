### Adding Azure Subscriptions to Monitor

* Paladin utilizes Service Principals to enable Azure data collection. A Service Principal must be provisioned in each tenant to have read access to the services in subscriptions to be monitored.
To get the client ID, tenant ID, and secret value for configuration in each tenant, login to your Azure portal and follow these steps to create an App Registration


  * To enable Azure Compliance in Paladin, go to local.py folder and configure the client ID and secret value of the service principal in each tenant as follows:


    - Step1: Set ENABLE_AZURE = True in local.py

    - Step2: Add Azure tenants in local.py as shown below

      ```
      AZURE_TENANTS = [
      {
      'tenantId': "t111",
      'clientId': "c111",
      'secretValue': "s111"
      },
      {
      'tenantId': "t222",
      'clientId': "c222",
      'secretValue': "s222"
      },
      ]
      ```
  * After making the above changes, you can run the install command if you are installing it for the first time. to add azure subscription details run the or the upgrade command and if you are updating to the latest release run the redeploy command.