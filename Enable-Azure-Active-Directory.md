# Paladin Cloud Login using Azure AD
## To Enable Azure AD based Login, we need to configure below properties in local.py file 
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

## How to generate public key 
- Go to https://login.microsoftonline.com/common/discovery/v2.0/keys
- From the Json object present in the link, copy any one of the ‘json object’ (Image-1)
- Go to https://8gwifi.org/jwkconvertfunctions.jsp
- Paste the object in the input section ’JWK-to-PEM’ (Image-2)
- Click on Submit
- From the generated text, copy the key in between the header(-----BEGIN PUBLIC KEY-----) and footer (-----END PUBLIC KEY-----) –(Image-3)
- Remove any ‘nextline’ or ‘space’ from the copied key (Image-4)

**Image-1**
![image](https://user-images.githubusercontent.com/104547029/185960811-6321e39e-58de-454b-b22e-f36517ba72c7.png)
 
**Image-2**                                         
![image](https://user-images.githubusercontent.com/104547029/185964257-564f1c7b-148c-48b4-bdcc-e8701ee4b319.png)

**Image-3**                                          
![image](https://user-images.githubusercontent.com/104547029/185963232-eef35b58-ebbd-499a-9469-2fa006b2b571.png)


**Image-4**                                          
![image](https://user-images.githubusercontent.com/104547029/185962691-9bef579f-140b-4052-a4ab-6934f9a9c04a.png)
                                          
## How to generate encrypted secret key 
- Go to https://bcrypt-generator.com/
- Enter the secret key in the Encrypt section text box and click on Encrypt button. It will generate an encrypted secret key.
![image](https://user-images.githubusercontent.com/104547029/190308559-bc11766c-cd37-4e26-96ed-04e890558404.png)
 

## Azure Portal changes
- Create App Registration 
  - In Azure portal go to Azure Active Director and click on Add button and select App registration.
<img width="721" alt="screenshot_1" src="https://user-images.githubusercontent.com/104547029/198285617-3c5baa6d-7e3a-4f15-87b6-f2d0b6993656.PNG">

  - In App registration screen enter following details
    - Name of the Application 
    - Select the Application access type, single tenant or multi tenant 
    - In Redirect URI select Web from the dropdown and insert PaladinCloud DNS name in the text box. 
    - Click on Register Button.
<img width="715" alt="screenshot_2" src="https://user-images.githubusercontent.com/104547029/198294681-44f5c545-e240-4fef-9a2d-6f3cb7805152.PNG">

   
  - Once Application is registered we can find the  Client ID and Tenant ID. Copy those value and update in the local.py file.
<img width="713" alt="screenshot_3" src="https://user-images.githubusercontent.com/104547029/198291054-f41c918a-af71-4337-bcd1-bbe285c4d860.PNG">

  - To generate a secret key click on "Certificates & secret" menu and click on New Client secret button 
  - Now enter the secret key description and select the Expires data  for the secret key. 
  - Click on Add button
<img width="810" alt="screenshot_4" src="https://user-images.githubusercontent.com/104547029/198292543-ebb8a92c-b4c4-4b73-a504-a5d4a75da533.PNG">

  - Secret key is generated. Copy the Secret value and update it local.py file.
<img width="696" alt="screenshot_5" src="https://user-images.githubusercontent.com/104547029/198293633-ddc67dff-761c-4551-8b65-1f3adf5673e4.PNG">


  - In Authentication menu select both access and ID tokens under “Implicit grants and Hybrid flows”. and click on save button.
<img width="662" alt="screenshot_6" src="https://user-images.githubusercontent.com/104547029/198294393-0dfe9200-9af3-4e80-af9b-ffb4ab9ae485.PNG">





