[![Latest release](https://img.shields.io/badge/release-1.5.0-blue)](https://github.com/PaladinCloud/CE/releases/latest)
[![Build Status](https://github.com/PaladinCloud/CE/blob/master/wiki/images/gitter.svg)](https://github.com/PaladinCloud/CE/actions?query=branch%3Amaster)
[![GitHub license](https://github.com/PaladinCloud/CE/blob/master/wiki/license_apache.svg)](https://github.com/PaladinCloud/CE/blob/master/LICENSE)
[![Gitter](https://img.shields.io/badge/chat-chat%20on%20gitter-9cf)](https://gitter.im/PaladinCloud/community)
[![Slack](https://img.shields.io/badge/chat-chat%20on%20Slack-9cf)](http://paladincloudcommunity.slack.com/)

![Paladin Cloud, Inc](https://github.com/PaladinCloud/Rev1/raw/master/wiki/images/banner_paladincloud.png)

# Introduction
Paladin Cloud is an extensible, Security-as-Code platform. It is designed to help developers and security teams reduce cloud security risks significantly. The platform functions as a policy management plane across multi-cloud and enterprise systems to protect your applications and data. 
It contains best practices, and security policies, and monitors your cloud assets continuously. Security violations are prioritized based on severity levels, allowing you to focus on critical events. The platform’s resource discovery function creates an asset inventory, and security policies are evaluated against each asset. An effective visualization system helps developers see violations and fix them on a risk-adjusted basis.  The auto-fix framework automatically allows predefined actions to be taken in response to policy violations.  

# Extend your Coverage
Paladin Cloud's plugin-based connector architecture makes it possible to import data from multiple sources. The plugins allow you to pull data from various cloud-based enterprise systems, such as Kubernetes management, API gateways, and threat intelligence systems to manage cloud security holistically. Examples include Qualys Vulnerability Assessment Platform, Bitbucket, TrendMicro Deep Security, Tripwire, Venafi Certificate Management, and Redhat. You can write rules based on data collected by these plugins to get a complete picture of your cloud security posture.

# How Does It Work?
![How Paladin Works](https://github.com/PaladinCloud/CE/blob/master/wiki/How_Paladin_Works.png)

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
* Deployment Stack
* AWS ECS & ECR - For hosting UI and APIs
* AWS Batch - For rules and resource collection jobs
* AWS CloudWatch Rules - For rule trigger, scheduler
* AWS Elastic Search - Primary data store used by the web application
* AWS RDS - For admin CRUD functionalities
* AWS S3 - For storing inventory files and persistent storage of historical data
* AWS Lambda - policy execution
Paladin Cloud installer launches all the above services automatically and configures them. The installation takes about 20 minutes.
# Installation
Detailed installation instructions are available [here](https://github.com/PaladinCloud/CE/wiki/Paladin-Cloud-Installation-(On-AWS-Cloud))
# Usage
For more information about Paladin Cloud usage, please refer to this How to guide.
# License
Paladin Cloud is a derivative of T-Mobile's PacBot project. Paladin Cloud is open-sourced under the terms of section 7 of the Apache 2.0 license and is released AS-IS WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND.