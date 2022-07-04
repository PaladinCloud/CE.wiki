<details>
  <summary>Compute</summary>

1. [**Deny public access to Virtual Machine**](#deny-public-access-to-virtual-machine)
1. [**Use CMEK to encrypt VM Disk**](#use-cmek-to-encrypt-vm-disk)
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
**Risk: High**<br/>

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

**Risk: High**

**Target:** [Virtual Machine](https://cloud.google.com/compute/docs/instances)<br/>

**Description:** <br/>
Ensure that the disks attached to your Virtual Machine Instance are encrypted with Customer Managed Encryption Keys (CMEK) to protect your data-at-rest.

**Resolution:**<br/>
[Encrypt Virtual Machine Disks](https://cloud.google.com/compute/docs/disks/customer-managed-encryption)
