## Configurations
Here we will discuss about the types of configurations available for webapp and how it will impact the application.

### Required configurations
* Feature modules visibility: Each feature module can be configured to be displayed or hidden on need basis.
```
featureModules: {
        COMPLIANCE_MODULE: true, // Expected values: true || false. // Set value as false to hide the module
        ASSETS_MODULE: true, // Expected values: true || false. // Set value as false to hide the module
        OMNI_SEARCH_MODULE: true, // Expected values: true || false. // Set value as false to hide the module
        TOOLS_MODULE: false, // Expected values: true || false. // By default this module is not shown as there is no content added for this
        ADMIN_MODULE: true, // Expected values: true || false. // Set value as false to hide the module
    }
```