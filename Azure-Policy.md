<!--- comment out
<details>
  <summary>Not implemented?</summary>

1. [**Use CMK to Encrypt Database**](#use-cmk-to-encrypt-database)
</details>
--->

<details>
  <summary>Compute</summary>

1. [**Deny access to Virtual Machine Management Ports**](#deny-access-to-virtual-machine-management-ports)
1. [**Deny Public Access to FTP Ports 20 and 21**](#deny-public-access-to-ftp-ports-20-and-21)
1. [**Deny Public Access to MySQL Server Port 3306**](#deny-public-access-to-mysql-server-port-3306)
1. [**Deny Public Access to Oracle Port 1521**](#deny-public-access-to-oracle-port-1521)
1. [**Deny Public Access to PostgreSQL Server Port 5432**](#deny-public-access-to-postgresql-server-port-5432)
1. [**Deny Public Access to RDP Port 3389**](#deny-public-access-to-rdp-port-3389)
1. [**Deny Public Access to RPC Port 135**](#deny-public-access-to-rpc-port-135)
1. [**Deny Public Access to SQL Server Port 1433**](#deny-public-access-to-sql-server-port-1433)
1. [**Deny public access to SQL Server port 1434**](#deny-public-access-to-sql-server-port-1434)
1. [**Deny Public Access to SSH Port 22**](#deny-public-access-to-ssh-port-22)
1. [**Deny Public Access to UDP**](#deny-public-udp-access)
1. [**Disable Remote Debugging on Application Service **](#disable-remote-debugging-on-application-service)
1. [**Disable Batch diagnostic logs**](#disable-batch-diagnostic-logs)
1. [**Disable IP Forwarding**](#disable-ip-forwarding)
1. [**Disable Password Authentication**](#disable-password-authentication)
1. [**Enable Adaptive Application Controls**](#enable-adaptive-application-controls)
1. [**Enable Azure Defender for App Service**](#enable-azure-defender-for-app-service)
1. [**Enable Azure Defender for Virtual Machine**](#enable-azure-defender-for-virtual-machines)
1. [**Enable JIT Network Access Control**](#enable-jit-network-access-control)
1. [**Enable Network Security Groups on Virtual Machines**](#enable-network-security-groups-on-virtual-machines)
1. [**Harden Network Security Group rules of publicly accessible Virtual Machines**](#harden-network-security-group-rules-of-publicly-accessible-virtual-machines)
1. [**Resolve App Service Health check issues**](#resolve-app-service-health-check-issues)

</details>

<details>
  <summary>Databases</summary>

1. [**Configure SQL Audit Action Groups**](#configure-sql-audit-action-groups)
1. [**Deny Public Access to SQL Database**](#deny-public-access-to-sql-database)
1. [**Enable In-Transit Encryption for PostgreSQL Server**](#enable-in-transit-encryption-for-postgresql-server)
1. [**Enable In-Transit Encryption for Redis Cache Server**](#enable-in-transit-encryption-for-redis-cache-server)
1. [**Enable Azure Defender for SQL Database**](#enable-azure-defender-for-sql-database)
1. [**Enable Azure Defender Alerts for SQL**](#enable-azure-defender-alerts-for-sql)
1. [**Enable SQL Server Auditing**](#enable-sql-server-auditing)
1. [**Encrypt Unattached Disk Volumes**](#encrypt-unattached-disk-volumes)
1. [**Provision Active Directory Administrator for SQL Servers**](#provision-active-directory-administrator-for-sql-servers)

</details>

<details>
  <summary>DevOps</summary>

1. [**Create Policy Assignment Log Alert**](#enable-log-alert)
1. [**Enable log Alert for Create/Update MySQL DB**](#enable-log-alert)
1. [**Enable log Alert for PostgreSQL DB**](#enable-log-alert)
1. [**Enable log Alert for Create/Update Network Security Group**](#enable-log-alert)
1. [**Enable Create or Delete SQL Database Log Alert**](#enable-log-alert)
1. [**Enable log Alert for Create/Update Security Solution**](#enable-log-alert)
1. [**Enable log Alert for Create/Update Storage Account**](#enable-log-alert)
1. [**Enable Create or Update Virtual Machine Log Alert**](#enable-log-alert)
1. [**Enable log Alert for Create/Update Delete SQL Server Firewall Rule**](#enable-log-alert)
1. [**Enable log Alert for Deallocate VM**](#enable-log-alert)
1. [**Enable Log Alert for Delete Key Vault Events**](#enable-log-alert)
1. [**Enable Delete Load Balancer Log Alert**](#enable-log-alert)
1. [**Enable log Alert for Delete MySQL DB**](#enable-log-alert)
1. [**Enable log Alert for Network Security Group**](#enable-log-alert)
1. [**Enable log Alert for Account Delete Network Security Group Rule**](#enable-log-alert)
1. [**Enable log Alert for Delete Policy Assignment**](#enable-log-alert)
1. [**Enable Delete PostgreSQL Database Log Alert**](#enable-log-alert)
1. [**Enable Delete Security Group Rule Log Alert**](#enable-log-alert)
1. [**Enable Delete Security Solution Log Alert**](#enable-log-alert)
1. [**Enable log Alert for Delete SQL DB**](#enable-log-alert)
1. [**Enable log Alert for Delete Storage Account**](#enable-log-alert)
1. [**Enable log Alert for Delete VM**](#enable-log-alert)
1. [**Enable Power Off Virtual Machine Log Alert**](#enable-log-alert)
1. [**Enable Network Security Group Rule Log Alert**](#enable-log-alert)
1. [**Enable log Alert for Rename SQL DB**](#enable-log-alert)
1. [**Enable log Alert for Update Key Vault Activity**](#enable-log-alert)
1. [**Enable log Alert for Update Security Policy**](#enable-log-alert)
</details>

<details>
  <summary>Integration</summary>

1. [**Disable Logic App diagnostic logs**](#disable-logic-app-diagnostic-logs)
1. [**Disable Service Bus diagnostic logs**](#disable-service-bus-diagnostic-logs)
</details>

<details>
  <summary>Network</summary>

1. [**Assign Network Security Group to Subnet**](#assign-network-security-group-to-subnet)
1. [**Unused Subnet**](#unused-subnet)
</details>

<details>
  <summary>Security</summary>

1. [**Deny administrator full access to Key Vault**](#deny-administrator-full-access-to-key-vault)
1. [**Disable Key Vault diagnostic logs**](#disable-key-vault-diagnostic-logs)
1. [**Enable Client Certificate for Web Applications**](#Enable-client-certificate-for-web-applications)
1. [**Enable Incoming client certificates for function app**](#enable-incoming-client-certificates-for-function-app)
1. [**Enable keyvault delete protection**](#Enable-keyvault-delete-protection)
1. [**Deny Default Network Access Rule for Storage Accounts**](#Deny-Default-Network-Access-Rule-for-Storage-Accounts)
1. [**Enable latest TLS version**](#Enable-latest-TLS-version)
1. [**Deny administrator full access to Key Vault**](#deny-administrator-full-access-to-key-vault)
1. [**Enable soft delete for Blob Storage**](#Enable-soft-delete-for-Blob-Storage)
1. [**Enforce Network Security Group Flow Log retention for more than 90 days**](#Enforce-Network-Security-Group-Flow-Log-retention-for-more-than-90-days)
1. [**Configure Mandatory Categories in Diagnostics Setting**](#configure-mandatory-categories-in-diagnostics-setting)
1. [**Enable Active Directory on AppServices**](#Enable-Active-Directory-on-AppServices)
1. [**Redirect All Traffic from HTTP to HTTPS**](#Redirect-all-traffic-from-HTTP-to-HTTPS)
1. [**Ensure that Vulnerability Assessment (VA) setting Send scan reports to is configured for a SQL server**](#Ensure-that-Vulnerability-Assessment-setting-Send-scan-reports-to-is-configured-for-a-SQL-server)
1. [**Enable the Vulnerability Assessment 'Periodic Recurring Scans'**](#Enable-the-Vulnerability-Assessment-Periodic-Recurring-Scans)
1. [**Enable Vulnerability Assessment (VA) Setting 'Also Send Email Notifications to Admins and Subscription Owners'**](#Enable-vulnerability-assessment-setting-also-send-email-notifications-to-admins-and-subscription-owners)
1. [**Set Expiration Date for Role-based Access Control for Keys in Key Vaults**](#Set-expiration-date-for-Role-based-access-control-for-keys-in-key-vaults)
1. [**Set Expiration date for Role-based access control for secrets in key vaults**](#Set-expiration-date-for-Role-based-access-control-for-secrets-in-key-vaults)
1. [**Set Retention Duration to 'Greater than 90 days' for SQL Server**](#Set-Retention-duration-to-greater-than-90-days-for-SQL-Server)
1. [**Define authorised IP ranges for AKS API server**](#Define-authorised-IP-ranges-for-AKS-API-server)
1. [**Enable azure AKS cluster monitoring**](#Enable-azure-AKS-cluster-monitoring)
</details>

<details>
  <summary>Storage</summary>

1. [**Enable Azure Defender for Storage Account**](#enable-azure-defender-for-storage-account)
1. [**Enable Secure Transfer to Storage Accounts**](#enable-secure-transfer-to-storage-accounts)
1. [**Enable Encryption for Application Tier Disk Volumes**](#enable-encryption-for-application-tier-disk-volumes)
1. [**Encrypt Boot Disk**](#encrypt-boot-disk)
1. [**Encrypt Unattached Disk**](#encrypt-unattached-disk)
1. [**Deny public access to Blob Container**](#deny-public-access-to-blob-container)
</details>

<details>
  <summary>Tagging</summary>

1. [**Assign Mandatory Tags to Blob Container**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Databricks**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Disk**](#assign-mandatory-tags)
1. [**Assign Load Balancer mandatory tags**](#assign-mandatory-tags)
1. [**Assign Mandatory tags to MySQL Server**](#assign-mandatory-tags)
1. [**Assign Network Interface mandatory tags**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to the Network Security Group**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Resource Group**](#assign-mandatory-tags)
1. [**Assign Security Center mandatory tags**](#assign-mandatory-tags)
1. [**Assign Resource Group mandatory tags**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Security Center**](#assign-mandatory-tags)
1. [**Assign SQL Database mandatory tags**](#assign-mandatory-tags)
1. [**Assign SQL Server mandatory tags**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Storage Account**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags to Virtual Machine**](#assign-mandatory-tags)
1. [**Assign Mandatory Tags Virtual Network**](#assign-mandatory-tags)
</details>

<!--- policy --->

## Deny Public Access to FTP Ports 20 and 21
**Risk: Critical**<br/>

**Target**<br/> 
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>

**Requires**<br/>
[Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 20 and 21 to trusted IP addresses
only.  

**Remediation**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

<!--- policy --->

## Deny Public Access to SSH Port 22
**Risk: Critical**<br/>

**Target**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires**<br/>
[Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 22 to trusted IP addresses only.  

**Resolution**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

<!--- policy --->

## Deny Public Access to RPC Port 135
**Risk: Critical**<br/>

**Target**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires**<br/>[Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 135 to trusted IP addresses only.  

**Remediation**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

<!--- policy --->

## Deny Public Access to SQL Server Port 1433
**Risk: Critical**<br/> 

**Target:**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>

**Requires:**<br/>[Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1433 to trusted IP addresses only.  

**Resolution**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

<!--- policy --->

## Deny public access to SQL Server port 1434
**Risk: Critical**<br/> 

**Target:**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>

**Requires:**<br/>[Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1434 to trusted IP addresses only.  

**Resolution**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

<!--- policy --->

## Deny Public Access to Oracle Port 1521
**Risk: Critical**<br/>

**Target**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>

**Requires**<br/>
[Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP port 1521 to trusted IP addresses only.  

**Resolution**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

<!--- policy --->

## Deny Public Access to MySQL Server Port 3306
**Risk: Critical** <br/>

**Target:**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires:**<br/>
[Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 3306 to trusted IP addresses only.   <br/>

**Remediation**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

<!--- policy --->

## Deny Public Access to RDP Port 3389
**Risk: Critical**<br/>

**Target**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires:**<br/>
[Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 3389 to trusted IP addresses only.  

**Remediation**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

<!--- policy --->

## Deny Public Access to PostgreSQL Server Port 5432
**Risk: Critical**<br/>

**Target**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires:**<br/>
[Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Restrict Azure Network Security Groups (NSGs) inbound access via TCP ports 5432 to trusted IP addresses only.  

**Remediation**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

<!--- policy --->

## Deny Public Access to SQL database
**Risk: Critical**<br/>

**Target**<br/>
[SQL database](https://azure.microsoft.com/en-us/products/azure-sql/database/)

**Requires:**<br/>
[Firewall](https://docs.microsoft.com/en-us/azure/firewall/overview)

**Description**<br/>
Restrict associated Firewalls to IP addresses from specific, authorized networks.  Reduce your attack surface by implementing the principle of least privilege.  By default, a Microsoft SQL server firewall contains a StartIP of 0.0.0.0 and an EndIP of 0.0.0.0, allowing access to all Microsoft Azure services.  Custom rules can be set up with StartIP of 0.0.0.0 and EndIP of 255.255.255.255 to allow access from any IP address over the Internet. If your Firewall is open to the Internet (0.0.0.0/0) anyone can access your SQL Database.<br/>

**Remediation**<br/>
[Update Firewall Rules](https://docs.microsoft.com/en-us/azure/azure-sql/database/firewall-create-server-level-portal-quickstart?view=azuresql)

<!--- policy --->

## Deny public MySQL database access
**Risk: Critical**<br/>

**Target**<br/>
[MySQL database](https://docs.microsoft.com/en-us/azure/mysql/concepts-security)

**Requires:**<br/>[Firewall](https://docs.microsoft.com/en-us/azure/firewall/overview)

**Description**<br/>
Restrict associated Firewalls to IP addresses from specific, authorized networks.  Reduce your attack surface by implementing the principle of least privilege.  By default, a Microsoft SQL server firewall contains a StartIP of 0.0.0.0 and an EndIP of 0.0.0.0, allowing access to all Microsoft Azure services.  Custom rules can be set up with StartIP of 0.0.0.0 and EndIP of 255.255.255.255 to allow access from any IP address over the Internet. If your Firewall is open to the Internet (0.0.0.0/0) anyone can access your SQL Database.<br/>

**Remediation**<br/>
[Update Firewall Rules](https://docs.microsoft.com/en-us/azure/azure-sql/database/firewall-create-server-level-portal-quickstart?view=azuresql)

<!--- policy --->

## Deny public Oracle database access
**Risk: Critical**<br/>

**Target**<br/>
[Oracle database](https://docs.microsoft.com/en-us/azure/virtual-machines/workloads/oracle/oracle-overview)

**Requires**<br/>
[Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)<br/>
[Virtual machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>

**Description**<br/>

**Remediation**<br/>
[Update network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

<!--- policy --->

## Enable Azure Defender for App Service
**Risk: Critical**<br/>

**Target:**<br/>
[Azure Defender](https://docs.microsoft.com/en-us/azure/defender-for-cloud/defender-for-app-service-introduction)

**Description**<br/>

**Resolution**<br/>
[Enable Defender for App Service](https://docs.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)

<!--- policy --->

## Enable Azure Defender for Storage Account
**Risk: Critical**<br/>

**Target:**<br/>
[Azure Defender](https://docs.microsoft.com/en-us/azure/defender-for-cloud/defender-for-storage-introduction)

**Description**<br/>

**Resolution**<br/>
[Enable Defender for Storage Account](https://docs.microsoft.com/en-us/azure/storage/common/azure-defender-storage-configure?toc=%2Fazure%2Fdefender-for-cloud%2Ftoc.json&tabs=azure-security-center#set-up-microsoft-defender-for-cloud)

<!--- policy --->

## Enable Azure Defender for SQL Database
**Risk: Critical**<br/>

**Target:**<br/>
[Azure Defender](https://docs.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)

**Description**<br/>

**Resolution**<br/>
[Enable Defender for App Service](https://docs.microsoft.com/en-us/azure/defender-for-cloud/enable-enhanced-security)

<!--- policy --->

## Enable Azure Defender Alerts for SQL
**Risk: Critical**<br/>

[Azure Defender](https://docs.microsoft.com/en-us/azure/defender-for-cloud/defender-for-sql-introduction)

**Description**<br/>

**Resolution**<br/>
[Enable Defender Alerts for SQL Database](https://docs.microsoft.com/en-us/azure/defender-for-cloud/alerts-reference#alerts-sql-db-and-warehouse)

<!--- policy --->

## Enable Azure Defender for Virtual Machine
**Risk:** high<br/>

**Target:**<br/>
[Azure Defender](https://docs.microsoft.com/en-us/azure/defender-for-cloud/defender-for-servers-introduction)

**Description**<br/>

**Resolution**<br/>
[Enable Defender for Servers](https://docs.microsoft.com/en-us/azure/defender-for-cloud/enable-enhanced-security#enable-enhanced-security-features-from-the-azure-portal)

<!--- policy --->

## Disable Password Authentication
**Risk: Critical**<br/>

**Target**<br/>[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires:** [Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
SSH keys are the best way to secure your Linux virtual machines<br/>

**Remediation**<br/>
[Create and use SSH keys for Linux VM](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/mac-create-ssh-keys)<br/>
[Create and use SSH keys for Windows VM](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/ssh-from-windows)<br/>
Remember to store your keys in a vault 

<!--- policy --->

## Enable JIT Network access Control
**Risk: High**<br/>

**Target**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires**<br/>
[Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Just-in-time (JIT) virtual machine (VM) access is used to lock down inbound traffic to your Azure VMs, reducing exposure to attacks while providing easy access to connect to VMs when needed.

**Resolution**<br/>
[Enable JIT](https://docs.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-usage?tabs=jit-config-asc%2Cjit-request-asc)

<!--- policy --->

## Enable Network Security Groups on Virtual Machines
**Risk: High**<br/>

**Target**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires:**<br/>
[Azure Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Always use NSG to secure your Virtual Machines

**Resolution**<br/>

<!--- policy --->

## Enable Adaptive Application Controls
**Risk: High**

**Target**<br/>
[Azure Virtual Machines](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires**<br/>
[Adaptive Application Controls](https://docs.microsoft.com/en-us/azure/defender-for-cloud/adaptive-application-controls)

**Description**<br/>
Application control helps you deal with malicious and/or unauthorized software, by allowing only specific applications to run on your VMs and Computers.

**Resolution**<br/>
[Enable Adaptive Application Controls](https://docs.microsoft.com/en-us/azure/defender-for-cloud/adaptive-application-controls)

<!--- policy --->

## Resolve App Service Health check issues  
**Risk: High**

**Target:**<br/>
[App Service](https://docs.microsoft.com/en-us/azure/app-service/)

**Requires:**<br/>
[Health check](https://docs.microsoft.com/en-us/azure/app-service/monitor-instances-health-check?tabs=dotnet#enable-health-check)<br/>
[Monitoring Best Practices](https://docs.microsoft.com/en-us/azure/architecture/framework/resiliency/monitor-best-practices)

**Description**<br/>
Identifies security issues

**Resolution**<br/>

<!--- policy --->

## Encrypt Boot Disk
**Risk: High**

**Target:**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires:**<br/>
[Azure Disk Encryption](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/disk-encryption-overview)

**Description**<br/>
Use disk encryption for Virtual Machine boot volume

**Resolution**<br/>
[Enable disk Encryption](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/disk-encryption-overview)

<!--- policy --->

## Deny NSG public access to RDP port 3389
**Risk:** **Critical**

**Target:**<br/>
[Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Block public access to ports to prevent network attacks and abuse associated with common ports related to particular application and service protocols, such as RDP to port 3389.

**Resolution**<br/>
[Block inbound port 3389](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

<!--- policy --->

## Deny Public Access to UDP
**Risk: Critical**<br/>

**Target:**<br/>
[Network Security Group](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

**Description**<br/>
Do not allow inbound UDP access from the public internet

**Resolution**<br/>
[Update Security Rules](https://docs.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview#security-rules)

<!--- policy --->

## Disable IP Forwarding
**Risk: High**<br/>

**Target**<br/>
[Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Description**<br/>
Avoid IP forwarding on a Virtual Machine to avoid having the machine act as a router and send traffic addressed to other destinations. 

**Resolution**<br/>
[Disable IP forwarding](https://docs.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface#enable-or-disable-ip-forwarding)

<!--- policy --->

## Disable Remote Debugging on Application Service 
**Risk:** Medium<br/>

**Target**<br/>
[App Service](https://docs.microsoft.com/en-us/azure/app-service/)

**Requires:**<br/>
[Remote Debugging](https://docs.microsoft.com/en-us/visualstudio/debugger/remote-debugging?view=vs-2019)

**Description**<br/>
Prevent unauthorized access by disabling Remote Debugging when not needed.  Azure will automatically disable after 48 hours.

**Resolution**<br/>
[disable Remote Debugging](https://docs.microsoft.com/en-us/visualstudio/azure/vs-azure-tools-debug-cloud-services-virtual-machines?view=vs-2022)

<!--- policy --->

## Use CMK to Encrypt Database
**Risk: High**<br/>

**Target**<br/>
[Azure Databases](https://docs.microsoft.com/en-us/azure/?product=databases)

**Requires:**<br/>
[Customer Managed Keys](https://docs.microsoft.com/en-us/azure/storage/common/customer-managed-keys-configure-key-vault?tabs=portal)

**Description**<br/>
Azure Storage encrypts all data in a storage account at rest. By default, data is encrypted with Microsoft-managed keys. For additional control over encryption keys, you can manage your own keys. 

**Resolution**<br/>
[Configure Customer Managed Keys](https://docs.microsoft.com/en-us/azure/storage/common/customer-managed-keys-configure-key-vault?tabs=portal)

<!--- policy --->

## Assign Mandatory Tags
**Risk: High**<br/>

**Requires**<br/>
[AWS Tagging](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html)

**Description**
All cloud assets should be tagged with following mandatory tags: 
* Application
* Environment

Assets without these mandatory tags will be marked as non-complaint. Below are tagging examples.

Tag name: Application <br/>
Tag value: Rebellion

Tag name: Environment <br/>
Tag value: Production | Staging | Test | Performance | Demo <br/>
OR <br/>
Tag value: Prod | NonProd::Staging | NonProd::Test | NonProd::Performance | NonProd::Demo

**Resolution**<br/>
Your organization should implement standard tagging practices.  Each asset should at least have these 4 mandatory tags, you can have additional tags as well.  Define your tagging standard and implement on all assets.  If you add more tags we recommend you create a custom Tagging Policy to maintain compliance.

<!--- policy --->

## Deny access to Virtual Machine Management Ports
**Risk: Critical**<br/>

**Target**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires:**<br/>
[Virtual Machine inventory](https://docs.microsoft.com/en-us/azure/automation/change-tracking/manage-inventory-vms)

**Description**<br/>
Management ports usually consist of the ports that you have used to connect to your Azure virtual machines i.e. Remote Desktop Protocol (RDP) and the Secure Shell (SSH) protocol. These protocols enable admins to manage VMs from remote locations and are common management ports

**Remediation**<br/>
[Restrict NSG **Source** setting](https://docs.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

<!--- policy --->

## Harden Network Security Group rules of publicly accessible Virtual Machines
**Risk: Critical**<br/>

**Target**<br/>
[Network Security](https://docs.microsoft.com/en-us/azure/security/fundamentals/network-overview)

**Requires** [Virtual Machine inventory](https://docs.microsoft.com/en-us/azure/automation/change-tracking/manage-inventory-vms)<br/>

**Description**<br/>
Adaptive network hardening is an agentless feature of Microsoft Defender for Cloud - this does not require any installation on your machines to benefit from this network hardening tool

**Remediation**<br/>
[Setup Network Hardening](https://docs.microsoft.com/en-us/azure/defender-for-cloud/adaptive-network-hardening)

<!--- policy --->

## Enable SQL Server Auditing
**Risk:** High<br/>

**Target**<br/>
[Azure SQL Server on Virtual Machine](https://docs.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-server-on-azure-vm-iaas-what-is-overview?view=azuresql)<br/>

**Description**<br/>
Enable SQL Server auditing to retain, report, and analyze database activity.<br/>

**Resolution**<br/>
[Enable Auditing](https://docs.microsoft.com/en-us/azure/azure-sql/database/auditing-overview?view=azuresql#setup-auditing)

<!--- policy --->

## Deny public access to Blob Container
**Risk: Critical**<br/>

**Target**<br/>
[Blob Container](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)<br/>

**Description**<br/>
Protect your data by making Blob Container private

**Resolution**<br/>
[Make your Container private](https://docs.microsoft.com/en-us/azure/storage/blobs/anonymous-read-access-prevent)

<!--- policy --->

## Unused Subnet
**Risk:** medium<br/>

**Target**<br/>
[Virtual Network](https://docs.microsoft.com/en-us/azure/virtual-network/network-overview)<br/>

**Description**<br/>
Unused subnets should be deleted to prevent reuse, misuse and potential security risks.

**Resolution**<br/>
Use the resourceID to find the subnet in the Azure console and delete it

<!--- policy --->

## Deny administrator full access to Key Vault
**Risk:** high

**Target**<br/>
[Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/general/overview)<br/>

**Description**<br/>
The identified policy principle has very permissive access to Key Permissions, Secret Permissions and Certificate Permissions.  Follow the principle of least privilege and restrict access to only the resources and activities needed.

**Resolution**<br/>
[Restrict Vault Privilege](https://docs.microsoft.com/en-us/azure/key-vault/general/rbac-guide?tabs=azure-cli)

<!--- policy --->

## Disable Batch diagnostic logs
**Risk:** medium<br/>

**Target**<br/>
[Batch](https://docs.microsoft.com/en-us/azure/batch/batch-technical-overview)<br/>

**Description**<br/>
Diagnostic logs provide valuable operational information but are overly descriptive.  Limit the time you enable to diagnostics to specific triage events.

**Resolution**<br/>
[Enable diagnostic logging](https://docs.microsoft.com/en-us/azure/batch/batch-diagnostics)

<!--- policy --->

## Disable Key Vault diagnostic logs
**Risk:** medium<br/>

**Target**<br/>
[Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/general/overview)<br/>

**Description**<br/>
Diagnostic logs provide valuable operational information but are overly descriptive.  Limit the time you enable to diagnostics to specific triage events.

**Resolution**<br/>
[Enable diagnostic logging](https://docs.microsoft.com/en-us/azure/key-vault/general/howto-logging)

<!--- policy --->

## Disable Logic App diagnostic logs
**Risk:** medium<br/>

**Target**<br/>
[Logic App](https://docs.microsoft.com/en-us/azure/logic-apps/logic-apps-overview)<br/>

**Description**<br/>
Diagnostic logs provide valuable operational information but are overly descriptive.  Limit the time you enable to diagnostics to specific triage events.

**Resolution**<br/>
[Enable diagnostic logging](https://docs.microsoft.com/en-us/azure/key-vault/general/howto-logging?tabs=azure-cli)

<!--- policy --->

## Disable Service Bus diagnostic logs
**Risk:** medium<br/>

**Target**<br/>
[Service Bus](https://docs.microsoft.com/en-us/azure/service-bus-messaging/)

**Description**<br/>
Diagnostic logs provide valuable operational information but are overly descriptive.  Limit the time you enable to diagnostics to specific triage events.

**Resolution**<br/>
[Disable diagnostic logging](https://docs.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings?tabs=portal)

<!--- policy --->

## Enable Log Alert
**Risk: **High

**Target**<br/>
[Azure Monitor](https://docs.microsoft.com/en-us/azure/azure-monitor/overview)

**Description**<br/>
Alerts proactively notify you when issues are found with your infrastructure or application using your monitoring data in Azure Monitor. 

**Resolution**<br/>
[Enable Log Alerts](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log)

<!--- policy --->

## Use CMK to encrypt Azure Storage
**Risk: **High

**Target**<br/>
[Azure Storage](https://docs.microsoft.com/en-us/azure/storage/common/storage-introduction)<br/>

**Requires**<br/>
[Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/general/basic-concepts)

**Description**<br/>
Alerts proactively notify you when issues are found with your infrastructure or application using your monitoring data in Azure Monitor. 

**Resolution**<br/>
[Use Customer Managed Key](https://docs.microsoft.com/en-us/azure/storage/common/customer-managed-keys-configure-key-vault?tabs=portal)

<!--- policy --->

## Enable Encryption for Application Tier Disk Volumes
**Risk: **High

**Target**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)

**Requires**<br/>
[Azure Disk Encryption](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/disk-encryption-overview)

**Description**<br/>
Use disk encryption to protect App-Tier data

**Resolution**<br/>
[Enable disk Encryption](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/disk-encryption-overview)

<!--- policy --->

## Encrypt Unattached Disk Volumes
**Risk: **High

**Target:**<br/>
[Azure Virtual Machine](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/overview)<br/>
**Requires:** [Azure Disk Encryption](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/disk-encryption-overview)

**Description**<br/>
Always encrypt your disk storage.

**Resolution**<br/>
[Enable Encryption](https://docs.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-tde-overview?view=azuresql&tabs=azure-portal)

<!--- policy --->

## Enable In-Transit Encryption for PostgreSQL Server
**Risk: **High

**Target:** [PostgreSQL Server](https://docs.microsoft.com/en-us/azure/postgresql/single-server/concepts-security)

**Description**<br/>
Encrypt data in-transit with SSL/TLS. 

**Resolution**<br/>
[Enable in-transit encryption](https://docs.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security#information-protection-and-encryption)

<!--- policy --->

## Enable In-Transit Encryption for Redis Cache Server
**Risk: **High

**Target:** [Azure Cache for Redis](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-overview)

**Description**<br/>
Encrypt data in-transit with SSL/TLS. 

**Resolution**<br/>
[Enable in-transit encryption](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-configure#advanced-settings)

<!--- policy --->

## Enable Secure Transfer to Storage Accounts
**Risk:** High

**Target:** [Azure Storage Account](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-overview)

**Description**<br/>
Encrypt data in-transit. 

**Resolution**<br/>
[Enable secure transfer](https://docs.microsoft.com/en-us/azure/storage/common/storage-require-secure-transfer)

<!--- policy --->

## Configure SQL Audit Action Groups
**Risk:** High

**Target:** [Azure SQL](https://docs.microsoft.com/en-us/azure/azure-sql/?view=azuresql)

**Description**<br/>
Capturing Audit information is critical for operational and incident management support.  Set SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP, FAILED_DATABASE_AUTHENTICATION_GROUP, and BATCH_COMPLETED_GROUP to ensure thorough audit logging.

**Resolution**<br/>
[Configure Audit Action Group](https://docs.microsoft.com/en-us/sql/relational-databases/security/auditing/sql-server-audit-action-groups-and-actions?view=sql-server-ver16)

<!--- policy --->

## Assign Network Security Group to Subnet
**Risk:** high<br/>

**Target**<br/>
[Subnet](https://docs.microsoft.com/en-us/rest/api/virtualnetwork/subnets)

**Description**<br/>
Subnets should be protected by Network Security Groups

**Resolution**<br/>
[Associate Network Security Group to Subnet](https://docs.microsoft.com/en-us/azure/virtual-network/tutorial-filter-network-traffic#associate-network-security-group-to-subnet)

<!--- policy --->

## Deny public access to SQL Database
**Risk: Critical**

**Target**<br/>[Azure SQL](https://docs.microsoft.com/en-us/azure/azure-sql/)

**Description**<br/>
do not allow public access to SQL Database to prevent data exfiltration

**Resolution**<br/>
[Deny public access](https://docs.microsoft.com/en-us/azure/azure-sql/database/connectivity-settings?view=azuresql#deny-public-network-access)

<!--- policy --->
## Enable Client Certificate for Web Applications
**Risk: Medium**

**Target**<br/>[Web App](https://docs.microsoft.com/en-us/azure/app-service/)

**Description**<br/>
Ensure that your Microsoft Azure App Service web applications are configured to request an SSL certificate for all incoming requests, for security and compliance purposes. Once the certificate is implemented, only web clients that have this valid SSL certificate will be able to reach your application. By default, incoming client certificates are disabled for Azure App Service web applications.

**Resolution**<br/>
1.Go to Azure portal <br/>
2.navigate to Appservice<br/>
3.select the webapp and In the navigation panel, under Settings, select TLS/SSL settings to access the TLS/SSL configuration settings available for the selected web application.<br/>
4.On the TLS/SSL settings panel, in the Protocol Settings section, select On next to Incoming client certificates to enable the "Incoming client certificates" feature for the selected application. Once the feature becomes active, the Azure Management Console should display the following confirmation message: "Successfully enabled client certificate".<br/>

<!--- policy --->
## Enable Incoming client certificates for function app
**Risk: Medium**

**Target**<br/>[Function App](https://docs.microsoft.com/en-us/azure/app-service/)

**Description**<br/>
Ensure that function apps have client certificates enabled for incoming request. Client certificates allow for the app to request a certificate for incoming requests. Only clients with valid certificates can reach the app.

**Resolution**<br/>
1. Go to function app in azure portal
2. Select your function app
3. Select Configuration->General Settings
4. In Client certificate mode, select Require and click Save.<br/>

<!--- policy --->
## Enable keyvault delete protection
**Risk: Medium**

**Target**<br/>[Vaults](https://docs.microsoft.com/en-us/azure/key-vault/)

**Description**<br/>
Ensure that production Azure Key Vaults are recoverable to prevent permanent deletion/purging of encryption keys, secrets and certificates stored within these vaults. To make your Azure Key Vault instances recoverable, you need to enable both "Soft Delete" and "Do Not Purge" 

**Resolution**<br/>
1.Go to azure portal<br/>
2.navigate to keyvault<br/>
3.click on create new keyvault<br/>
4.select enable Purge protection and by default Soft-delete will be enabled<br/>
5.save the changes and click on create Keyvault<br/>

**Reference** : [Key vaults soft delete](https://docs.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview) <br/>

<!--- policy --->
## Deny Default Network Access Rule for Storage Accounts
**Risk: Medium**

**Target**<br/>[Storage Account](https://docs.microsoft.com/en-us/azure/storage/)

**Description**<br/>
Ensure that  Storage account is configured to deny access to traffic from all networks which results in adding new  layer of security, since the default action is to accept connections from clients on any network.

**Resolution**<br/>
1. Go to azure portal <br/>
2. Navigate to Storage Accounts<br/>
3. In the navigation panel, under Settings, select Networking.<br/>
4. the Firewalls and virtual networks page select Enabled from selected virtual networks and IP addresses option for Public Network acccess.<br/>
5. Save the Changes<br/>

**Reference** : [FireWall and Virtual Networks](https://docs.microsoft.com/en-us/azure/storage/common/storage-network-security?tabs=azure-portal) <br/>

<!--- policy --->
## Enable latest TLS version
**Risk: Medium**

**Description**<br/>
Ensure that latest version of TLS encryption protocol to secure the applications traffic over the Internet and comply with the industry standards.<br/><br/>
**Target**<br/>[Web App](https://docs.microsoft.com/en-us/azure/app-service/)

**Resolution**<br/>
1.Go to Azure portal <br/>
2.Navigate to App Services blade at https://portal.azure.com/#blade/HubsExtension/BrowseResourceBlade/resourceType/Microsoft.Web%2Fsites.<br/>
3.Click on the name of the App Service web application that you want to examine. <br/>
4.In the navigation panel, under Settings, select TLS/SSL settings to access the Transport Layer Security (TLS)/Secure Sockets Layer (SSL) configuration settings available for the selected app.<br/>
5.On the TLS/SSL settings panel, under Protocol Settings, check the Minimum TLS Version configuration to determine the TLS version used by the application. If Minimum TLS Version setting value is not set to 1.2, the selected Microsoft Azure App Service web application is not configured to use the latest version of TLS protocol (i.e. TLS 1.2) to encrypt data in transit.<br/>

**Target**<br/>[Storage Account](https://docs.microsoft.com/en-us/azure/storage/)

**Resolution**<br/>
1.Go to Azure portal <br/>
2.Navigate to App Services blade at https://portal.azure.com/#blade/HubsExtension/BrowseResourceBlade/resourceType/Microsoft.Storage%2FStorageAccounts.<br/>
3.Click on the name of the Azure Storage accoun  that you want to examine. <br/>
4.In the navigation panel, under Settings, choose Configuration to access the selected storage account configuration settings.<br/>
5.On the Configuration page, under Minimum TLS Version, select Version 1.2 to enable the latest version of the TLS protocol (TLS version 1.2) for the selected Microsoft Azure Storage account. Choose Save to apply the changes.<br/>

**Target**<br/>[MySQL Flexible server](https://docs.microsoft.com/en-us/azure/mysql/flexible-server/)

**Resolution**<br/>
1.Go to Azure portal <br/>
2.Search for MySQL flexible server<br/>
3.For each database , click on on Server parameters under Settings <br/>
4.Type tls_version in search box.<br/>
5.Select value as TLSV1.2<br/>

<!--- policy --->
## Enable soft delete for Blob Storage
**Risk: Medium**

**Description**<br/>
Ensure that Soft Delete feature is enabled for Microsoft Azure Storage blob objects which enables you to save and recover blob data in case your Azure Storage blobs or blob snapshots are deleted.

**Target**<br/>[Blob Service](https://docs.microsoft.com/en-us/azure/storage/blobs/)

**Resolution**<br/>
1.Go to Azure portal<br/>
2.Navigate to storage accounts<br/>
3.select the storage account which needs to be configured<br/>
4.under bob services click on enable soft delete<br/>
5.check enable soft delete for blob and add 30 days<br/>
6.save the changes<br/>

## Use CMK to Encrypt Storage Account for Activity logs
**Risk: Medium**

**Description**<br/>
Ensure that your Microsoft Azure activity log storage container is encrypted with BYOK (Bring Your Own Key) in order to protect your activity log data at rest with a key from your own Azure key vault. 

**Target**<br/>Subscription

**Resolution**<br/>
1.Login to [Azure Portal](https://portal.azure.com/).<br/>
2.Go to Storage Accounts.<br/>
3.For each storage account, go to Encryption.<br/>
4.Select Customer Managed Keys.<br/>
5.Select the Encryption key and enter the appropriate setting value.<br/>
6.Click Save.<br/>

<!--- policy --->
## Enforce Network Security Group Flow Log retention for more than 90 days
**Risk: Medium**

**Description**<br/>
Ensure that your Microsoft Azure Network Security Groups (NSGs) have a sufficient flow log retention period, i.e. greater than or equal to 90 days, configured for reliability and compliance purposes.

**Target**<br/>[NSG](https://learn.microsoft.com/en-us/azure/virtual-machines/overview)

**Resolution**<br/>
1.Go to Azure console<br/>
2.Go to Network Watcher<br/>
3.Select NSG flow logs blade in the Logs section<br/>
4.Select each Network Security Group from the list<br/>
5.Ensure Status is set to On<br/>
6.Ensure Retention (days) setting greater than 90 days<br/>
7.Select your storage account in the Storage account field<br/>
8.Select Save<br/>


<!--- policy --->
## Enable transparent data encryption for Sql Database
**Risk: Medium**

**Description**<br/>
Ensure that Transparent Data Encryption (also known as encryption at rest) is enabled for all SQL databases available within your Microsoft Azure cloud account for protecting your data at rest.

**Target**<br/>[SQL Database](https://azure.microsoft.com/en-us/products/azure-sql/database/)

**Resolution**<br/>
1.Login to Azure console and navigate to [SQL Databases](https://portal.azure.com/#create/Microsoft.SQLDatabase).<br/>
2.For each DB instance, go to Security section from left pane.<br/>
3.Click on Transparent data encryption.<br/>
4.Set Transparent data encryption to On.<br/>
5.Click Save.<br/>

<!--- policy --->
## Configure Mandatory Categories in Diagnostics Setting
**Risk: Medium**

**Description**<br/>
Selecting mandatory categories (Administrative, Alert, Policy, and Security) ensures alerting for activities performed within your Azure subscription

**Target**<br/>[Diagnostic Settings](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings?tabs=portal)

**Resolution**<br/>
1.Navigate to Azure monitor : https://portal.azure.com/#blade/Microsoft_Azure_Monitoring/AzureMonitoringBrowseBlade/overview<br/>
2.Choose "Activity log" in left navigation bar<br/>
3.Choose the subscription you want to examine<br/>
4.Click on the "Export activity logs" in top menu<br/>
5.Create a new diagnostic setting or Edit existing diagnostic setting<br/>
6.Select "Administrative","Alert,"Policy","Security" in Category section<br/>
7.Select Save<br/>

<!--- policy --->
## Enable Active Directory on AppServices
**Risk: Medium**

**Target**<br/>[Web App](https://docs.microsoft.com/en-us/azure/app-service/)

**Description**<br/>
Active directory needs to be enabled for app services so that user's application can connect to other azure cloud services without need of credentials like user names and password

**Resolution**<br/>
1.Navigate to App services<br/>
2.Select the webapp you want to configure<br/>
3.Under Settings, select identity<br/>
4.On the identity panel, select On for the Status configuration setting to enable system assigned manged identity<br/>

<!--- policy --->
## Encrypt OS and Data Disk with CMK
**Risk: Medium**

**Target**<br/>(https://learn.microsoft.com/en-us/azure/defender-for-cloud/configure-email-notifications)

**Description**<br/>
Ensure that your Microsoft Azure Virtual Hard Disk (VHD) volumes are using Customer Managed Keys (CMKs) instead of Platform-Managed Keys (PMKs – default keys used by Microsoft Azure for disk encryption) in order to have full control over your VHD data encryption and decryption process.

**Resolution**<br/>
1.Go to Virtual machines<br/>
2.For each virtual machine, go to Settings<br/>
3.Click on Disks<br/>
4.Click the ellipsis ( ... ), then click Detach to detach the disk from the VM<br/>
5.Now search for Disks and locate the unattached disk<br/>
6.Click the disk then select Encryption<br/>
7.Change your encryption type, then select your encryption set<br/>
8.Click Save<br/>
9Go back to the VM and re-attach the disk<br/>


<!--- policy --->
## In MS defender, ensure That 'All users with the following roles' is set to 'Owner'
**Risk: Medium**

**Target**<br/>[Azure Disk Encryption](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/disk-encryption-overview)

**Description**<br/>
In MS defender email notifications for security alerts for a subscription, 'All users with the following roles' should be set to 'Owner'.

**Resolution**<br/>
1.Login to Azure console and navigate to Microsoft defender for cloud.
2.Click on Environment settings option.
3.Click on the subscription.
4.Click on Email Notifications.
5. In the dropdown 'All users with following roles', select owner.


<!--- policy --->
## In MS defender, Ensure 'Additional email addresses' is Configured with a Security Contact Email
**Risk: Medium**

**Target**<br/>[Azure Disk Encryption](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/disk-encryption-overview)

**Description**<br/>
Microsoft Defender for Cloud emails the subscription owners whenever a high-severity alert is triggered for their subscription. You should provide a security contact email address as an additional email address.

**Resolution**<br/>
1.Login to Azure console and navigate to Microsoft defender for cloud.
2.Click on Environment settings option.
3.Click on the subscription.
4.Click on Email Notifications.
5. In the input field 'Additional email addresses (separated by commas)', provide security contact email id.

<!--- policy --->
## In MS defender, Ensure That 'Notify about alerts with the following severity' is Set to 'High'
**Risk: Medium**

**Target**<br/>[Azure Disk Encryption](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/disk-encryption-overview)

**Description**<br/>
Enables emailing security alerts to the subscription owner or other designated security contact.

**Resolution**<br/>
1.Login to Azure console and navigate to Microsoft defender for cloud.
2.Click on Environment settings option.
3.Click on the subscription.
4.Click on Email Notifications.
5. Select checkbox 'Notify about alerts with the following severity (or higher):' and select 'High' in the dropdown.

<!--- policy --->
## Enable role-based access control (RBAC) within Azure Kubernetes Services
**Risk: Medium**

**Target**<br/>[Azure Disk Encryption](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/disk-encryption-overview)

**Description**<br/>
Ensure that RBAC is enabled on all Azure Kubernetes Services Instances.

**Resolution**<br/>
1. Login to Azure and navigate to Kubernetes Services.
2. For each Kubernetes Services instance, click on Automation Script.
3. Ensure that each variable "enableRBAC" is set to true.

<!--- policy --->
## Remove custom owner roles

<!--- policy --->
## Enable auto provisioning of log analytics agent
