## Redeploying from versions <=1.1.0 to 1.2.0:

### We have significant infra changes done in 1.2.0, Which include:
* Terraform version from 0.11 to 1.2.8
* Custom event bus creation for each cloud provider
* New Microservice (job-scheduler)

The whole process may take around 1.5 hrs.
### If you are upgrading from 1.0.2 or earlier please follow the below steps else continue to the next section to upgrade to 1.2.0:
* Please read the release notes for 1.1.0 [here](https://github.com/PaladinCloud/CE/releases/tag/1.1.0)
* We have upgraded the Angular version in this release so, please delete the following folders/files:
   * webapp/node-modules
   * webapp/dist
   * webapp/package-lock.json
   * dist
* Please follow the below upgrade steps to upgrade to 1.2.0

### Steps for upgrading Paladin Cloud to 1.2.0:
* ssh to the installer box (where you have installed the previous version of the Paladin)
* If you have installed previously using a downloaded zip file, please follow the below steps to clone the repo:

   * Create a new directory for the Paladin Cloud installation process. This would remain as an installation/Redeploy directory going forward
   * Clone the repo and fetch tags
   ```
   git clone https://github.com/PaladinCloud/CE.git
   git fetch --tags
   ```
   * Either get the installer/data contents from the previous installation directory or from the Paladin Cloud S3 bucket. Terraform backup file name is paladincloud-terraform-installer-backup.zip.
   * Replace the /installer/data directory in the current installation folder with the contents from the above step
 
* If you have already cloned the git repository previously:
   ```
   git pull 
   git fetch --tags
   ```

* Below are steps to start the upgrade process:

   * Navigate to the installer directory
   * Upgrade Terraform to 0.13 version	
   ```
   wget https://releases.hashicorp.com/terraform/0.13.5/terraform_0.13.5_linux_amd64.zip
   sudo unzip terraform_0.13.5_linux_amd64.zip -d /usr/bin/
   ```
   * checkout to branch tf-upgrade-on-1.1.0
   ```
   git pull
   git checkout chore/tf-upgrade-on-1.1.0
   ```
   * run the command 
   ```
   sudo python3 manager.py upgrade 
   ```
   * The above step would take about 20-25 minutes.

   * Now upgrade the Terraform to 1.2.8
   ```
   wget https://releases.hashicorp.com/terraform/1.2.8/terraform_1.2.8_linux_amd64.zip
   sudo unzip terraform_1.2.8_linux_amd64.zip -d /usr/bin/
   ```	
   * checkout to the latest release 
   ```
   git checkout 1.2.0
   ```
   * run the command 
   ```
   sudo python3 manager.py upgrade 
   ```
   * The above command would take around 5 mins.
	
   * Now run the command:
   ```
   sudo python3 manager.py redeploy
   ```
   * It may take around 20-30 mins to complete the above redeploy command.