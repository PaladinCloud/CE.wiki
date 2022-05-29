Paladin Cloud is capable of monitoring thousands of AWS, Azure and GCP accounts. As you add more accounts the infrastructure may need scaled to support the increased data volume. If you are experiencing performance issues consider below:

### Upgrade RDS instance
Paladin's default instance type for RDS-MySQL is **db.t2.medium**, consider a larger instance to improve performance.  To upgrade RDS follow the below steps:

Go to local.py file
1. Set RDS_INSTANCE_TYPE to a type you require.
1. RDS_INSTANCE_TYPE = **db.t2.large**
   ```
   Run the command, sudo python3 manager.py upgrade to upgrade the server instance type
   ```

### Upgrade Elasticsearch instance
Paladin Cloud's default instance type for Elasticsearch cluster is **m4.large.elasticsearch**, consider a larger instance to improve performance. To upgrade Elasticsearch follow the below steps:

Go to local.py file
1. Set ES_INSTANCE_TYPE to an instance type you require.
1. ES_INSTANCE_TYPE = **m4.xlarge.elasticsearch**
   ```
   Run the command, sudo python3 manager.py upgrade to upgrade the server instance type
   ```