![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
## AWS Cognito

Amazon Cognito simplifies integrating user sign-up and authentication into your web and mobile applications. In addition, it can authenticate users via an external identity provider. To enable user identity management, PaladinCloud has incorporated AWS Cognito for authentication purposes. Specifically, PaladinCloud has been integrated with Cognito, and its user identity is managed via the Cognito user pool. Any user who wishes to log in to PaladinCloud must first be registered in the Cognito user pool that has been configured for PaladinCloud.

AWS Cognito offers two modes of authentication for PaladinCloud:

* Basic authentication
* Azure AD authentication

## User Management in Basic Authentication

In this authentication mode, users registered in the Cognito user pool can access PaladinCloud, and their identity can be conveniently managed via the user pool in Cognito.

**To Create a User:** 

1. Go to AWS Cognito and click Manage User Pool

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/AmazonCognito.png" Height="400" width="750">

1. Click the user pool which was created for PaladinCloud, and click **Users and Groups**

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/PaladinCloud_Cognito.png" Height="300" width="750">

1. Click **Create User**
1. Fill the details and click **Create User**

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Cognitio_CreateUser.png" Height="400" width="750">

This creates the user identity and sends the invite to the user's email with a temporary password. 

You can log in to the application with these credentials. Please note that during your initial login, you will be prompted to reset your password.

**To Assign a Role:**

AWS Cognito can be used to assign roles to users in PaladinCloud. There are two roles available in PaladinCloud:
* ROLE_ADMIN - This role is meant for admin users who have all capabilities in the application.
* ROLE_USER - This role is meant for non-admin users with only read-only access to the application.

1. Navigate to the user pool and click **Users and groups**
1. Select **Groups**

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Cognito_CreateGroup.png" Height="400" width="750">

1. Select the group you want to add to users to and, Click on **Add Users**.
<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Cognito_RoleAdmin.png" Height="400" width="750">
<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Cognito_AddUserToGroupRoleAdmin.png" Height="250" width="650">

This opens a list of users. 
1. Click **+** to add the user to the group.

Alternatively, you can also add/remove groups to a user.

1. Navigate to the **Users** tab.

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Cognito_Group.png" Height="300" width="650">

1. Click **Add to group** and select a group to be added to the user.
1. To remove a group, click the **x** icon.

User Management in Azure AD Authentication

This authentication mode utilizes Azure AD as the identity store, with AWS Cognito as the intermediary. User identity and membership are managed within Azure AD rather than Cognito. Click here for more information on [Azure Active Directory](https://github.com/PaladinCloud/CE/wiki/enable-azure-active-directory)

