![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
If you are upgrading to 1.5.2, please drop the Batch resources using the [doc](https://github.com/PaladinCloud/CE/wiki/Batch-Compute-Instance-Upgrade) before starting the upgrade process.

To upgrade to release 1.2.0 or later, click [here](https://github.com/PaladinCloud/CE/releases/latest). For versions lower than 1.2.0, follow the steps below:
Use this process to update the Paladin Cloud version without changing your endpoints and URL and without losing your existing data. Follow the steps below to redeploy Paladin Cloud.

**If you have installed previously using a downloaded zip file, follow the steps below:**

1. Create a new directory for the Paladin Cloud installation process. From here on, this will be the installation/redeploy directory.
2. Clone the repo and fetch tags.

```
git clone https://github.com/PaladinCloud/CE.git
git fetch --tags

```
3. Navigate to the Releases [Page](https://github.com/PaladinCloud/CE/releases/latest) and copy the latest release number.
4. Check out the tag.

```
git checkout <tag#>

```
5. Get the installer/data contents from the previous installation directory or the Paladin Cloud S3 bucket. 

   **Note:** The name of Terraform backup file is **paladincloud-terraform-installer-backup.zip**.

6. Replace the installer/data directory in the current installation folder with the contents from the **paladincloud-terraform-installer-backup.zip**
7. Run the following command to redeploy the application:

```
sudo python3 manager.py redeploy

```
 
**If you have installed it by cloning the git repo, you can follow the steps below to redeploy:**

1. Navigate to the Release page and copy the latest release number.
2. Run the following command, from the same installation directory: 
```
git pull git fetch --tags git checkout <latest tag#>

```
3. Run the following command to redeploy the application:
 
```
sudo python3 manager.py redeploy

```

