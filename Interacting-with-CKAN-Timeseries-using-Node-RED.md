
# Interacting with CKAN Timeseries using Node-RED

<https://fred.sensetecnic.com>

There is a set of Node RED nodes that are developed for interacting with CKAN Timeseries API. Detail documentation of these nodes can be found at <https://github.com/namgk/node-red-contrib-ckants>

## A flow that collect data from one source and push to CKAN datastore via Timeseries API.

![](https://snag.gy/4fUa0R.jpg)

The data in this example is locations of all idle EVO Cars from EVO Car Share program in BC Vancouver, Canada.

It periodically fetch data from EVO API during the day time period and write data to CKAN using Timeseries' upsert API.

Here is the content of the "Post data":

```
cars = msg.payload.data
cars.map(function(car){
    delete car.Id
    delete car.Plate
})
msg.payload = cars

return msg;
```

Basically it map response from Evo API to a payload that CkanTS Insert node can use to push data to CKAN.

## A flow that make use of the data from CKAN Timeseries

![](https://snag.gy/iV8mof.jpg)

This flow provides a web interface that displays a map where Vancouver buses are going. It uses two WebSocket nodes to send data (lower right corner) and receive commands (lower left corner) to and from the web interface. 

There are two commands that can be sent from the web interface: get all the data in the last few minutes and get all data in the last 1 days. The first command is used to display up to date location of all buses on the map. The second command asks the server to query data from the last 1 days to be displayed as an animated map to show how locations of buses were changed. 

Outputs of the "Last day" node is an array of queries to CkanTS Search node that searches for data from the last  days. The queries are crafted so that they only query for a window of 6 minutes, once per hour.

"Last day" node:

```javascript
var fromtime = 24*60;// last 24 h
// create a list of queries that have 
//fromtime and to time shifted by 1h

var msgList = []

// in every hour, grap data in a 6-min window
while (fromtime > 0){
    var aMsg = {
        limit: 700,
        fromtime: 'last ' + fromtime + 'm',
        totime: 'last ' + (fromtime - 6) + 'm'
    }
    msgList.push({payload: aMsg})
    // advancing to the next hour
    fromtime = fromtime - 60
}

return [msgList];
```

The web interface looks like this:

![](https://snag.gy/1xJdiS.jpg)