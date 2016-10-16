# Timeseries datastore for CKAN

Timeseries data is streams of data that is indexed by timestamp, such as sensing data. Current default CKAN Datastore plugin only index data based on an auto-incremental integer with no support for timeseries data. Perceived that timeseries data is an important capability when working with sensor network, a new plugin that supports operations based on timestamp natively would be necessary. Thus, the purpose of this repository.

## Assumption

There might be duplicate timestamps due to many data stream come at the same time. Therefore, another indexing property should be present such as unique stream ID. The data modeling should be made compatible with the original CKAN datastore APIs. Per the original APIs, the term "resource" is used to indicate a stream of data.

## Authentication

A data stream flowing into CKAN needs to be authenticated before being stored in the database. The authentication should be using the CKAN authentication, which is currently token bearing. 

For every datastore API request, an auth token needs to be attached to the request either using HTTP header or query parameter. The token is then authenticated with CKAN user database. This behavior is the same as the current CKAN datastore plugin.

## Data modeling
Reused from the model used in the original CKAN datastore. For example, a thing "A" has three sensors: temperature, humidity and gyroscope. Gyroscope reading has three coordinate: x, y, z. Thing "A" will be modeled as a flat row in the datastore:

`Table "Thing A"`

`Row ID, temperature, humidity, gyro_x, gyro_y, gyro_z, timestamp`

`<system generated>, 22, 88, 1,2,3, <system generated or provided>`

This ensures the compatibility with the original datastore API. However, be advised that two identical data streams coming from two devices should be sent to two different tables. We don't want the case where a user copies code from one device to the other device without modifying the "Thing ID" so the data are messed up with two sources in the same stream.

## Timestamping
The client does not have to include a timestamp in every data record it sent to the CKAN server, the timestamp will be created by the server.

## APIs
API endpoint:

`/datastore_ts`

The APIs should be compatible with original CKAN datastore, so most of the APIs in this page http://docs.ckan.org/en/latest/maintaining/datastore.html#the-datastore-api should be supported and reused. This plugin provides extra APIs that work with timeseries, as bellows:

### Search
In addition to original CKAN Datastore Search API, here adds 3 new parameters:

* fromtime
* totime
* timezone --> this one is in experiment, not available in version 0.0.3

### Create --> this one is in experiment, not available in version 0.0.3
The create API will pay attention to a custom property of resource dictionary: retention period. 
In particular, users can include a desired retention period to the Timeseries-based resource to 
indicate when the old data should be deleted. The default and maximum will be after 7 days or 3 millions of 
record have been stored, which ever come first.

Example resource dict to be created: 
```json
{
	"resource": {
		"package_id": "<id of CKAN data set>",
		"name": "<resource name>",
		"retention": "7days"
	}
}
```

The recognized format of retention property is 
* [1-7]days
* [1-9][0]{0,6}records


