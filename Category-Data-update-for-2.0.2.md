We have updated the Policy Categories in version 2.0.0. 
There is already trend data being collected for old categories in elastic search. To update the existing data, users need to run below queries to update the data pertaining to old categories.

Please follow the below steps to execute the queries:

1. Navigate to OpenSearch service
2. Select the PaladinCloud OpenSearch domain.
3. Copy th URL for Kibana.
4. Please note that domain is accessible only inside of VPC.
5. Open the Kibana URL
6. Navigate to Dev Tools and execute the following queries:
```
POST assetgroup_stats/compliance/_update_by_query
{
  "query": { 
    "bool": {
        "must_not": {
            "exists": {
                "field": "cost"
            }
        }
    }
  },
  "script" : {
    "inline": "ctx._source.cost = ctx._source.costOptimization; ctx._source.remove(\"costOptimization\");"
  }
}
```
```
POST assetgroup_stats/compliance/_update_by_query
{
  "query": {
    "bool": {
      "must_not": {
        "exists": {
          "field": "operations"
        }
      }
    }
  },
  "script": {
    "inline": "ctx._source.operations = ctx._source.governance; ctx._source.remove(\"governance\");"
  }
}
```
7. This will update the existing trend data pertaining to old policy categories.
