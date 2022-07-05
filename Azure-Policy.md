<details>
  <summary>Not implemented?</summary>

1. [**Deny public SQL database access**](#deny-public-sql-database-access)
1. [**Deny public MySQL database access**](#deny-public-mysql-database-access)
1. [**Deny public Oracle database access**]( #deny-public-oracle-database-access)
1. [**Enable Redis Cache SSL**](#enable-redis-cache-ssl)
1. [**Use CMK to Encrypt Database**](#use-cmk-to-encrypt-database)
1. [**Deny public UDP access**](#deny-public-udp-access)</details>
</details>

<details>
  <summary>Compute</summary>

1. [**Deny access to Virtual Machine Management Ports**](#deny-access-to-virtual-machine-management-ports)
1. [**Deny public access to FTP ports 20 and 21**](#deny-public-access-to-ftp-ports-20-and-21)
1. [**Deny public access to MySQL Server port 3306**](#deny-public-access-to-mysql-server-port-3306)
1. [**Deny public access to Oracle port 1521**](#deny-public-access-to-oracle-port-1521)
1. [**Deny public access to PostgreSQL Server port 5432**](#deny-public-access-to-postgresql-server-port-5432)
1. [**Deny public access to RDP port 3389**](#deny-public-access-to-rdp-port-3389)
1. [**Deny public access to RPC port 135**](#deny-public-access-to-rpc-port-135)
1. [**Deny public access to SQL Server port 1433**](#deny-public-access-to-sql-server-port-1433)
1. [**Deny public access to SSH port 22**](#deny-public-access-to-ssh-port-22)
1. [**Deny public UDP access**](#deny-public-udp-access)
1. [**Disable App Service Remote Debugging**](#disable-app-service-remote-debugging)
1. [**Disable Batch diagnostic logs**](#disable-batch-diagnostic-logs)
1. [**Disable IP Forwarding**](#disable-ip-forwarding)
1. [**Disable Password Authentication**](#disable-password-authentication)
1. [**Enable Adaptive Application Controls**](#enable-adaptive-application-controls)
1. [**Enable JIT Network Access Control**](#enable-jit-network-access-control)
1. [**Enable Network Security Groups on Virtual Machines**](#enable-network-security-groups-on-virtual-machines)
1. [**Resolve App Service Health check issues**](#resolve-app-service-health-check-issues)
1. [**Harden Network Security Group rules of publicly accessible Virtual Machines**](#harden-network-security-group-rules-of-publicly-accessible-virtual-machines)
</details>
<details>
  <summary>Databases</summary>

1. [**Enable SQL Advanced Threat Detection**](#enable-azure-sql-advanced-threat-detection)
1. [**Enable SQL Advanced Threat Detection alerts**](#enable-azure-sql-advanced-threat-detection-alerts)
1. [**Enable SQL Server Auditing**](#enable-sql-server-auditing)
1.[**Provision SQL Server Active Directory Administrator**]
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
  <summary>Integration</summary>

1. [**Disable Logic App diagnostic logs**](#disable-logic-app-diagnostic-logs)
1. [**Disable Service Bus diagnostic logs**](#disable-service-bus-diagnostic-logs)
</details>

<details>
  <summary>Network</summary>

1. [**Unused Subnet**](#unused-subnet)
</details>

<details>
  <summary>Security</summary>

1. [**Deny administrator full access to Key Vault**](#deny-administrator-full-access-to-key-vault)
1. [**Disable Key Vault diagnostic logs**](#disable-key-vault-diagnostic-logs)
</details>

<details>
  <summary>Storage</summary>

1. [**Encrypt 'boot' Disk**](#encrypt-boot-disk)
1. [**Deny public access to Blob Container**](#deny-public-access-to-blob-container)
</details>

<details>
  <summary>Tagging</summary>

1. [**Assign Blob Container mandatory tags**](#assign-mandatory-tags)
1. [**Assign Databricks mandatory tags**](#assign-mandatory-tags)
1. [**Assign Disk Storage mandatory tags**](#assign-mandatory-tags)
1. [**Assign Load Balancer mandatory tags**](#assign-mandatory-tags)
1. [**Assign MySQL Server mandatory tags**](#assign-mandatory-tags)
1. [**Assign Network Interface mandatory tags**](#assign-mandatory-tags)
1. [**Assign Network Security Group mandatory tags**](#assign-mandatory-tags)
1. [**Assign Resource Group mandatory tags**](#assign-mandatory-tags)
1. [**Assign Security Center mandatory tags**](#assign-mandatory-tags)
1. [**Assign Resource Group mandatory tags**](#assign-mandatory-tags)
1. [**Assign Security Center mandatory tags**](#assign-mandatory-tags)
1. [**Assign SQL Database mandatory tags**](#assign-mandatory-tags)
1. [**Assign SQL Server mandatory tags**](#assign-mandatory-tags)
1. [**Assign Storage Account mandatory tags**](#assign-mandatory-tags)
1. [**Assign Virtual Machine mandatory tags**](#assign-mandatory-tags)
1. [**Assign Virtual Network mandatory tags**](#assign-mandatory-tags)
</details>


## Deny public access to FTP ports 20 and 21
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 20 and 21 to trusted IP addresses
only.  


**Remediation:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public access to SSH port 22
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 22 to trusted IP addresses only.  

**Resolution:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)



## Deny public access to RPC port 135
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 135 to trusted IP addresses only.  

**Remediation:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

**Open Questions** – is this any VM or only VM hosting RPC?<br/>


## Deny public access to SQL Server port 1433
**Risk: Critical**<br/> 

**Description:**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1433 to trusted IP addresses only.  

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Resolution:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public access to Oracle port 1521
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1521 to trusted IP addresses only.  <br/>

**Resolution:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public access to MySQL Server port 3306
**Risk:   Critical** <br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description:**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 3306 to trusted IP addresses only.   <br/>

**Remediation:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public access to RDP port 3389
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 3389 to trusted IP addresses only.  <br/>

**Remediation:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)


## Deny public access to PostgreSQL Server port 5432
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 5432 to trusted IP addresses only.  <br/>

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

**Remediation:**<br/>
[Configure email alerts](https://docs.microsoft.com/en-us/azure/azure-sql/database/threat-detection-configure?view=azuresql)

**Open Questions:** – none  


## Disable Password Authentication
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
SSH keys are the best way to secure your Linux virtual machines<br/>

**Remediation:**<br/>
[Create and use SSH keys for Linux VM](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/mac-create-ssh-keys)
[Create and use SSH keys for Windows VM](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/ssh-from-windows)
Remember store your keys in a vault 


## Enable JIT Network access Control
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


## Encrypt 'boot' Disk
**Risk: High**

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Disk Encryption](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/disk-encryption-overview)

**Description**<br/>
Use disk encryption for Virtual Machine 'boot' volume

**Resolution**<br/>
[Enable disk Encryption](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/disk-encryption-overview)


## Enable Redis Cache SSL
**Risk: High**

**Target:** [Azure Cache for Redis](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/)

**Description**<br/>
Always protect your in-transit data <br/>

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


## Disable IP Forwarding
**Risk: High**<br/>

**Target:** [Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>

**Description**
Avoid IP forwarding on a Virtual Machine to avoid having the machine act as a router and send traffic addressed to other destinations. 

**Resolution**<br/>
[Disable IP forwarding](https://docs.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface#enable-or-disable-ip-forwarding)


## Disable App Service Remote Debugging
**Risk:** Medium<br/>

**Target:** [App Service](https://docs.microsoft.com/en-us/azure/app-service/)<br/>
**Requires:** [Remote Debugging](https://docs.microsoft.com/en-us/visualstudio/debugger/remote-debugging?view=vs-2019)

**Description**
Prevent unauthorized access by disabling Remote Debugging when not needed.  Azure will automatically disable after 48 hours.

**Resolution**<br/>
[disable Remote Debugging](https://docs.microsoft.com/en-us/visualstudio/azure/vs-azure-tools-debug-cloud-services-virtual-machines?view=vs-2022)


## Use CMK to Encrypt Database
**Risk: High**<br/>

**Target:** [Azure Databases](https://docs.microsoft.com/en-us/azure/?product=databases)<br/>
**Requires:** [Customer Managed Keys](https://docs.microsoft.com/en-us/azure/storage/common/customer-managed-keys-configure-key-vault?tabs=portal)

**Description**
Azure Storage encrypts all data in a storage account at rest. By default, data is encrypted with Microsoft-managed keys. For additional control over encryption keys, you can manage your own keys. 

**Resolution**<br/>
[Configure Customer Managed Keys](https://docs.microsoft.com/en-us/azure/storage/common/customer-managed-keys-configure-key-vault?tabs=portal)


## Assign Mandatory Tags
**Risk: High**<br/>

**Requires:** [AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags: 
* Application
* Environment
* Role
* Stack 

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application <br/>
Tag value: Rebellion

Tag name: Environment <br/>
Tag value: Production | Staging | Test | Performance | Demo <br/>
OR <br/>
Tag value: Prod | NonProd::Staging | NonProd::Test | NonProd::Performance | NonProd::Demo

Tag name: Role 
Tag value: Web Server

Tag name: Stack 
Tag value: Apache Httpd

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.  If you add more tags we recommend you create a custom Tagging Policy to maintain compliance.

## Deny access to Virtual Machine Management Ports
**Risk: Critical**<br/>

**Target:** [Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Virtual Machine inventory](https://docs.microsoft.com/en-us/azure/automation/change-tracking/manage-inventory-vms)<br/>

**Description**<br/>
Management ports usually consist of the ports that you have used to connect to your Azure virtual machines i.e. Remote Desktop Protocol (RDP) and the Secure Shell (SSH) protocol. These protocols enable admins to manage VMs from remote locations and are common management ports

**Remediation:**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

## Harden Network Security Group rules of publicly accessible Virtual Machines
**Risk: Critical**<br/>

**Target:** [Network Security](https://docs.microsoft.com/en-us/azure/security/fundamentals/network-overview)<br/>
**Requires:** [Virtual Machine inventory](https://docs.microsoft.com/en-us/azure/automation/change-tracking/manage-inventory-vms)<br/>

**Description**<br/>
Adaptive network hardening is an agentless feature of Microsoft Defender for Cloud - this does not require any installation on your machines to benefit from this network hardening tool

**Remediation:**<br/>
[Setup Network Hardening](https://docs.microsoft.com/en-us/azure/defender-for-cloud/adaptive-network-hardening)

## Enable SQL Server Auditing
**Risk:** High<br/>

**Target:**<br/>
[Azure SQL Server on Virtual Machine](https://docs.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-server-on-azure-vm-iaas-what-is-overview?view=azuresql)<br/>

**Description**<br/>
Enable SQL Server auditing to retain, report, and analyze database activity.<br/>

**Resolution:**<br/>
[Enable Auditing](https://docs.microsoft.com/en-us/azure/azure-sql/database/auditing-overview?view=azuresql#setup-auditing)

## Deny public access to Blob Container
**Risk: Critical**<br/>

**Target:**<br/>
[Blob Container](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)<br/>

**Description**<br/>
Protect your data by making Blob Container private

**Resolution:**<br/>
[Make your Container private](https://docs.microsoft.com/en-us/azure/storage/blobs/anonymous-read-access-prevent)

## Unused Subnet
**Risk:** medium<br/>

**Target:**<br/>
[Virtual Network](https://docs.microsoft.com/en-us/azure/virtual-network/network-overview)<br/>

**Description**<br/>
Unused subnets should be deleted to prevent reuse, misuse and potential security risks.

**Resolution:**<br/>
Use the resourceID to find the subnet in the Azure console and delete it

## Deny administrator full access to Key Vault
**Risk:** high<br/>

**Target:**<br/>
[Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/general/overview)<br/>

**Description**<br/>
The identified policy principle has very permissive access to Key Permissions, Secret Permissions and Certificate Permissions.  Follow the principle of least privilege and restrict access to only the resources and activities needed.

**Resolution:**<br/>
[Restrict Vault Privilege](https://docs.microsoft.com/en-us/azure/key-vault/general/rbac-guide?tabs=azure-cli)

## Disable Batch diagnostic logs
**Risk:** medium<br/>

**Target:**<br/>
[Batch](https://docs.microsoft.com/en-us/azure/batch/batch-technical-overview)<br/>

**Description**<br/>
Diagnostic logs provide valuable operational information but are overly descriptive.  Limit the time you enable to diagnostics to specific triage events.

**Resolution:**<br/>
[Enable diagnostic logging](https://docs.microsoft.com/en-us/azure/batch/batch-diagnostics)

## Disable Key Vault diagnostic logs
**Risk:** medium<br/>

**Target:**<br/>
[Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/general/overview)<br/>

**Description**<br/>
Diagnostic logs provide valuable operational information but are overly descriptive.  Limit the time you enable to diagnostics to specific triage events.

**Resolution:**<br/>
[Enable diagnostic logging](https://docs.microsoft.com/en-us/azure/key-vault/general/howto-logging)

## Disable Logic App diagnostic logs
**Risk:** medium<br/>

**Target:**<br/>
[Logic App](https://docs.microsoft.com/en-us/azure/logic-apps/logic-apps-overview)<br/>

**Description**<br/>
Diagnostic logs provide valuable operational information but are overly descriptive.  Limit the time you enable to diagnostics to specific triage events.

**Resolution:**<br/>
[Enable diagnostic logging](https://docs.microsoft.com/en-us/azure/key-vault/general/howto-logging?tabs=azure-cli)

## Disable Service Bus diagnostic logs
**Risk:** medium<br/>

**Target:**<br/>
[Service Bus](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview)<br/>

**Description**<br/>
Diagnostic logs provide valuable operational information but are overly descriptive.  Limit the time you enable to diagnostics to specific triage events.

**Resolution:**<br/>
[Enable diagnostic logging](https://docs.microsoft.com/en-us/azure/service-bus-messaging/monitor-service-bus-reference)

