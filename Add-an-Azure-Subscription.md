### Adding Azure Subscriptions to Monitor

Paladin utilizes Service Principals to enable Azure data collection. A Service Principal must be provisioned in each tenant to have read access to the services in subscriptions to be monitored.

Follow these steps to create an App Registration and obtain the client ID, tenant ID, and secret value for configuration in each tenant:

1. Create an App Registration in Azure Portal
   1. Log in to your Azure portal and navigate to the Azure Active Directory.
     1. Click on **App Registrations** from the menu on the left.
    1. Click **+New Registration**.
    1. Give a name and select **Accounts in this organizational directory only (Default directory only – Single tenant)**.
    1. Note the Application (Client) ID and Directory (Tenant) ID.

1. Add a Certificate or Secret
   1. Click Add a certificate or secret link given beside client credentials.
This opens the Add Client Secret window.
   1. Enter the description and Expiry date, and click Add.
   1. Once the client secret is added and displayed under client secrets, note the secret value displayed.

1. Enable Azure Compliance in Paladin
   1. Go to the local.py folder and configure the client ID and secret value of the service principal in each tenant as follows:
    * Set 88ENABLE_AZURE = True** in local.py
    * Add Azure tenants in local.py as shown below:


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
After making the above changes, you can run the **install** command if you are installing it for the first time. If you already have a previous installation, run the **upgrade** command to add Azure subscription details, and if you are updating to the latest release, run the **redeploy** command.