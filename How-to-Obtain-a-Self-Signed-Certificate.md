
This document gives detailed steps to generate a self-signed certificate.

1. Generate a private key:

`$ openssl genrsa 2048 > my-private-key.pem
`

2. Generate a certificate using the private key. Fill in the required fields randomly, except for the Common Name, which should be either 
**.amazonaws.com** or **your valid domain name:**

`$ openssl req -new -x509 -nodes -sha256 -days 365 -key my-private-key.pem -outform PEM -out my-certificate.pem`

3. Import the self-signed certificate to ACM:

`$ aws acm import-certificate --certificate file://my-certificate.pem --private-key file://my-private-key.pem --region <AWS_REGION_WHERE_YOU_ARE_TRYING_TO_DEPLOY>`

**Note:** This command works only in AWS CLI version 1.x

Once the certificate is imported to ACM, copy the ARN of the certificate.

To obtain an SSL certificate from ACM for a custom domain, follow the instructions in the [AWS documentation](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)