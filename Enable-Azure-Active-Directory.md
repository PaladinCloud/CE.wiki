* _Auth type:_ By default, if no values are set in Auth configuration, a login screen will ask for username and password, if you have added Paladin Cloud to your Azure AD, you can provide 'clientId' and 'tenant' values in configuration to enable SSO
```
auth: {
        AD_AUTHENTICATION: '', // Expected values: true || false || ''. //Make this true once you add PacBot application to Azure AD
        adConfig : {
            tenant: '', // Expected values: Value expected if 'AD_AUTHENTICATION' is true. // Add the tenant value provided by Azure ad after adding your application
            clientId: '' // Expected values: Value expected if 'AD_AUTHENTICATION' is true. // Add the clientId value provided by Azure ad after adding your application
        }
    }
```
