[create an anchor](#anchor1)

<details>
  <summary>AWS (0) </summary>
  
  ## Heading
  1. rule 1
  2. rule 2
  3. Rule 3
</details>

<details>
<summary>Azure (9) </summary>
  
1. [**Do not allow unrestricted access to FTP ports 20 and 21**](#do-not-allow-unrestricted-access-to-ftp-ports-20-and-21)
1. [**Do not allow unrestricted access to SSH port 22**](#do-not-allow-unrestricted-access-to-ssh-port-22)
1. [**Do not allow unrestricted access to RPC port 135**](#do-not-allow-unrestricted-access-to-rpc-port-135)
1. [**Do not allow unrestricted access SQL Server port 1433**](#do-not-allow-unrestricted-access-to-sql-server-port-1433)
1. [**Do not allow unrestricted access to RPC port 1521**](#do-not-allow-unrestricted-access-to-rpc-port-1521)
1. [**Do not allow unrestricted access to MySQL Server port 3306**](#do-not-allow-unrestricted-access-to-mysql-server-port-3306)
1. [**Do not allow unrestricted access to RDP port 3389**](#do-not-allow-unrestricted-access-to-rdp-port-3389)
1. [**Do not allow unrestricted access to PostgreSQL Server port 5432**](#do-not-allow-unrestricted-access-to-postgresql-server-port-5432)
1. [**Do not allow unrestricted SQL Database access**]( #do-not-allow-unrestricted-sql-database-access)
1. [**Enable Azure Threat Detection alerts for SQL database servers**](#enable-azure-threat-detection-alerts-for-sql-database-servers)
1. [**Always use public/private keys for SSH authentication**](#always-use-publicprivate keys for SSH authentication)


## Do not allow unrestricted access to FTP ports 20 and 21
**Risk: Critical**<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 20 and 21 to trusted IP addresses
only.  

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  File Transfer Protocol (FTP) TCP
port 20 and 21 and use for data transfer and communications by FTP clients.  If Port 20 and 21 are open to the
Internet (0.0.0.0/0) anyone can control your Virtual Machine. <br/>

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console: <br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 20 or 21 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address. <br/>
* Option 3 - Azure CLI: Can this be done via CLI?<br/>

**Open Questions** – None<br/>
## Do not allow unrestricted access to SSH port 22
**Risk: Critical**<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 22 to trusted IP addresses only.  

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 22 is used for secure remote login by connecting an SSH client application with an SSH server.  If Port 22 is open to the Internet (0.0.0.0/0) anyone can control your Virtual Machine. <br/>

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 22 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.<br/>
* Option 3 - Azure CLI: Can this be done via CLI?<br/>

**Open Questions** – None<br/>
## Do not allow unrestricted access to RPC port 135
**Risk: Critical**<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 135 to trusted IP addresses only.  

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  Remote Procedure Call (RPC) TCP port 135 is used by Microsoft Message queuing (MSMQ) and other Microsoft Server software.  If Port 135 is open to the Internet (0.0.0.0/0) anyone can control your Virtual Machine. <br/>

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 135 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address. <br/>
* Option 3 - Azure CLI: Can this be done via CLI? <br/>

**Open Questions** – None<br/>
## Do not allow unrestricted access to SQL Server port 1433
**Risk: Critical**<br/> 

**Description:**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1433 to trusted IP addresses only.  

**Reason:**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 1433 is used to gain access to Microsoft Azure SQL Server.  If Port 1433 is open to the internet (0.0.0.0/0) everyone has access to your SQL Server. <br/>

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 1433 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.<br/>
* Option 3 - Azure CLI: Can this be done via CLI? <br/>

**Open Questions:**   is this for all servers or just SQL Servers?  How do we tell if NSG is applied to SQL Server
## Do not allow unrestricted access to RPC port 1521
**Risk: Critical**<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1521 to trusted IP addresses only.  <br/>

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  Remote Procedure Call (RPC) TCP port 1521 is used by Oracle Database Server, if Port 1521 is open to the Internet (0.0.0.0/0) anyone can control your Oracle Database Server. <br/>

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 1521 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.<br/>
* Option 3 - Azure CLI: Can this be done via CLI? <br/>

**Open Questions** – is this for all servers or just Oracle DB Servers?  How do we tell if NSG is applied to Oracle DB Server
## Do not allow unrestricted access to MySQL Server port 3306
**Risk:   Critical** <br/>

**Description:**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 3306 to trusted IP addresses only.   <br/>

**Reason:**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 3306 is used to access
MySQL Database Servers.  If Port 3306 is open to the Internet (0.0.0.0/0) everyone can control your MySQL 
Database Servers. <br/>

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column 
has PORT set to 3306 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.<br/>
* Option 3 - Azure CLI: Can this be done via CLI? <br/>

**Open Questions:**  is this for all VMs or just MySQL?  
## Do not allow unrestricted access to RDP port 3389
**Risk: Critical**<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 3389 to trusted IP addresses only.  <br/>

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  Remote Desktop Protocol (RDP) TCP port 3389 is used for secure remote GUI login to Virtual Machines.  If Port 3389 is open to the Internet (0.0.0.0/0) anyone can control your Virtual Machine.<br/>

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 3389 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.<br/>
* Option 3 - Azure CLI: Can this be done via CLI?<br/>

**Open Questions** – None<br/>
## Do not allow unrestricted access to PostgreSQL Server port 5432
**Risk: Critical**<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 5432 to trusted IP addresses only.  <br/>

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 5432 is used to access PostgreSQL Database Servers.  If Port 5432 is open to the Internet (0.0.0.0/0) anyone can control your PostgreSQL Database Servers.<br/>

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 5432 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.<br/>
* Option 3 - Azure CLI: Can this be done via CLI?<br/>

**Open Questions:** – is this for all VMs or just PostgreSQL?  <br/>
## Do not allow unrestricted SQL Database access
**Risk: Critical**<br/>

**Description**<br/>
Restrict associated Firewalls to IP addresses from specific, authorized networks.  <br/>

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  By default, a Microsoft SQL server firewall contains a StartIP of 0.0.0.0 and an EndIP of 0.0.0.0, allowing access to all Microsoft Azure services.  Custom rules can be set up with StartIP of 0.0.0.0 and EndIP of 255.255.255.255 to allow access from any IP address over the Internet. If your Firewall is open to the Internet (0.0.0.0/0) anyone can access your SQL Database.<br/>

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console:<br/>
On the Firewalls and virtual networks page, find the Firewall identified by Paladin Cloud.  Set **Allow access to Azure services**  to **OFF**.  Additionally, change **START IP** and **END IP** to a trusted IP addresses if necessary.
* Option 3 - Azure CLI: Can this be done via CLI?<br/>

**Open Questions:** – none  
## Enable Azure Threat Detection alerts for SQL database servers
**Risk: Critical**<br/>

**Description**<br/>
Advanced Threat Protection is not enabled by default.  Enable Advanced Threat Protection service to email appropriate threat response team member(s) when abnormal activities are detected on Azure SQL database servers. <br/>

**Reason**<br/>
By configuring one or more (ideal) email addresses to receive alerts ensures that anomalous activity is reported as soon as possible to the right person or service allow for faster and more efficient mitigation of any potential risk.

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console:<br/>
Find the SQL Server identified by Paladin Cloud.  Open the **Advance Data Security**  page,.  Check the **Send alerts to**  box, then add appropriate email addresses
* Option 3 - Azure CLI: Can this be done via CLI?<br/>

**Open Questions:** – none  

## Always use public/private keys for SSH authentication
**Risk: Critical**<br/>

**Description**<br/>
SSH keys are the best way to secure your Linux virtual machines<br/>

**Reason**<br/>
SSH keys provide a level of authorization that can only be fulfilled by privileged users who have the private key associated with the public key created on these virtual machines. An attacker may be able to get access to the virtual machine’s public key, but without the private key will not be to gain access to the server.

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2 - via Azure Console: I need developer help here<br/>
* Option 3 - Azure CLI: Can this be done via CLI?<br/>

**Open Questions:** – none  

</details>

<details>
  <summary>GCP (0)</summary>
  
  ## Heading
  1. rule 1
  2. rule 2
  3. Rule 3

</details>
