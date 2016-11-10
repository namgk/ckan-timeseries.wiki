## New configuration on resource size limit
The time series datastore resource keep expanding, unlike the original datastore. Thus, there should be a configuration to limit the maximum size of a resource table. When such configuration is not set, a default limit should be applied (e.g 500MB).

## Caching the size of resource tables
The size of datastore table can be determined by:

```pg_relation_size("<table name>")```

This can be embedded into _table_metadata view, which is created when the plugin is executed.

## Enforcing size limit
Once we have these information, there should be a check, either periodically or whenever an insert is requested, to make sure table size does not exceed the configured allowance.

If it is checked whenever an insert is requested, insert performance could be degraded

## Retention policy
Users should be able to choose what data to keep (e.g 1 week of data) when resource size reaches its limit. 

When it reaches the limit, old data will be cleared