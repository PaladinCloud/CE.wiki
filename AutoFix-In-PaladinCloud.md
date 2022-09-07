## AutoFix
AutoFix remediate cloud resources violation detected by PaladinCloud. PaladinCloud provides AutoFix feature which aims to reduce the mean time to respond/repair a policy violation. PaladinCloud provides autofixes to correct the resource misconfiguration along with the email notification on autofix done on cloud resources.
By default AutoFix for a policy is disabled, [Use How to enable Autofix ](https://github.com/PaladinCloud/CE/wiki/How-to-enable-Autofix)

## List of Policies provided with AutoFix 
 * ### AWS
     1. [Unused Security Groups](https://github.com/PaladinCloud/CE/wiki/AutoFix-In-PaladinCloud#unused-security-groups)
 * ### Azure
 * ### GCP

## Policy specific configuration for AutoFix
  * ### Unused Security Groups
      [Policy definition link](https://github.com/PaladinCloud/CE/wiki/AWS-Policy#unused-security-groups)
      **Configuration changes**
          **[UI changes](https://github.com/PaladinCloud/CE/wiki/How-to-enable-Autofix)**
          **DB changes** 
            Update the following properties in the pac_config_properties table

            `autofix.allowlist.accounts.Unused-Security-group_version-1_UnusedSecurityGroup_sg = Accounts for applying autofix for unused security 
             group policy`
            `pacman.autofix.waittime.Unused-Security-group_version-1_UnusedSecurityGroup_sg = Enter the number of hours to wait before auto fix EX:24`
            `pacman.auto.fix.max.email.notifications.Unused-Security-group_version-1_UnusedSecurityGroup_sg =  Enter the number of auto generated 
             notification email you want to send before autofix to the owner/user Ex:5`

