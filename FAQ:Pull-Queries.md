## Why do my pull queries not include a ROWTIME column?

### Example

```sql
-- Given an example source:
CREATE STREAM INPUT (ID INT) WITH (KAFKA_TOPIC='input', VALUE_FORMAT='JSON', PARTITIONS=1);

-- Given an example aggregate table:
CREATE TABLE OUTPUT AS SELECT COUNT(1) AS COUNT FROM INPUT GROUP BY ID;

-- Given running a push query in a different window:
SELECT * FROM OUTPUT EMIT CHANGES LIMIT 2;

-- When: Inject some data:
INSERT INTO INPUT (ID) VALUES (42);
INSERT INTO INPUT (ID) VALUES (42);

-- Then you'll see the row output by the push query, and it will include ROWTIME:
+---------------+-------+-------+
|ROWTIME        |ROWKEY |COUNT  |
+---------------+-------+-------+
|1571769443063  |42     |1      |
|1571769543463  |42     |1      |

-- However, if you then issue a pull query no ROWTIME is returned:
SELECT * FROM OUTPUT WHERE ROWKEY='42';
 ROWKEY STRING KEY | COUNT BIGINT 
 42                | 2   
```

You may be left wondering _why_ ROWTIME is not being returned by the pull query?

### Answer

The ROWTIME that is output for a push query is the event time of the event that caused the state of the table to change and a message to be output to `OUTPUT`, i.e. the `ROWTIME` we see is the `ROWTIME` from the rows we inserted into the `INPUT` stream.

However, when we issue a pull query we are asking for the current state of the row in the aggregate table. There is no source event, like we have with push queries, from which to derive a `ROWTIME`.  Hence, pull query results do not include a `ROWTIME` column, by default.

If you require a `ROWTIME` then you need to think _which_ `ROWTIME` do you need? Remember, the table is potentially aggregating multiple source rows into a single row in the table. Which source row's `ROWTIME` do you need? Once this decision is made the appropriate `ROWTIME` can be captured within the aggregate queries definition, NB `ROWTIME` is a reserved column name, so you'll need to give it another name:

```sql
-- We can change the OUTPUT table definition to include the ROWTIME we need:
-- Note: you'll need to terminate the old query and drop the old OUTPUT table def first
CREATE TABLE OUTPUT AS SELECT MAX(ROWTIME) AS MAX_TIME, COUNT(1) AS COUNT FROM INPUT GROUP BY ID;

-- Inject some data:
INSERT INTO INPUT (ID) VALUES (42);
INSERT INTO INPUT (ID) VALUES (42);

-- And then pull queries will return this:
SELECT * FROM OUTPUT WHERE ROWKEY='42';
 ROWKEY STRING KEY | MAX_TIME BIGINT | COUNT BIGINT 
 42                | 1571772033364   | 2  
```