[![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)](https://paladincloud.io/docs/)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)

----

[![Slack](https://img.shields.io/badge/chat-chat%20on%20Slack-9cf)](http://paladincloudcommunity.slack.com/)

![Paladin Cloud, Inc](https://github.com/PaladinCloud/Rev1/raw/master/wiki/images/banner_paladincloud.png)

# Introduction
Paladin Cloud is a free open source cloud security platform focused on enabling you to find blindspots in your cloud security. It enables you to identify and visualize your cyber assets and security controls, while monitoring your multi and hybrid cloud environments for vulnerabilities, misconfigurations and security risks. 

[![Try out Paladin Cloud nowin a live interactive environment](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-26-at-6.17.55-PM.png)](https://signup.paladincloud.io)

Our extensible, Security-as-Code (SaC) platform is designed to help developers and security teams reduce risks in their cloud environments. It functions as a policy management plane across multi-cloud and enterprise systems, protecting applications and data. The platform contains best practice security policies and performs continuous monitoring of cloud assets, prioritizing security violations based on severity levels to help you focus on the events that matter.

The platform’s resource discovery function creates an asset inventory, and security policies are evaluated against each asset. An effective visualization system helps developers see violations and fix them on a risk-adjusted basis.  The auto-fix framework automatically allows predefined actions to be taken in response to policy violations.  

# Extend your Coverage
Paladin Cloud's plugin-based connector architecture makes it possible to import data from multiple sources. The plugins allow you to pull data from various cloud-based enterprise systems, such as Kubernetes management, API gateways, and threat intelligence systems to manage cloud security holistically. Examples include Qualys Vulnerability Assessment Platform, Bitbucket, TrendMicro Deep Security, Tripwire, Venafi Certificate Management, and Redhat. You can write rules based on data collected by these plugins to get a complete picture of your cloud security posture.

# How Does It Work?
![How Paladin Cloud Works](https://github.com/PaladinCloud/CE/blob/master/wiki/How_Paladin_Works.png)

Assess -> Report -> Remediate -> Repeat
Paladin Cloud constantly assesses and monitors your cloud security posture in near real-time. The platform discovers assets, evaluates policy, creates issues for policy violations, and prioritizes remediation.
# Paladin Cloud Key Capabilities
* Continuous asset discovery
* Continuous security policy evaluation
* Detailed reporting
* Auto-Fix for policy violations
* Ability to search all discovered resources
* Simplified policy violation tracking and prioritization
* Easy-to-use Self-Service portal
* Custom policies and custom auto-fix actions
* Dynamic asset grouping to view compliance
* Ability to create multiple compliance domains
* Exception management
* Email digests
* Supports unlimited AWS, Azure, and GCP accounts
* Completely automated installer
* OAuth2 Support
* Azure AD integration for login
* Role-based access control

# Technology Stack
* Front End - Angular
* Backend End APIs, Jobs, Rules - Java
* Installer - Python and Terraform

# Deployment Stack
* AWS ECS & ECR - For hosting UI and APIs
* AWS Batch - For rules and resource collection jobs
* AWS CloudWatch Rules - For rule trigger, scheduler
* AWS Elastic Search - Primary data store used by the web application
* AWS RDS - For admin CRUD functionalities
* AWS S3 - For storing inventory files and persistent storage of historical data
* AWS Lambda - policy execution
Paladin Cloud installer launches all the above services automatically and configures them. 
# Installation
Detailed installation instructions are available [here](https://github.com/PaladinCloud/CE/wiki/Paladin-Cloud-Installation-(On-AWS-Cloud))
# Usage
For more information about Paladin Cloud usage, please refer to this How to guide.
# License
Paladin Cloud is a derivative of T-Mobile's PacBot project. Paladin Cloud is open-sourced under the terms of section 7 of the Apache 2.0 license and is released AS-IS WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND.