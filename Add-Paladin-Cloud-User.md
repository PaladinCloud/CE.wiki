There are two ways to add a new Paladin cloud user. DB Mechanism and Azure AD. If you are using Azure AD as the authentication provider, you can manage the users using Azure AD. This document explains the steps to add a new Paladin cloud user using the DB mechanism. 

To add a new Paladin cloud user,

1. Connect to the Paladin RDS instance using 

`db_url, db_username, db_password`

Once you are connected to the RDS instance,

2. Insert user details in the oauth_user table.
  ```
    insert into oauth_user(id,user_id,user_name,first_name,last_name,email,created_date,modified_date) values (<unique-id>,'<userid>','<name>','<first 
  name>','<last name>','<email>',CURDATE(),CURDATE());
  ```

3. Insert user credentials in the oauth_user_credentials.

4. bcrypt the password.

You may use an online tool for bcryption. For e.g https://www.browserling.com/tools/bcrypt
  ```
     insert into oauth_user_credentials (id, password, type) values('<unique-id in oauth_user>','<bcrypted password','db');
  ```
5. Insert role mapping in the oauth_user_role_mapping.

  ```
     Role ids supported

         1- Normal User
         703- Admin User
  ```
  ```
  insert into oauth_user_role_mapping(userRoleId,userId,roleId,clientId,allocator,createdDate,modifiedDate) values 
  (UUID(),'<userid>','<role_id>','22e14922-87d7-4ee4-a470-da0bb10d45d3','PacBotAdmin',CURDATE(),CURDATE());
  ```
Test