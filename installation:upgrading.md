# Upgrading ksqlDB

**IMPORTANT**: Do not upgrade existing ksqlDB installations in-place

## Why does ksqlDB not currently support in-place upgrades?

Past releases of KSQL were backwards compatible. However, there was a cost to this backwards compatibility: progress was slower and the code base incurred increased complexity.  ksqlDB is a young product and we're wanting to move fast, so have decided to choose speed of development over strong backwards compatibility guarantees for a few released. 

Until version 1.0 of ksqlDB, each minor release will potentially have breaking changes in it that mean you can not simply update the ksqlDB binaries and restart the server(s).

The data models and binary formats used within ksqlDB are in flux. This means data local to each ksql node and stored centrally within internal Kafka topics may not be compatible with the new version you are trying to deploy. 

### Should I upgrade?

It's great that you're interested in trying out the new features and fixes that new version of ksqlDB bring. However, before rushing off to upgrade all your ksqlDB clusters ask yourself the question "do I need to upgrade _this_ cluster"? 

If you're running ksqlDB in production and you don't yet need the features or fixes the new version brings, then consider delaying any upgrade until either another release has features or fixes you need, or until ksqlDB reaches version 1.0 and therefore promises backwards compatibility.

## How to upgrade

Upgrading a cluster involves leaving the old cluster running on the old version, bringing up a new cluster on the new version, porting across your database schema and finally thinking about your data.

### Porting the database schema

To port your database schema from one cluster to another you need to recreate all the streams, tables and types in the source cluster.  This is currently a manual process, until support is added to [dump the schema](https://github.com/confluentinc/ksql/issues/4529).

The recommended process it to:

**Note: you can use the [`SPOOL`](https://github.com/confluentinc/ksql/blob/master/docs-md/developer-guide/ksqldb-reference/spool.md) command to capture the output of the commands you run in the CLI to a file.**

1. Capture streams SQL:
  1. Run `list streams extended;` to list all of the streams.
  1. Grab the SQL statement that created each stream from the output, ignoring `KSQL_PROCESSING_LOG`.
1. Capture tables SQL:
  1. Run `list tables extended;` to list all of the tables. 
  1. Grab the SQL statement that created each table from the output.
1. Capture custom types SQL:
  1. Run `list types;` to list all of the custom types.
  1. Convert the output into `CREATE TYPE <name> AS <schema>` syntax by grabbing the name from the first column and the schema from the second column of the output.
1. Order by dependency:  you'll now have the list of SQL statements to rebuild the schema, but they are not yet ordered in terms of dependencies. You will need to reorder the statements to ensure each statement come after any other statements it depends on.
1. Update the script to take into account any changes in syntax or functionality between the old and new clusters. The release notes can help here.  It can also be useful to have a test ksqlDB cluster, pointing to a different test Kafka cluster, where you can try running the script to get feedback on any errors.  Note: you may want to temporarily add `PARTITIONS=1` to the `WITH` clause of any `CREATE TABLE` or `CREATE STREAM` command, so that the command will run without requiring you to first create the necessary topics in the test Kafka cluster.
1. Stop the old cluster: if you do not do so then both the old and new cluster will be publishing to sink topics, resulting in undefined behaviour.
1. Build the schema in the new instance. Now you have the SQL file you can run this against the new cluster to build a copy of the schema.  This is best achieved with the [`RUN SCRIPT`](https://github.com/confluentinc/ksql/blob/master/docs-md/developer-guide/ksqldb-reference/run-script.md) command, which takes a SQL file as an input.

### Rebuilding state

Porting the database schema to the new cluster will cause ksqlDB to start processing data. As this is a new cluster it will start processing all data from the start, i.e. it will likely be processing data the old cluster has already processed.

**IMPORTANT**: while ksqlDB is processing historic data it will output historic results to sink topics. Such historic results _may_ cause issues with downstream consumers of these data. The historic results will be correctly timestamped, allowing well behaved consumers to correctly process or ignore the historic results.

**NOTE**: source data that the old cluster processed may not longer be available in Kafka for the new cluster to process, e.g. topics with limited retention.  It is therefore possible for the new cluster to have different results to the old.

It is possible to monitor how far behind the processing is through JMX. Monitor the `kafka.consumer/consumer-fetch-manager-metrics/<consumer-name>/records-lag-max` metrics to observe the new nodes processing the historic data.

### Destroy the old cluster

Once you're happy with your new cluster you can destroy the old one using the [terminate endpoint](https://github.com/confluentinc/ksql/blob/b13e02d54c0aa79fc5cd924ebca2c7a5ef391abf/docs-md/developer-guide/ksqldb-rest-api/terminate-endpoint.md).  This will stop all processing and delete any internal topics in Kafka.