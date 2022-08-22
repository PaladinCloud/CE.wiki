# Paladin Cloud Login using Azure AD
## To Enable Azure AD based Login, we need to configure below properties in local.py file 
```
AUTHENTICATION_TYPE = "AZURE_AD"	 
AD_TENANT_ID = "xxxx- xxxxx_xxxx"  
AD_CLIENT_ID = "xxx-xxx-xxxx"  
AD_SECRET_KEY = "xxxxyyyyzzz"  
AD_ENCRY_SECRET_KEY = "xxyssxxxzz" 
AD_PUBLIC_KEY_URL = "https://login.microsoftonline.com/common/discovery/v2.0/keys"
AD_PUBLIC_KEY = "ssyyssdddd" 
AD_ADMIN_USER_ID = "adminuser" 
```