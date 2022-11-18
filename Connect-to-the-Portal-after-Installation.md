# Connect to the Portal after the Installation

This document describes the process to connect to the portal after a successful installation. Once the installation is complete, you get the Paladin Cloud URL. The URL differs based on the configuration (Internal/External). If the installation is configured with AWS Internal URL, you can access it through VPN or Windows VM. If it is configured for a specific domain, you have to do a security group change.

## For Windows VM
1. Once the installation is complete, use the Paladin Cloud URL and login credentials displayed on the screen. 

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/PaladinCloudInstaller.png" Height="200" width="700">

2. Go to the EC2 Console. 
3. On the **Instance** page, click **Launch Instance**.
4. Add a name for the Instance.
5. Add the Key Pair and Storage information.
6. Go to Network settings and select the VPC you have installed.

## For VPN
Use the following link for steps for the VPN:

https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-getting-started.html

## Allow Security Group Changes after Installation

1. Go to the EC2 console.
2. Select **Load Balancer** from the menu on the left.
3. Select the Paladin Cloud Load balancer.
4. Under **Security**, click the link in the security group.

<img src="https://github.com/PaladinCloud/CE/blob/master/wiki/images/Connect_to_Portal_SecurityGroupChange.png" height="150">

**Note:** Do not click **Edit Security Group**

This opens the security group page.
 
5. On the security group page, click **Inbound Rules**.

This opens the Edit Inbound Rules page.

6. On the Edit Inbound Rules page, under Source, select **Anywhere from IPv4** from the drop-down list and click **Save Rule**.
 
