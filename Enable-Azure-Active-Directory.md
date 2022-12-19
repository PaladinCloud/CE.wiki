This document describes the process to authenticate Paladin Cloud using Azure AD.

# Paladin Cloud Login Using Azure AD
To enable Azure AD-based Login, you must configure the following properties in the **local.py** file.
```
AUTHENTICATION_TYPE = "AZURE_AD"	 // login type value any one of this "AZURE_AD or DB "
AD_TENANT_ID = "<Tenant ID>"              // Refer Azure Portal changes  
AD_CLIENT_ID = "<Client ID>"             // Refer Azure Portal changes
AD_SECRET_KEY = "<Secret key>"          // Refer Azure Portal changes
AD_ENCRY_SECRET_KEY = "<Encrypted secret key using bcrypt>"  // Refer How to generate encrypted secret key section  
AD_PUBLIC_KEY_URL = "https://login.microsoftonline.com/common/discovery/v2.0/keys"
AD_PUBLIC_KEY = "<PUBLIC KEY>"                    // Refer How to generate public key section 
AD_ADMIN_USER_ID = "Admin user login ID(E-mail ID)"    // By default all user is assigned with **USER Role** in Paladin Cloud. 
```

## How to Generate a Public Key 
1. Go to https://login.microsoftonline.com/common/discovery/v2.0/keys
2. From the Json object present in the link, copy any one of the **json objects**.
  
    <img src="https://user-images.githubusercontent.com/104547029/185960811-6321e39e-58de-454b-b22e-f36517ba72c7.png" width="1000">

3. Go to https://8gwifi.org/jwkconvertfunctions.jsp
4. Paste the copied jSon object in the input section **JWK-to-PEM**.

    <img src="https://user-images.githubusercontent.com/104547029/185964257-564f1c7b-148c-48b4-bdcc-e8701ee4b319.png" height="350">


5. Click **Submit**.
6. From the generated text, copy the key in between the header (-----BEGIN PUBLIC KEY-----) and footer (-----END PUBLIC KEY-----).
  
    <img src="https://user-images.githubusercontent.com/104547029/185963232-eef35b58-ebbd-499a-9469-2fa006b2b571.png" height="350">

7.  Remove any **next line** or **space** from the copied key.
 
    <img src="https://user-images.githubusercontent.com/104547029/185962691-9bef579f-140b-4052-a4ab-6934f9a9c04a.png" height="100">   
                                 
## How to Generate an Encrypted Secret Key 
1. Go to https://bcrypt-generator.com/
2. Enter the secret key in the **Encrypt** text box and click **Encrypt**. It will generate an encrypted secret key.

    <img src="https://user-images.githubusercontent.com/104547029/190308559-bc11766c-cd37-4e26-96ed-04e890558404.png" height="350"> 

## Azure Portal Changes
1. Create Application Registration

     a. On the Azure portal, go to Azure Active Directory, click **Add**, and select **App registration**.

    <img height="400" alt="screenshot_1" src="https://user-images.githubusercontent.com/104547029/198285617-3c5baa6d-7e3a-4f15-87b6-f2d0b6993656.PNG">

2. On the Application registration screen, enter the following details:

     a. Name of the Application.

     b. Select the Application access type, **single tenant** or **multi-tenant**.

     c. In Redirect URL, select **Web** from the dropdown and type PaladinCloud DNS name in the text box.

     d. Click **Register**.

    <img height="400" alt="screenshot_2" src="https://user-images.githubusercontent.com/104547029/198294681-44f5c545-e240-4fef-9a2d-6f3cb7805152.PNG">
3. Once the Application is registered, you can find the **Client ID** and **Tenant ID**. Copy both the values and update them in the **local.py** file.

    <img height="300" alt="screenshot_3" src="https://user-images.githubusercontent.com/104547029/198291054-f41c918a-af71-4337-bcd1-bbe285c4d860.PNG">

4. To generate a secret key, click the **Certificates & secret** menu and click **New Client secret**.

5. Enter the secret key description and select the **Expires** data from the drop-down list for the secret key.

6. Click **Add**.

    <img height="300" alt="screenshot_4" src="https://user-images.githubusercontent.com/104547029/198292543-ebb8a92c-b4c4-4b73-a504-a5d4a75da533.PNG">

7. This generates a secret key. Copy the Secret value and update it in the local.py file.

    <img height="300" alt="screenshot_5" src="https://user-images.githubusercontent.com/104547029/198293633-ddc67dff-761c-4551-8b65-1f3adf5673e4.PNG">

8. From the Authentication menu, select both access and ID tokens under **Implicit grants and Hybrid flows** and click **save**.

    <img height="400" alt="screenshot_6" src="https://user-images.githubusercontent.com/104547029/198294393-0dfe9200-9af3-4e80-af9b-ffb4ab9ae485.PNG">



test

