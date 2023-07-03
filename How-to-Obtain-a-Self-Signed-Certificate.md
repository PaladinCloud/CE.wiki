![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
Generating a self-signed certificate in an EC2 Instance is crucial for establishing secure communication channels. This guide provides detailed instructions to help you generate a self-signed certificate seamlessly. Follow the steps below to create a self-signed certificate:

1. Generate a private key:

`$ openssl genrsa 2048 > my-private-key.pem
`

**Note:** **my-private-key.pem** is a placeholder representing the user-defined file name that the preceding command can generate. You can replace **my-private-key.pem** with any name of your choice when executing the command. Make sure that you use the same name for subsequent commands too.

2. Generate a certificate using the private key. Fill in the required fields randomly, except for the Common Name, which should be either 
**.amazonaws.com** or **your valid domain name:**

`$ openssl req -new -x509 -nodes -sha256 -days 365 -key my-private-key.pem -outform PEM -out my-certificate.pem`

**Note:** **my-certificate-key.pem** is a placeholder representing the user-defined file name that the preceding command can generate. You can replace **my-certificate.pem** with any name of your choice when executing the command. Make sure that you use the same name for subsequent command too.


3. Import the self-signed certificate to ACM:

`$ aws acm import-certificate --certificate file://my-certificate.pem --private-key file://my-private-key.pem --region <AWS_REGION_WHERE_YOU_ARE_TRYING_TO_DEPLOY>`

**Note:** This command works only in AWS CLI version 1.x

Once the certificate is imported to ACM, copy the ARN of the certificate.

To obtain an SSL certificate from ACM for a custom domain, follow the instructions in the [AWS documentation](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)