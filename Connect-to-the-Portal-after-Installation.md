![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
This document describes the process of connecting to the portal after a successful installation. Once the installation is complete, you get the Paladin Cloud URL. The URL differs based on the configuration (Internal/External). If the installation is configured with AWS Internal URL, you can access it through VPN or Windows VM. If it is configured for a specific domain, you have to do a security group change.

## For Windows VM
1. Once the installation is complete, use the Paladin Cloud URL and relevant login credentials. 

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/ConnectToPortal.png" Height="200" width="700">

2. Go to the EC2 Console. 
3. On the **Instance** page, click **Launch Instance**.
4. Add a name for the Instance.
5. Add the Key Pair and Storage information.
6. Go to Network settings and select the VPC you have installed.

## For VPN
Use the following link for steps for the VPN:

https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-getting-started.html

