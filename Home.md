![Paladin Cloud, Inc](https://github.com/PaladinCloud/Rev1/raw/master/wiki/images/banner_paladincloud.png)

# Introduction
Paladin Cloud is an extensible "policy as code" platform for continuous security, operations, and cost compliance monitoring. Resource discovery creates an Asset inventory, then policies are evaluated to each Asset. Powerful visualization allows developers to quickly see and remediate violations on a risk adjusted basis. An auto-fix framework provides the ability to automatically respond to policy violations by taking predefined actions. Paladin Cloud is more than a tool to manage cloud misconfiguration, it is a generic platform that can be used to do continuous compliance monitoring and reporting for any domain.

# More Than Cloud Compliance Assessment
Paladin Cloud's plugin-based collector architecture allows for data ingestion from multiple sources. T-Mobile built plugins to pull data from Qualys Vulnerability Assessment Platform, Bitbucket, TrendMicro Deep Security, Tripwire, Venafi Certificate Management, Redhat Satellite, Spacewalk, Active Directory and few other custom built internal solutions. You can write rules based on data collected by these plugins to get a complete picture of your ecosystem. 

# How Does It Work?
Assess -> Report -> Remediate -> Repeat

Paladin Cloud constantly assesses and monitors you cloud posture on a near real-time basis.  It discovers Assets, evaluates Policy, creates Issues for policy violations, and prioritizes remediation.  If an Auto-Fix is configured with the policy, those auto-fixes are executed when the resources fail the evaluation. 

Policy violations cannot be closed manually, the issue has to be fixed at the inspected Asset, then Paladin Cloud will mark it closed in the next scan. Exceptions can be added to policy violations. Sticky exceptions (Exception based on resource attribute matching criteria) can be added to exempt the similar resources that may be created in future.  Note, use exceptions sparingly and only if aligned with corporate security guidelines.

Asset Groups are a powerful way to visualize compliance. Asset Groups are created by defining one or more target resource's attribute matching criteria. For example, you could create an Asset Group of all running asset by defining criteria to match all EC2 instances with attribute instancestate.name=running. Any new EC2 instance launched after the creation of the Asset Group will be automatically included in the group. In the Paladin Cloud UI you can select the scope of the portal to a specific asset group. All the data points shown in the UI will be confined to the selected Asset Group. It is common practice to create an Asset Groups per Account (or Subscription, Project), per Application, or per Environment.  

Asset groups are not for just setting the scope of the data shown in the UI. It can be used to scope rule execution as well. Policies contain 1 or more rules. These rules can be configured to run against all resources or a specific Asset Group. The rules will evaluate all resources in the asset group configured as the scope for the rule. This provides an opportunity to write policies which are very specific to an application or Org. A good example is, some of the teams would like to enforce additional tagging standards beyond the global requirements. They implement this policy with their custom rules and configure that to run only on their assets.

# Paladin Cloud Key Capabilities
* Continuous Asset discover 
* Continuous Policy evaluation
* Detailed reporting
* Auto-Fix for policy violations
* Ability to search all discovered resources
* Simplified policy violation tracking and prioritization
* Easy to use Self-Service portal
* Custom policies and custom auto-fix actions
* Dynamic asset grouping to view compliance
* Ability to create multiple compliance domains
* Exception management
* Email Digests
* Supports unlimited AWS, Azure, and GCP accounts
* Completely automated installer
* OAuth2 Support
* Azure AD integration for login
* Role-based access control

# Technology Stack
* Front End - Angular 4
* Backend End APIs, Jobs, Rules - Java
* Installer - Python and Terraform

# Deployment Stack
* AWS ECS & ECR - For hosting UI and APIs
* AWS Batch - For rules and resource collection jobs
* AWS CloudWatch Rules - For rule trigger, scheduler
* AWS Redshift - Data warehouse for all the inventory collected from multiple sources
* AWS Elastic Search - Primary data store used by the web application
* AWS RDS - For admin CRUD functionalities
* AWS S3 - For storing inventory files and persistent storage of historical data
* AWS Lambda - policy execution

Paladin Cloud installer automatically launches all of these services and configures them.  A typical [installation](https://github.com/PaladinCloud/Rev1/wiki/Installation) takes about 20 minutes.  

# Paladin Cloud User Interface

**insert Overview Screen**
 
**insert Violation List View**

**insert Violation Trend View by category**

**insert Asset Dashboard**

**insert Asset Detail View**

**insert Recommendations**

**insert Search results**

**insert Category Summary** 

**insert Asset Group Selection**

# Installation
Detailed installation instructions are available [here](https://github.com/paladincloud/rev1/wiki/Install)

Usage
The installer will launch required AWS services listed in the [installation instructions](https://github.com/paladincloud/rev1/wiki/Install). After successful installation hit the UI load balancer URL. Log into the application using the credentials supplied during the installation. The results from the policy evaluation will start getting populated within 20 minutes. Trend line widgets will be populated when there are at least two data points.

`When you install Paladin Cloud, the AWS account where you install is the **source** account. Paladin Cloud can then monitor other **target** AWS accounts. Refer to the instructions [here](https://github.com/tmobile/paladincloud/rev1/Install) to add new accounts to Paladin Cloud. By default the **source** account will be monitored by Paladin Cloud.`

Login as Admin user and go to the Admin page from the top menu. In the Admin section, you can

* Create/Manage Policies
* Create/Manage Rules and associate Rules with Policies
* Create/Manage Asset Groups
* Create/Manage Sticky Exception
* Manage Jobs
* Create/Manage Access Roles
* Manage Paladin cloud Configurations
* See detailed instruction with screenshots on how to use the admin feature [here](https://github.com/paladincloud/rev1/wiki/Admin-Features)

# License
Paladin Cloud is a derivative of [T-Mobile's PacBot project](https://github.com/tmobile/pacbot).  Paladin Cloud is open-sourced under the terms of section 7 of the Apache 2.0 license and is released AS-IS WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND.

