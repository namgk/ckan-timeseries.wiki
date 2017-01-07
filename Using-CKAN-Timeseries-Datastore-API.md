This tutorial walks you through how to interact with CKAN Timeseries API.

#CKAN Timeseries API

CKAN Timeseries API is an extension of CKAN Datastore API in which operations based on timestamp are provided. The API is fully compatible with the original Datastore API with regard data read operations. That is, one can use the original Datastore API to query for the data created via Timeseries API. However, one cannot use Timeseries API to write data record to a resource created via the original Datastore API due to the lack of timestamp information. 

##Create API
* Endpoint: http://hub.urbanopus.net/api/3/action/datastore_ts_create
* Required headers:
  + Authorization: \<CKAN user token, found at user page after logged into CKAN>
  + Content: application/json
* Payload: 
```json 
{
  "resource": {
    "name": "<give it a name>",
    "package_id": "<Holding CKAN dataset>"
  },
  "fields": [
    {
        "id": "<field name>",
        "type": "<field type>"
    }
  ]
}
```

The fields hold the schema of the data to be stored.

This will create a new Timeseries CKAN resource where you can push your data to. 
The new datastore table will have an auto generated column called "autogen_timestamp" that holds the 
timestamp of recorded data. This timestamp information is stored transparently to end users and will be indexed
using Postgres' btree indexing method. The response looks like this:

```json

{
"help": "http://hub.urbanopus.net/api/3/action/help_show?name=datastore_ts_create",
"success": true,
"result": {
"resource": {
"url": "_datastore_only_resource",
"package_id": "<Holding CKAN dataset>",
"name": "<resource name>",
},
"method": "insert",
"resource_id": "<generated resource id>",
"indexes": "autogen_timestamp"
}
}
```

Keep the resource_id so that subsequent data push requests are pushed to the right place.

##Upsert API
* Endpoint: http://hub.urbanopus.net/api/3/action/datastore_ts_upsert
* Required headers:
  + Authorization: \<CKAN user token, found at user page after logged into CKAN>
  + Content: application/json
* Payload: 
```json
{
	"resource_id": "<the id returned in CREATE API>",
	"method": "insert",
	"records": [
             {"field1":"value1", "field2":"value2"}
        ]
}
```

This will write the records to the datastore table with a timestamp automatically inserted by Timeseries API.

## Search API
* Endpoint: http://hub.urbanopus.net/api/3/action/datastore_ts_search
* Required headers:
  + Authorization: \<CKAN user token, found at user page after logged into CKAN>
  + Content: application/json
* Payload: 
```json
{
	"resource_id": "<the id returned in CREATE API>",
	"fromtime": "2016-10-01",
	"totime": "2016-10-03"
}
```

This is special search API provided by Timeseries API in which you can query for data in a specific time range. The format of fromtime and totime parameters should be conformed to ISO8601 standard. 

An extra format of fromtime and totime is also provided for convenience. The format is

```
last <[0-9]+d,[0-9]+h,[0-9]+m,[0-9]+s>
```

For examples:
```
last 1d
last 1d,2h,3m,4s
last 2000m,1d,3s
...
```

The API will calculate the time in ISO8601 format from this custom format by substracting the provided amount of time from the current time in UTC timezone.
