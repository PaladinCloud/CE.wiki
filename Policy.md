[create an anchor](#anchor1)

<details>
  <summary>AWS (0) </summary>
  
  ## Heading
  1. rule 1
  2. rule 2
  3. Rule 3
</details>

<details>
<summary>Azure (5) </summary>
  
1. [**Do not allow unrestricted (0.0.0.0/0) access via TCP ports 20 and 21**](#do-not-allow-unrestricted-00000-access-via-tcp-port-20-and-21)
2. [**Do not allow unrestricted (0.0.0.0/0) access via TCP port 22**](#do-not-allow-unrestricted-00000-access-via-tcp-port-12235)
3. [**Do not allow unrestricted (0.0.0.0/0) access via TCP port 135**](#do-not-allow-unrestricted-00000-access-via-tcp-port-135)
3. [**Do not allow unrestricted (0.0.0.0/0) access via TCP port 1433**](#do-not-allow-unrestricted-00000-access-via-tcp-port-1433)
4. [**Do not allow unrestricted (0.0.0.0/0) access via TCP port 1521**](#do-not-allow-unrestricted-00000-access-via-tcp-port-1521)
5. [**Do not allow unrestricted (0.0.0.0/0) access via TCP port 3306**](#do-not-allow-unrestricted-00000-access-via-tcp-port-3306)

## Do not allow unrestricted (0.0.0.0/0) access via TCP ports 20 and 21
**Risk: Critical**

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 20 and 21 to trusted IP addresses
only.  

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  File Transfer Protocol (FTP) TCP
port 20 and 21 and use for data transfer and communications by FTP clients.  If Port 20 and 21 are open to the
Internet (0.0.0.0/0) anyone can control your Virtual Machine.

**Resolution**<br/>
Option 1 – update your CI/CD pipeline
Option 2- via Azure Console:
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 20 or 21 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.
Option 3 - Azure CLI: Can this be done via CLI?

**Open Questions** – None

## Do not allow unrestricted (0.0.0.0/0) access via TCP ports 22
**Risk: Critical**

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 22 to trusted IP addresses only.  

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 22 is used for secure remote login by connecting an SSH client application with an SSH server.  If Port 22 is open to the Internet (0.0.0.0/0) anyone can control your Virtual Machine.

**Resolution**<br/>
Option 1 – update your CI/CD pipeline<br/>
Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 22 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.<br/>
Option 3 - Azure CLI: Can this be done via CLI?<br/>

Open Questions – None

## Do not allow unrestricted (0.0.0.0/0) access via TCP port 135
**Risk: Critical**

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 135 to trusted IP addresses only.  

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  Remote Procedure Call (RPC) TCP port 135 is used by Microsoft Message queuing (MSMQ) and other Microsoft Server software.  If Port 135 is open to the Internet (0.0.0.0/0) anyone can control your Virtual Machine.

**Resolution**<br/>
Option 1 – update your CI/CD pipeline<br/>
Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 135 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.
Option 3 - Azure CLI: Can this be done via CLI?

**Open Questions** - None

## Do not allow unrestricted (0.0.0.0/0) access via TCP port 1433
**Risk: Critical** 

**Description:**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1433 to trusted IP addresses only.  

**Reason:**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 1433 is used to gain access to Microsoft Azure SQL Server.  If Port 1433 is open to the internet (0.0.0.0/0) everyone has access to your SQL Server.

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console:  On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 1433 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.<br/>
* Option 3 - Azure CLI: Can this be done via CLI?

**Open Questions:**  
is this for all servers or just SQL Servers?  How do we tell if NSG is applied to SQL Server

## Do not allow unrestricted (0.0.0.0/0) access via TCP port 1521
**Risk: Critical**

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1521 to trusted IP addresses only.  

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  Remote Procedure Call (RPC) TCP port 1521is used by Oracle Database Server, if Port 1521 is open to the Internet (0.0.0.0/0) anyone can control your Oracle Database Server.

**Resolution**<br/>
Option 1 – update your CI/CD pipeline<br/>
Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 1521 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.<br/>
Option 3 - Azure CLI: Can this be done via CLI?

**Open Questions** – is this for all servers or just Oracle DB Servers?  How do we tell if NSG is applied to Oracle DB Server

## Do not allow unrestricted (0.0.0.0/0) access via TCP port 3306
**Risk:   Critical** 

**Description:**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 3306 to trusted IP addresses only.   

**Reason:**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 3306 is used to access
MySQL Database Servers.  If Port 3306 is open to the Internet (0.0.0.0/0) everyone can control your MySQL 
Database Servers.

**Resolution**<br/>
Option 1 – update your CI/CD pipeline<br/>
Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column 
has PORT set to 3306 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.<br/>
Option 3 - Azure CLI: Can this be done via CLI?

**Open Questions:**  
is this for all VMs or just MySQL?  
 
</details>

<details>
  <summary>GCP (0)</summary>
  
  ## Heading
  1. rule 1
  2. rule 2
  3. Rule 3

</details>



