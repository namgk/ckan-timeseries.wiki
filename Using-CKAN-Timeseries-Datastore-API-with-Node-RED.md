This tutorial walks you through how to interact with CKAN Timeseries API and how to use Node-RED to create a simple application using the API.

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

# Interacting with CKAN Timeseries using Node-RED

<fred.sensetecnic.com>

## A flow that collect data from one source and push to CKAN datastore via Timeseries API.

![](https://snag.gy/Su7fBj.jpg)

The data in this example is locations of all idle EVO Cars from EVO Car Share program in BC Vancouver, Canada.

It periodically fetch data from EVO API during the day time period and write data to CKAN using Timeseries' upsert API.

Here is the content of the "Post data":

```
msg.payload = {
  "resource_id": "<resource id>",
  "records": cars,
  "method":"insert"
};
```

Basically it craft a payload for the Upsert API.

CKAN Auth holds the headers requirement:

```
msg.headers = {
    "Authorization": "<CKAN user token>",
    "Content-Type": "application/json"
}
return msg;
```

And upsert http node is a POST http to the Upsert API endpoint.

## A flow that make use of the data from CKAN Timeseries

![](https://snag.gy/qhTNfz.jpg)

This flow provides a web interface for client that displays a map where EVO Cars are nailed in clusters. It uses two WebSocket nodes to send data (lower right corner) and receive commands (lower left corner) to and from the web interface. 

There are two commands can be sent from the web interface: get all the data in the last 2 minutes and get all data in the last 1 days. The first command is used to display up to date location of all EVO cars on the map. The second command asks the server to query data from the last 1 days to be displayed as an animated map to show how locations of cars were changed. 

Outputs of the "Last day" node is an array of queries to CKAN Timeseries API that search for data from the last two days. The queries are crafted so that they only query for a window of 2 minutes, once per hour.

"Last day" node:

```javascript
var fromtime = 24*60;// last 24 h
// create a list of queries that have fromtime and to time shifting by 1h
var msgList = []

while (fromtime > 60){
    var aMsg = {
        resource_id: "<resource id>", 
        limit: 700,
        fromtime: 'last ' + fromtime + 'm',
        totime: 'last ' + (fromtime - 2) + 'm'
    }
    msgList.push({payload: aMsg})
    fromtime = fromtime - 60// advancing to the next hour
}
return [msgList];
```
The first subflow, "GET /" serves the web interface. This "GET /" node also trigger a search query on CKAN Timeseries API to get all the data in the last 2 minutes in order to be displayed on the map. These data will be communicated to the web page via the WebSocket node on the lower right corner.

![](https://snag.gy/sM6R8i.jpg)

The second subflow carries out a search from Timeseries API

![](https://snag.gy/yJI3F4.jpg)

The web interface looks like this:

![](https://snag.gy/54u1i8.jpg)