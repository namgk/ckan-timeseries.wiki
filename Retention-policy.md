## Introducing new configuration parameter:

```ckan.datastore_ts.max_resource_size = <number in bytes>```

This configuration tells the maximum size of a timeseries datastore resource

When the resource table size reach this limit, the data will be cleaned. How data is cleaned depends on the retention policy provided by user, defaults to 30% of the maximum allowance, oldest records first.

## Configure retention policy

User can configure how much data will be deleted when the resource reaches its size limit by specifying a metadata parameter "retention" to the resource being created or updated.

Example of such creation is as follow:

```
'resource': {
        'retention': <an integer number between 2 and 98 (% of data be deleted)>,
        'package_id': <some package>,
        'name': <some name>
},
'fields': [...]
```

Should the user choose to include the "retention" metadata parameter, its value needs to meet the requirement above or an ValidationError will be thrown.
