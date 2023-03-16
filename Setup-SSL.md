This document describes the process to configure SSL with AWS Internal URL and for a specific domain. 

To secure Paladin by enabling SSL, follow the steps below and configure the following variables in **local.py**

**Note:** With the switch to Amazon Cognito for authentication, Paladin Cloud now requires a domain and public SSL. Engineering is investigating ways to lower that requirement to a self-signed cert but for now Cognito only seems to work on a public SSL with a custom domain/subdomain.


1. Set ALB_PROTOCOL to HTTPS
2. Set SSL_CERTIFICATE_ARN with the ARN obtained from ACM
3. Set PALADINCLOUD_DOMAIN if you have any, or else remove it. ** 

After making the above changes, you can run the install command if you are installing for the first time or redeploy command if you have already installed Paladin.

## Configure SSL with AWS Internal URL
If you don't have any domain for Paladin and want to use AWS internal URL with HTTPS, follow the steps below:
1. Create a self-signed certificate for the internal URL.
2. Upload it in **AWS ACM**(Certificate Manager) and copy the ARN of that certificate.
3. Update **local.py** to have the **ALB_PROTOCOL=HTTPS and SSL_CERTIFICATE_ARN=< copied-arn-value>**
4. Run **sudo python manager.py install** if you are installing for the first time or **sudo python manager.py redeploy** if you have already installed 
   Paladin.

 **Example: With a Self-Signed AWS Internal URL**
```
ALB_PROTOCOL=HTTPS
SSL_CERTIFICATE_ARN = "arn:was:acm:us-east-1:account_id: certificate/54d327ce-5f17-4a3a-9cb3-77dc10fa8371"
PALADINCLOUD_DOMAIN= ""

```
## Configure SSL for a Specific Domain
1. Create a domain for Paladin.
2. Obtain an SSL certificate for the domain or Create a self-signed certificate.
3. Upload it in **AWS ACM** (Certificate Manager) and copy the ARN of that certificate
4. Update **local.py** to have the

```
ALB_PROTOCOL=HTTPS
SSL_CERTIFICATE_ARN = < copied-arn-value >
PALADINCLOUD_DOMAIN= < created-domain-name >

```
5. Run **sudo python manager.py install** if you are installing for the first time or **sudo python manager.py redeploy** if you have already installed 
   Paladin.

**Example: With External Domain**

```
ALB_PROTOCOL=HTTPS
SSL_CERTIFICATE_ARN = "arn:was:acm:us-east-1:account_id: certificate/54d327ce-5f17-4a3a-9cb3-77dc10fa8371"
PALADINCLOUD_DOMAIN= "paladincloud.com"

```
