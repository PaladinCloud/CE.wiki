## Enable MFA for Root User
**Risk: Critical**

**Description**<br/>
The 'root' user account is the most privileged user in an AWS account. Multi-factor Authentication (MFA) adds an extra layer of protection on top of a username and password. 

**Reason**<br/>
Enabling MFA provides increased security for console access as it requires the authenticating principal to possess a device that emits a time-sensitive key and have knowledge of a credential.

**Remediation:**<br/>
Enable the MFA for 'root' account user

Open Questions – is any VM or only VM hosting FTP

