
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
## Do not allow unrestricted access to RDP ports 3389
**Risk: Critical**<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 3389 to trusted IP addresses only.  <br/>

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  Remote Desktop Protocol (RDP) TCP port 3389 is used for secure remote GUI login to Virtual Machines.  If Port 3389 is open to the Internet (0.0.0.0/0) anyone can control your Virtual Machine.<br/>

**Resolution**<br/>
* Option 1 – update your CI/CD pipeline<br/>
* Option 2- via Azure Console:<br/>
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 3389 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.<br/>
Option 3 - Azure CLI: Can this be done via CLI?<br/>

Open Questions – None<br/>
