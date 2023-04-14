Paladin supports three modes of deployment: HTTP, HTTPS internal, and HTTPS external. This guide will walk you through the steps to deploy Paladin in each mode. **Note that, with the HTTP mode, you need a self-signed certificate for Cognito authentication**. The other two modes will work with a self-signed SSL or a Trusted CA Signed SSL Certificate. Paladin uses Amazon Certificate Manager (ACM) for Trusted CA Signed SSL Certificates.

### Internal Deployment with HTTP and Self-Signed Certificate

To deploy Paladin internally using HTTP, 

1. Check out the chore/http_deployment_fix branch:

    `git pull`

    `git checkout chore/http_deployment_fix`

2. Update the following variables in your configuration:

    `MAKE_ALB_INTERNAL = True`

    `ALB_PROTOCOL = "HTTPS"`

    `SSL_CERTIFICATE_ARN = "arn:aws:acm:us-east-1:xxxxxxxxxxxxxxxxx"`

    `PALADINCLOUD_DOMAIN = "paladincloud.example.io"`

**A self-signed certificate is required for Cognito authentication in this mode.**

### Internal Deployment with HTTPS, Custom Domain, and Amazon Certificate Manager

To deploy Paladin internally using HTTPS and a custom domain, update the following variables in your configuration:

    `MAKE_ALB_INTERNAL = False`

    `ALB_PROTOCOL = "HTTPS"`

    `SSL_CERTIFICATE_ARN = "arn:aws:acm:us-east-1:xxxxxxxxxxxxxxxxx"`

    `PALADINCLOUD_DOMAIN = "paladincloud.example.io"`

**Note:** Internal deployments can only be accessible within that VPC.

 
### External Deployment with HTTPS, Custom Domain, and Amazon Certificate Manager

To deploy Paladin externally using HTTPS and a custom domain, update the following variables in your configuration:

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

    `*.amazonaws.com or your valid domain name:`
    `$ openssl req -new -x509 -nodes -sha256 -days 365 -key my-   private-key.pem -outform PEM -out my-certificate.pem`

3. Import the self-signed certificate to ACM:

    `$ aws acm import-certificate --certificate file://my-/  certificate.pem --private-key file://my-private-key.pem --region 
    <AWS_REGION_WHERE_YOU_ARE_TRYING_TO_DEPLOY>`

Once the certificate is imported to ACM, copy the ARN of the certificate.

To obtain an SSL certificate from ACM for a custom domain, follow the instructions in the [AWS documentation](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)