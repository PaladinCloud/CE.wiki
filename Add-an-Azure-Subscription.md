![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
## Adding Azure Subscriptions to Monitor

Adding Azure subscriptions to your monitoring solution requires creating an App Registration and obtaining the client ID, tenant ID, and secret value for authentication and configuration in each tenant. Paladin Cloud utilizes Service Principals to enable Azure data collection. A **Service Principal** must be provisioned in each tenant to have **read access** to the services in subscriptions to be monitored. 

### Provide Read Access to the Service Principal

Follow the steps below to provide read access to the Service Principal:

1. In the left-hand menu, click **Access control (IAM)**.
1. Click **Add** and select **Add role assignment**.
1. In the **Add role assignment** dialog, select **Reader** as the role to assign.
1. In the **Assign access to** section, select **Service principal** as the principal type.
1. In the **Select** section, enter the name of the Service Principal to grant access to.
1. Click **Save** to complete the role assignment.
Once these steps are completed, the specified Service Principal will have read access to the designated subscription or resource group.

### Create App Registration

You must create an App Registration to obtain the client ID, tenant ID, and secret value needed for configuring each tenant. Follow the steps below to create an App Registration and obtain the necessary values:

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

    
<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Step6_AddClientSecret%20(2).png" Height="400" width="750">


iv. Once the client secret is added and displayed under client secrets, note the secret value displayed.


<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Step7_Certificates%26Secrets.png" Height="400" width="750">


3. Enable Azure Compliance in Paladin

   i. Go to the local.py folder and configure the client ID and secret value of the service principal in each tenant as follows:

    * Change **ENABLE_AZURE = True** 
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