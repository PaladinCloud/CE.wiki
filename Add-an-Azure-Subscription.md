### Adding Azure Subscriptions to Monitor

Paladin utilizes Service Principals to enable Azure data collection. A Service Principal must be provisioned in each tenant to have read access to the services in subscriptions to be monitored.

Follow these steps to create an App Registration and obtain the client ID, tenant ID, and secret value for configuration in each tenant:

1. Create an App Registration in Azure Portal
   1. Log in to your Azure portal and navigate to the Azure Active Directory.

      <img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Step1_DefaultDirOverview.png" Height="400" width="750">

   1. Click on **App Registrations** from the menu on the left.

   1. Click **+New Registration**.

     <img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Step2_DefaultDirAppRegistration.png" Height="400" width="750">

   iv. Give a name and select **Accounts in this organizational directory only (Default directory only – Single tenant)**.

     <img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Step3_RegisterApplication.png" Height="400" width="750">

   v. Note the Application (Client) ID and Directory (Tenant) ID.

    <img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Step4_Note_Client_TenantID.png" Height="400" width="750">


2. Add a Certificate or Secret

    i. Click **Add a certificate or secret** link given beside client credentials.

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Step4_Note_Client_TenantID.png" Height="400" width="750">

This opens the Add Client Secret window.

 ii. Click **+ New Client Secret**

   <img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Step5_NewClientSecret.png" Height="400" width="750">

   iii. Enter the description and Expiry date, and click **Add**.

    
<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Step6_AddClientSecret.png" Height="350" width="500">


iv. Once the client secret is added and displayed under client secrets, note the secret value displayed.


<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Step7_Certificates%26Secrets.png" Height="400" width="750">


3. Enable Azure Compliance in Paladin

   i. Go to the local.py folder and configure the client ID and secret value of the service principal in each tenant as follows:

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