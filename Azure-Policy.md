<details>
  <summary>Compute</summary>

1. [**Deny public access to FTP ports 20 and 21**](#deny-public-access-to-ftp-ports-20-and-21)
1. [**Deny public access to SSH port 22**](#deny-public-access-to-ssh-port-22)
1. [**Deny public access to RPC port 135**](#deny-public-access-to-rpc-port-135)
1. [**Deny public access to SQL Server port 1433**](#deny-public-access-to-sql-server-port-1433)
1. [**Deny public access to Oracle port 1521**](#deny-public-access-to-oracle-port-1521)
1. [**Deny public access to MySQL Server port 3306**](#deny-public-access-to-mysql-server-port-3306)
1. [**Deny public access to RDP port 3389**](#deny-public-access-to-rdp-port-3389)
1. [**Deny public access to PostgreSQL Server port 5432**](#deny-public-access-to-postgresql-server-port-5432)
1. [**Deny public UDP access**](#deny-public-udp-access)
1. [**Disable Virtual Machine IP Forwarding**](#disable-virtual-machine-ip-forwarding)
1. [**Disable Password Authentication**](#disable-password-authentication)
1. [**Enable VM Just In Time access control**](#enable-vm-just-in-time-access-control)
1. [**Enable Network Security Groups on Virtual Machines**](#enable-network-security-groups-on-virtual-machines)
1. [**Enable Adaptive Application Controls**](#enable-adaptive-application-controls)
1. [**Resolve App Service Health check issues**](#resolve-app-service-health-check-issues)
</details>
<details>
  <summary>Databases</summary>

1. [**Deny public SQL database access**]( #deny-public-sql-database-access)
1. [**Deny public MySQL database access**]( #deny-public-mysql-database-access)
1. [**Deny public Oracle database access**]( #deny-public-oracle-database-access)
1. [**Enable Redis Cache SSL**](#enable-redis-cache-ssl)
1. [**Enable SQL Advance Threat Detection**](#enable-azure-sql-advanced-threat-detection)
1. [**Enable SQL Advance Threat Detection alerts**](#enable-azure-sql-advanced-threat-detection-alerts)
</details>

<details>
  <summary>DevOps</summary>

1. [**Enable Create, Update, Delete SQL Server Firewall Rule Activity Log Alert**](#enable-create-update-delete-sql-server-firewall-rule-activity-log-alert)
1. [**Enable Create, Update, Delete MySQL Database Activity Log Alert**](#enable-create-update-delete-mysql-database-activity-log-alert)
1. [**Enable Create, Update, Delete PostgreSQL Database Activity Log Alert**](#enable-create-update-delete-postgreSQL-database-activity-log-alert)
1. [**Enable Create, Update, Delete NSG Rule Activity Log Alert**](#enable-create-update-delete-nsg-rule-activity-log-alert)
1. [**Enable Create, Delete Virtual Machine Activity Log Alert**](#enable-create-update-delete-virtual-machine-activity-log-alert)
1. [**Enable Update Key Vault Activity Log Alert**](#enable-update-key-vault-activity-log-alert)
1. [**Enable Update Security Policy Activity Log Alert**](#enable-update-security-policy-activity-log-alert)
</details>

<details>
  <summary>Network</summary>

1. [**Deny NSG public access to RDP port 3389**](#deny-nsg-public-access-to-rdp-port-3389)
1. [**Deny NSG public UDP access**](#deny-nsg-public-udp-access)</details>

<details>
  <summary>Storage</summary>

1. [**Enable 'boot' volume Disk Encryption**](#enable-boot-volume-disk-encryption)
</details>

<details>
  <summary>Tagging</summary>

1. [**Assign Blob Container mandatory tags**](#assign-mandatory-tags-to-blob-container)
1. [**Assign Disk Storage mandatory tags**](#assign-disk-storage-mandatory-tags)
1. [**Assign Storage Account mandatory tags**](#assign-storage-account-mandatory-tags)
1. [**Assign Resource Group mandatory tags**](#assign-resource-group-mandatory-tags)
1. [**Assign Security Center mandatory tags**](#assign-security-center-mandatory-tags)
1. [**Assign Network Interface mandatory tags**](#assign-network-interface-mandatory-tags)
1. [**Assign Network Security Group mandatory tags**](#assign-network-security-group-mandatory-tags)
1. [**Assign Virtual Network mandatory tags**](#assign-virtual-network-mandatory-tags)
1. [**Assign Virtual Machine mandatory tags**](#assign-virtual-machine-mandatory-tags)
1. [**Assign SQL Database mandatory tags**](#assign-sql-database-mandatory-tags)
1. [**Assign Databricks mandatory tags**](#assign-databricks-mandatory-tags)
1. [**Assign SQL Server mandatory tags**](#assign-sql-server-mandatory-tags)
1. [**Assign Load Balancer mandatory tags**](#assign-load-balancer-mandatory-tags)
1. [**Assign MySQL Server mandatory tags**](#assign-mandatory-tags-to-mysql-database)
</details>


## Deny public access to FTP ports 20 and 21
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 20 and 21 to trusted IP addresses
only.  

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  File Transfer Protocol (FTP) TCP
ports 20 and 21 are used for data transfer and communications by FTP clients.  If Port 20 and 21 are open to the
Internet (0.0.0.0/0) your Virtual Machine is vulnerable to attack. <br/>

**Remediation:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public access to SSH port 22
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 22 to trusted IP addresses only.  

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 22 is used for secure remote login by connecting an SSH client application with an SSH server.  If Port 22 is open to the Internet (0.0.0.0/0) your Virtual Machine is vulnerable to attack. <br/>

**Resolution:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)



## Deny public access to RPC port 135
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 135 to trusted IP addresses only.  

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  Remote Procedure Call (RPC) TCP port 135 is used by Microsoft Message queuing (MSMQ) and other Microsoft Server software.  If Port 135 is open to the Internet (0.0.0.0/0) your Virtual Machine is vulnerable to attack. <br/>

**Remediation:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

**Open Questions** – is this any VM or only VM hosting RPC?<br/>


## Deny public access to SQL Server port 1433
**Risk: Critical**<br/> 

**Description:**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1433 to trusted IP addresses only.  

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Reason:**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 1433 is used to gain access to Microsoft Azure SQL Server.  If Port 1433 is open to the internet (0.0.0.0/0) your SQL Server is vulnerable to attack. <br/>

**Resolution:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public access to Oracle port 1521
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1521 to trusted IP addresses only.  <br/>

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 1521 is used by Oracle Database Server, if Port 1521 is open to the Internet (0.0.0.0/0) your Oracle Database Server is vulnerable to attack. <br/>

**Resolution:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public access to MySQL Server port 3306
**Risk:   Critical** <br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description:**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 3306 to trusted IP addresses only.   <br/>

**Reason:**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 3306 is used to access
MySQL Database Servers.  If Port 3306 is open to the Internet (0.0.0.0/0) your MySQL Database Server is vulnerable to attack.<br/>

**Remediation:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public access to RDP port 3389
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 3389 to trusted IP addresses only.  <br/>

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  Remote Desktop Protocol (RDP) TCP port 3389 is used for secure remote GUI login to Virtual Machines.  If Port 3389 is open to the Internet (0.0.0.0/0) your Virtual Machine is vulnerable to attack.<br/>

**Remediation:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public access to PostgreSQL Server port 5432
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 5432 to trusted IP addresses only.  <br/>

**Reason**<br/>
Reduces your attack surface by implementing the principle of least privilege.  TCP port 5432 is used to access PostgreSQL Database Servers.  If Port 5432 is open to the Internet (0.0.0.0/0) your PostgreSQL Database Virtual Machines are vulnerable to attack.<br/>

**Remediation:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public SQL database access
**Risk: Critical**<br/>

**Target:** [SQL database](https://azure.microsoft.com/en-us/products/azure-sql/database/)<br/>
**Requires:** [Firewall](https://docs.microsoft.com/en-us/azure/firewall/overview)<br/>

**Description**<br/>
Restrict associated Firewalls to IP addresses from specific, authorized networks.  Reduce your attack surface by implementing the principle of least privilege.  By default, a Microsoft SQL server firewall contains a StartIP of 0.0.0.0 and an EndIP of 0.0.0.0, allowing access to all Microsoft Azure services.  Custom rules can be set up with StartIP of 0.0.0.0 and EndIP of 255.255.255.255 to allow access from any IP address over the Internet. If your Firewall is open to the Internet (0.0.0.0/0) anyone can access your SQL Database.<br/>

**Remediation:**<br/>
[Update Firewall Rules](https://docs.microsoft.com/en-us/azure/azure-sql/database/firewall-create-server-level-portal-quickstart?view=azuresql)


## Deny public MySQL database access
**Risk: Critical**<br/>

**Target:** [MySQL database](https://docs.microsoft.com/en-us/azure/mysql/concepts-security)<br/>
**Requires:** [Firewall](https://docs.microsoft.com/en-us/azure/firewall/overview)<br/>

**Description**<br/>
Restrict associated Firewalls to IP addresses from specific, authorized networks.  Reduce your attack surface by implementing the principle of least privilege.  By default, a Microsoft SQL server firewall contains a StartIP of 0.0.0.0 and an EndIP of 0.0.0.0, allowing access to all Microsoft Azure services.  Custom rules can be set up with StartIP of 0.0.0.0 and EndIP of 255.255.255.255 to allow access from any IP address over the Internet. If your Firewall is open to the Internet (0.0.0.0/0) anyone can access your SQL Database.<br/>

**Remediation:**<br/>
[Update Firewall Rules](https://docs.microsoft.com/en-us/azure/azure-sql/database/firewall-create-server-level-portal-quickstart?view=azuresql)


## Deny public Oracle database access
**Risk: Critical**<br/>

**Target:** [Oracle database](https://docs.microsoft.com/en-us/azure/virtual-machines/workloads/oracle/oracle-overview)<br/>
**Requires:**<br/>
[Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>
[Virtual machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>

**Description**<br/>
????<br/>

**Remediation:**<br/>
[Update network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public UDP access
**Risk: High**

**Target:** [Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)
**Requires:** [Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Reduce attack surface by implementing the principle of least privilege.  UDP protocol is communication protocol used across the Internet for time-sensitive transmissions such as video streaming or DNS lookups.  If UDP open to the Internet (0.0.0.0/0) anyone can access your Virtual Machine.

**Resolution**<br/>
[Disable UDP](https://support.microsoft.com/en-us/topic/how-to-disable-inbound-udp-for-azure-services-a853b461-a8b7-2951-ab3a-c7b818ffd0b0)


## Enable Azure SQL Advanced Threat Detection
**Risk: Critical**<br/>

**Target:** 
[Azure SQL Database](https://docs.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview?view=azuresql)<br/>
[Azure SQL Managed instance](https://docs.microsoft.com/en-us/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview?view=azuresql)<br/>
[Azure SQL Server on Virtual Machine](https://docs.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-server-on-azure-vm-iaas-what-is-overview?view=azuresql)<br/>
[Azure Arc-enabled SQL Server](https://docs.microsoft.com/en-us/sql/sql-server/azure-arc/overview)<br/>

**Requires:** [Microsoft Defender for SQL](https://docs.microsoft.com/en-us/azure/security-center/defender-for-sql-introduction)<br/>

**Description**<br/>
Advanced Threat Protection is part of the Microsoft Defender for SQL offering, which is a unified package for advanced SQL security capabilities.<br/>

**Reason**<br/>
Advanced Threat Protection for Azure SQL Database detects anomalous activities indicating unusual and potentially harmful attempts to access or exploit databases. Advanced Threat Protection can identify Potential SQL injection, Access from unusual location or data center, Access from unfamiliar principal or potentially harmful application, and Brute force SQL credentials.

**Resolution:**<br/>
[Configure Advanced Threat Protection](https://docs.microsoft.com/en-us/azure/azure-sql/database/threat-detection-configure?view=azuresql)


## Enable Azure SQL Advanced Threat Detection alerts
**Risk: Critical**<br/>

**Target:** 
[Azure SQL Database](https://docs.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview?view=azuresql)<br/>
[Azure SQL Managed instance](https://docs.microsoft.com/en-us/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview?view=azuresql)<br/>
[Azure SQL Server on Virtual Machine](https://docs.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-server-on-azure-vm-iaas-what-is-overview?view=azuresql)<br/>
[Azure Arc-enabled SQL Server](https://docs.microsoft.com/en-us/sql/sql-server/azure-arc/overview)<br/>

**Requires:** [Microsoft Defender for SQL](https://docs.microsoft.com/en-us/azure/security-center/defender-for-sql-introduction)<br/>

**Description**<br/>
Enable Advanced Threat Protection service to email appropriate threat response team member(s) when abnormal activities are detected on Azure SQL database servers. <br/>

**Reason**<br/>
Advanced Threat Protection provides a new layer of security, which enables customers to detect and respond to potential threats as they occur by providing security alerts on anomalous activities. Users receive an alert upon suspicious database activities, potential vulnerabilities, and SQL injection attacks, as well as anomalous database access and queries patterns. 

**Remediation:**<br/>
[Configure email alerts](https://docs.microsoft.com/en-us/azure/azure-sql/database/threat-detection-configure?view=azuresql)

**Open Questions:** – none  


## Disable Password Authentication
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
SSH keys are the best way to secure your Linux virtual machines<br/>

**Reason**<br/>
SSH keys provide a level of authorization that can only be fulfilled by privileged users who have the private key associated with the public key created on these virtual machines. An attacker may be able to get access to the virtual machine’s public key, but without the private key will not be to gain access to the server.

**Remediation:**<br/>
[Create and use SSH keys for Linux VM](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/mac-create-ssh-keys)
[Create and use SSH keys for Windows VM](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/ssh-from-windows)
Remember store your keys in a vault 


## Enable VM Just In Time access control
**Risk: High**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Just-in-time (JIT) virtual machine (VM) access is used to lock down inbound traffic to your Azure VMs, reducing exposure to attacks while providing easy access to connect to VMs when needed.

**Resolution**<br/>
[Enable JIT](https://docs.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-usage?tabs=jit-config-asc%2Cjit-request-asc)


## Enable Network Security Groups on Virtual Machines
**Risk: High**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Always use NSG to secure your Virtual Machines

**Resolution**<br/>


## Assign Blob Container mandatory tags 
**Risk: High**<br/>

**Operates on:** [Azure Blob Container](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Disk Storage mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure Disk Storage](https://docs.microsoft.com/en-us/azure/virtual-machines/managed-disks-overview)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Storage Account mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure Storage Account](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-overview)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Resource Group mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure Resource Group](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/overview)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Security Center mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure Security Center](https://docs.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Network Interface mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure Network Interface](https://docs.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Network Security Group mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Virtual Network mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure Virtual Network](https://docs.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Virtual Machine mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign SQL Database mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure SQL Database](https://docs.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview)<br/>

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Databricks mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure Databricks](https://docs.microsoft.com/en-us/azure/databricks/scenarios/what-is-azure-databricks)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign SQL Server mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure SQL Server](https://docs.microsoft.com/en-us/azure/azure-sql/) <br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign Load Balancer mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure Load Balancer](https://docs.microsoft.com/en-us/azure/load-balancer/load-balancer-overview)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Assign MySQL Database mandatory tags
**Risk: High**<br/>

**Operates on:** [Azure Database for MySQL](https://docs.microsoft.com/en-us/azure/mysql/overview)<br/>
**Requires:** [Azure Tagging](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

**Description**
All cloud assets should be tagged with following mandatory tags. 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application 
Tag value: Rebellion

Tag name: Environment 
Tag value: Production | Staging | Test | Performance | Demo 
OR
Tag value: Production | Non Production::Staging | Non Production::Test | Non Production::Performance | Non Production::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.


## Enable Adaptive Application Controls
**Risk: High**

**Target:** [Azure Virtual Machines](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Adaptive Application Controls](https://docs.microsoft.com/en-us/azure/defender-for-cloud/adaptive-application-controls)

**Description**<br/>
Application control helps you deal with malicious and/or unauthorized software, by allowing only specific applications to run on your VMs and Computers.

**Resolution**<br/>
[Enable Adaptive Application Controls](https://docs.microsoft.com/en-us/azure/defender-for-cloud/adaptive-application-controls)


## Resolve App Service Health check issues  
**Risk: High**

**Target:** [App Service](https://docs.microsoft.com/en-us/azure/app-service/)<br/>
**Requires:** 
[Health check](https://docs.microsoft.com/en-us/azure/app-service/monitor-instances-health-check?tabs=dotnet#enable-health-check)
[Monitoring Best Practices](https://docs.microsoft.com/en-us/azure/architecture/framework/resiliency/monitor-best-practices)

**Description**<br/>
Identifies security issues

**Resolution**<br/>


## Enable 'boot' volume Disk Encryption
**Risk: High**

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Disk Encryption](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/disk-encryption-overview)

**Description**<br/>
Use disk encryption for Virtual Machine 'boot' volume

**Reason**
Disk Encryption helps protect and safeguard your data to meet your organizational security and compliance commitments.

**Resolution**<br/>
[Enable disk Encryption](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/disk-encryption-overview)


## Enable Redis Cache SSL
**Risk: High**

**Target:** [Azure Cache for Redis](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/)

**Description**<br/>
Always protect your in-transit data <br/>

**Reason**
Enforcing an SSL connection helps prevent unauthorized users from reading sensitive data that is intercepted as it travels through the network

**Resolution**<br/>
[Enable Azure Cache for Redis SSL](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-configure#advanced-settings)


## Enable Create, Delete Virtual Machine Activity Log Alert
**Risk: high**   

**Target:** [Azure alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

**Description**<br/>
Alerts proactively notify you when issues are found with your infrastructure or application using your monitoring data in Azure Monitor. 

**Resolution**<br/>
Enable alerts for Create, Update and Delete activities
[Enable Log Alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log)


## Enable Create, Update, Delete SQL Server Firewall Rule Activity Log Alert
**Risk: High**

**Target:** [Azure alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

**Description**<br/>
Alerts proactively notify you when issues are found with your infrastructure or application using your monitoring data in Azure Monitor. 

**Resolution**<br/>
[Enable Create, Update and Delete Log Alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log)


## Enable Create, Update, Delete PostgreSQL Database Activity Log Alert
**Risk: High**

**Target:** [Azure alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

**Description**<br/>
Alerts proactively notify you when issues are found with your infrastructure or application using your monitoring data in Azure Monitor. 

**Resolution**<br/>
[Enable Create, Update and Delete Log Alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log)


## Enable Create, Update, Delete MySQL Database Activity Log Alert
**Risk: High**

**Target:** [Azure alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

**Description**<br/>
Alerts proactively notify you when issues are found with your infrastructure or application using your monitoring data in Azure Monitor. 

**Resolution**<br/>
[Enable Create, Update and Delete Log Alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log)


## Enable Create, Update, Delete SQL Database Activity Log Alert
**Risk: High**

**Target:** [Azure alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

**Description**<br/>
Alerts proactively notify you when issues are found with your infrastructure or application using your monitoring data in Azure Monitor. 

**Resolution**<br/>
[Enable Create, Update and Delete Log Alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log)


## Enable Create, Update, Delete NSG Rule Activity Log Alert
**Risk: High**

**Target:** [Azure alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

**Description**<br/>
Alerts proactively notify you when issues are found with your infrastructure or application using your monitoring data in Azure Monitor. 

**Resolution**<br/>
[Enable Create, Update and Delete Log Alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log)


## Enable Update Security Policy Activity Log Alert
**Risk: High**

**Target:** [Azure alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

**Description**<br/>
Alerts proactively notify you when issues are found with your infrastructure or application using your monitoring data in Azure Monitor. 

**Resolution**<br/>
[Enable Update Log Alert](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log)


## Enable Update Key Vault Activity Log Alert
**Risk: High**

**Target:** [Azure alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

**Description**<br/>
Alerts proactively notify you when issues are found with your infrastructure or application using your monitoring data in Azure Monitor. 

**Resolution**<br/>
[Enable Update Log Alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log)


## Deny NSG public access to RDP port 3389
**Risk:** **Critical**

**Target:** [Network Security Group]
(https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as RDP to port 3389.

**Resolution**<br/>
[Block inbound port 3389](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

## Deny NSG public UDP access
**Risk: Crtical**<br/>

**Target:** [Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Do not allow inbound UDP access from the public internet

**Resolution**<br/>
[Update Security Rules](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview#security-rules)


## Disable Virtual Machine IP Forwarding
**Risk: High**<br/>

**Target:** [Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>

**Description**
Avoid IP forwarding on a Virtual Machine to avoid having the machine act as a router and send traffic addressed to other destinations. 

**Resolution**<br/>
[Disable IP forwarding](https://docs.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface#enable-or-disable-ip-forwarding)
