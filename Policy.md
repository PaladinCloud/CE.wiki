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
  
**Do not allow unrestricted (0.0.0.0/0) access via TCP port 1433**

**Risk:** 
<style>p{color:red;}</style>
*Critical*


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

**Open Questions **– is this for all servers or just SQL Servers?  How do we tell if NSG is applied to SQL Server
</details>

<details>
  <summary>GCP</summary>
  
  ## Heading
  1. p1
  2. p2
     * stuff
     * stuff
</details>


