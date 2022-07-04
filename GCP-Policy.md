<details>
  <summary>Analytics</summary>

1. [**Deny public access to Big Query**](#deny-public-access-to-big-query)
1. [**Use CMEK to encrypt Big Query**](#use-cmek-to-encrypt-big-query)
</details>

<details>
  <summary>Compute</summary>

1. [**Deny public access to Virtual Machine**](#deny-public-access-to-virtual-machine)
1. [**Use CMEK to encrypt VM Disk**](#use-cmek-to-encrypt-vm-disk)
1. [**Use CSEK to encrypt VM Disk**](#use-csek-to-encrypt-vm-disk)
</details>

<details>
  <summary>Network</summary>

1. [**Deny Firewall public access to all ports**](#deny-firewall-public-access-to-all-ports)
1. [**Deny Firewall public access to DNS port 53**](#deny-firewall-public-access-to-dns-port-53)
1. [**Deny Firewall public access to FTP ports 20 and 21**](#deny-firewall-public-access-to-ftp-ports-20-and-21)
1. [**Deny Firewall public access to ICMP**](#deny-firewall-public-access-to-icmp)
1. [**Deny Firewall public access to MySQL port 3306**](#deny-firewall-public-access-to-mysql-port-3306)
1. [**Deny Firewall public access to Oracle port 1521**](#deny-firewall-public-access-to-oracle-port-1521)
1. [**Deny Firewall public access to PostgreSQL port 5432**](#deny-firewall-public-access-to-postgresql-port-5432)
1. [**Deny Firewall public access to RPC port 135**](#deny-firewall-public-access-to-rpc-port-135)
1. [**Deny Firewall public access to RDP port 3389**](#deny-firewall-public-access-to-rdp-port-3389)
1. [**Deny Firewall public access to SMTP port 25**](#deny-firewall-public-access-to-smtp-port-25)
1. [**Deny Firewall public access to SQL port 1433**](#deny-firewall-public-access-to-sql-port-1433)
1. [**Deny Firewall public access to SSH port 22**](#deny-firewall-public-access-to-ssh-port-22)
1. [**Deny Firewall public access to uncommon ports**](#deny-firewall-public-access-to-uncommon-ports)

</details>

<details>
  <summary>Tagging</summary>

1. [**Assign Virtual Machine mandatory tags**](#assign-mandatory-tags)
</details>

## Deny public access to Virtual Machine
**Risk: Critical**<br/>

**Target:** [Virtual Machine](https://cloud.google.com/compute/docs/instances)<br/>

**Description**<br/>
Restrict firewall rule to maintain the principle of least privilege
  
**Resolution:**<br/>
[Restrict firewall](https://cloud.google.com/vpc/docs/firewalls#alwaysallowed)


## Assign Mandatory Tags
**Risk:** High<br/>

**Requires:** [GCP Tagging](https://cloud.google.com/resource-manager/docs/tags/tags-creating-and-managing)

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


## Use CMEK to encrypt VM Disk

**Risk:** High

**Target:** [Virtual Machine](https://cloud.google.com/compute/docs/instances)<br/>

**Description:** <br/>
Ensure that the disks attached to your Virtual Machine Instance are encrypted with Customer Managed Encryption Keys (CMEK) to protect your data-at-rest.

**Resolution:**<br/>
[Encrypt Virtual Machine Disks](https://cloud.google.com/compute/docs/disks/customer-managed-encryption)

## Use CSEK to encrypt VM Disk

**Risk:** High

**Target:** [Virtual Machine](https://cloud.google.com/compute/docs/instances)<br/>

**Description:** <br/>
Ensure that the disks attached to your Virtual Machine Instance are encrypted with Customer Supplied Encryption Keys (CSEK) to protect your data-at-rest.

**Resolution:**<br/>
[Encrypt Virtual Machine Disks](https://cloud.google.com/compute/docs/disks/customer-supplied-encryption)

## Deny Firewall public access to RDP port 3389

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) on TCP port 3389 in order to restrict Remote Desktop Protocol (RDP) traffic to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

## Deny Firewall public access to SSH port 22

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) on TCP port 22 in order to restrict Secure Socket Shell (SSH) traffic to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

## Deny Firewall public access to DNS port 53

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) on TCP and UDP port 53 in order to restrict Domain Name Server (DNS) traffic to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

## Deny public access to Big Query

**Risk: Critical**

**Target:** [Big Query](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow public access to Big Query.  Granting permissions to "allUsers" and "allAuthenticatedUsers" members can allow anyone to access your datasets.  

**Resolution:**<br/>
[Control Access to Data Set](https://cloud.google.com/bigquery/docs/dataset-access-controls)

## Use CMEK to encrypt Big Query

**Risk:** High

**Target:** [Big Query](https://cloud.google.com/vpc/docs/firewalls)

**Description:**<br/>
Ensure that Big Query dataset is encrypted with Customer Managed Encryption Keys (CMEK) to protect your data-at-rest.

**Resolution:**<br/>
[Encrypt Data Set](https://cloud.google.com/bigquery/docs/encryption-at-rest)

## Deny Firewall public access to FTP ports 20 and 21

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) on TCP port 20 and 21 in order to restrict File Transfer Protocol (FTP) traffic to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

## Deny Firewall public access to uncommon ports

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) to restrict to uncommon ports  to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

## Deny Firewall public access to MySQL port 3306

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) on MySQL port 3306 in order to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

## Deny Firewall public access to Oracle port 1521

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) on Oracle port 1521 in order to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

## Deny Firewall public access to all ports

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) to restrict to any  ports to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

## Deny Firewall public access to PostgreSQL port 5432

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) on PostgreSQL port 5432 to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

## Deny Firewall public access to RPC port 135

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) on RPC port 135 in order to restrict Remote Procedure Call (RPC) traffic to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

## Deny Firewall public access to SMTP port 25

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) on SMTP port 25 in order to restrict Simple Mail Transfer Protocol (SMTP) traffic to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

## Deny Firewall public access to SQL port 1433

**Risk: Critical**

**Target:** [Firewall](https://cloud.google.com/vpc/docs/firewalls)

**Description:**
Do not allow firewall rules that give unrestricted access (i.e. 0.0.0.0/0) on SQL port 1433in order to reduce the attack surface. 

**Resolution:**<br/>
[Update Firewall](https://cloud.google.com/vpc/docs/using-firewalls)

