<details>
  <summary>AWS</summary>
  
  ## Heading
  1. p1
  2. p2
     * stuff
     * stuff
</details>

<details>
  <summary>Azure</summary>
  
1. [**Do not allow unrestricted (0.0.0.0/0) access via TCP port 1433**](/paladincloud/rev1/wiki/Policy/do-not-allow-unrestricted-access-via-tcp-port-1433)
2. **Do not allow unrestricted (0.0.0.0/0) access via TCP port 3306**

[create an anchor](Anchor-in-markdown)


**<a name="do-not-allow-unrestricted-access-via-tcp-port-1433">
Do not allow unrestricted (0.0.0.0/0) access via TCP port 1433
</a>**

***
**Risk:   Critical** 

**Description:**
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1433 to trusted IP addresses only.  

**Reason:**
Reduces your attack surface by implementing the principle of least privilege.  TCP port 1433 is used to gain access Microsoft Azure SQL Server.  If Port 1433 is open to the internet (0.0.0.0/0) anyone has access to your SQL Server.

**Resolution**
Option 1 – update your CI/CD pipeline
Option 2- via Azure Console:
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column has PORT set to 1433 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.
Option 3 - Azure CLI:
Can this be done via CLI?

**Open Questions:**  
is this for all servers or just SQL Servers?  How do we tell if NSG is applied to SQL Server

**Do not allow unrestricted (0.0.0.0/0) access via TCP port 3306**
***
**Risk:   Critical** 

**Description:**
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 3306 to trusted IP addresses only.   

**Reason:**
Reduces your attack surface by implementing the principle of least privilege.  TCP port 3306 is used to access
MySQL Database Servers.  If Port 3306 is open to the Internet (0.0.0.0/0) anyone can control your MySQL 
Database Servers.

**Resolution**
Option 1 – update your CI/CD pipeline
Option 2- via Azure Console:
On the Inbound security rules page, find the NSG identified by Paladin Cloud.  You will see the SOURCE column 
has PORT set to 3306 and the PROTOCOL set to TCP. Change Any (0.0.0.0/0) to a trusted IP address.
Option 3 - Azure CLI:
Can this be done via CLI?

**Open Questions:**  
is this for all VMs or just MySQL?  

</details>

<details>
  <summary>GCP</summary>
  
  ## Heading
  1. p1
  2. p2
     * stuff
     * stuff
</details>


