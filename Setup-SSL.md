This document describes the process of configuring SSL for a specific domain. 

To secure Paladin by enabling SSL, follow the steps below and configure the following variables in **local.py**

**Note:** With the switch to Amazon Cognito for authentication, Paladin Cloud now requires a domain and public SSL. Engineering is investigating ways to lower that requirement to a self-signed cert, but for now, Cognito only seems to work on a public SSL with a custom domain/subdomain.


1. Set ALB_PROTOCOL to HTTPS
2. Set SSL_CERTIFICATE_ARN with the ARN obtained from ACM
3. Set PALADINCLOUD_DOMAIN if you have any, or else remove it. ** 

After making the above changes, you can run the **install** command if you are installing it for the first time or **redeploy** command if you have already installed Paladin.


## Configure SSL for a Specific Domain
1. Create a domain for Paladin.
2. Obtain an SSL certificate for the domain using **AWS ACM**
3. Copy the ARN of that certificate
4. Update **local.py** to have the

```
ALB_PROTOCOL=HTTPS
SSL_CERTIFICATE_ARN = < copied-arn-value >
PALADINCLOUD_DOMAIN= < created-domain-name >

```
5. Run **sudo python manager.py install** if you are installing for the first time or **sudo python manager.py redeploy** if you have already installed 
   Paladin.

**Example:**

```
ALB_PROTOCOL=HTTPS
SSL_CERTIFICATE_ARN = "arn:was:acm:us-east-1:account_id: certificate/54d327ce-xxxxxxx-xxxxxx"
PALADINCLOUD_DOMAIN= "alpha.paladincloud.com"
```
