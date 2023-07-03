![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
Paladin Cloud supports three modes of deployment: HTTP, HTTPS internal, and HTTPS external. This guide will walk you through the steps to deploy Paladin Cloud in each mode. **Note that, with the HTTP mode, you need a self-signed certificate for Cognito authentication**. The other two modes will work with a Trusted CA Signed SSL Certificate. Paladin Cloud uses Amazon Certificate Manager (ACM) for Trusted CA Signed SSL Certificates. Detail steps on adding SSL certification are given [here](https://github.com/PaladinCloud/CE/wiki/How-to-Obtain-a-Self-Signed-Certificate)

### Internal Deployment with HTTP and Self-Signed Certificate

To deploy Paladin Cloud internally using HTTP, 

1. Check out the chore/s3_fix_v2.0.2 branch:

    `git pull`

    `git checkout chore/s3_fix_v2.0.2`

2. Update the following variables in your local.py:

    `MAKE_ALB_INTERNAL = True`

    `ALB_PROTOCOL = "HTTP"`

    `SSL_CERTIFICATE_ARN = "arn:aws:acm:us-east-1:xxxxxxxxxxxxxxxxx"`

    `PALADINCLOUD_DOMAIN = ""`

**A self-signed certificate is required for Cognito authentication in this mode.**

### Internal Deployment with HTTPS, Custom Domain, and Amazon Certificate Manager

To deploy Paladin Cloud internally using HTTPS and a custom domain, update the following variables in your local.py:

    `MAKE_ALB_INTERNAL = True`

    `ALB_PROTOCOL = "HTTPS"`

    `SSL_CERTIFICATE_ARN = "arn:aws:acm:us-east-1:xxxxxxxxxxxxxxxxx"`

    `PALADINCLOUD_DOMAIN = "paladincloud.example.io"`

**Note:** Internal deployments can only be accessible within that VPC.

 
### External Deployment with HTTPS, Custom Domain, and Amazon Certificate Manager

To deploy Paladin Cloud externally using HTTPS and a custom domain, update the following variables in your local.py:

    `MAKE_ALB_INTERNAL = False`

    `ALB_PROTOCOL = "HTTPS"`

    `SSL_CERTIFICATE_ARN = "arn:aws:acm:us-east-1:xxxxxxxxxxxxxxxxx"`

    `PALADINCLOUD_DOMAIN = "paladincloud.example.io"`

To perform an external deployment, you need to have a custom domain.

