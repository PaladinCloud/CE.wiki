Paladin Cloud supports three modes of deployment: HTTP, HTTPS internal, and HTTPS external. This guide will walk you through the steps to deploy Paladin Cloud in each mode. **Note that, with the HTTP mode, you need a self-signed certificate for Cognito authentication**. The other two modes will work with a Trusted CA Signed SSL Certificate. Paladin Cloud uses Amazon Certificate Manager (ACM) for Trusted CA Signed SSL Certificates.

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

### How to Obtain a Self-Signed Certificate

Follow these steps to generate a self-signed certificate:
1. Generate a private key:

    `$ openssl genrsa 2048 > my-private-key.pem`

2. Generate a certificate using the private key. Fill in the required fields randomly, except for the Common Name, which should be either 

    **.amazonaws.com** or **your valid domain name:**

    `$ openssl req -new -x509 -nodes -sha256 -days 365 -key my-private-key.pem -outform PEM -out my-certificate.pem`

3. Import the self-signed certificate to ACM:

    `$ aws acm import-certificate --certificate file://my-certificate.pem --private-key file://my-private-key.pem --region
    <AWS_REGION_WHERE_YOU_ARE_TRYING_TO_DEPLOY>`

**Note:** This command works only in AWS CLI version 1.x

Once the certificate is imported to ACM, copy the ARN of the certificate.

To obtain an SSL certificate from ACM for a custom domain, follow the instructions in the [AWS documentation](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)