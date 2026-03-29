## Will it work if I delete a record from a source database?

We configured Kafka Connect to pick up newly inserted records and record updates. As soon as a new record is inserted or an existing record is updated, Kafka Connect notices this change and sends a message to the Kafka topic.

Unfortunately, when using `io.confluent.connect.jdbc.JdbcSourceConnector`(from Confluent Hub), Kafka Connect will not send any messages to the Kafka topic if an existing record is deleted from the database.

This happens because the JDBC Source Connector (from Confluent) works by periodically polling the database for the current state of the data. If you look at the log output of the Kafka Connect worker, you will notice that it is checking the source database table from time to time.

It polls database table, looking for new or updated rows, based on incrementing column(which is `"id"` in my case) or a `timestamp`.

But, if f a record is deleted by some external application, the connector just doesn’t see that row anymore in its next poll.

So, it only knows about rows that exist. But if the row was deleted and disappeared, it cannot detect or report this deletion.

To make Kafka Connect notice when existing record is deleted and report this change to a Kafka topic, you can use a similar connector but from [Debezium](https://debezium.io/documentation/reference/stable/connectors/index.html).

The Debezium connector works differently. It reads the database’s transaction log (like MySQL’s binlog), so it can spot every change-including inserts, updates, and deletions.

When a record is deleted, Debezium creates a special event (called a tombstone event) and it sends it to Kafka, letting consumers know that the record was removed.

## Managing Large Data Loads with Kafka Connect

We now know how to use Source Connector to read data from source database and send it to Kafka. The example that we used was very simple with 1-2 table rows only. But in reality, your database table might have many more rows. Possibly several thousands. So how will Kafka Connect behave in this case? Will it read all of them at once and send to Kafka topic or will it read partially?

Kafka Connect JDBC Source Connector will not read all records at once. Instead, it reads them in smaller chunks, or batches. This is controlled by a configuration option called `batch.max.rows`.

### What is `batch.max.rows`?
- `batch.max.rows` sets the maximum number of rows the connector will fetch from your database in a single poll.

- **By default, this value is 100.** That means, every time the connector queries the database, it will get up to 100 rows and then process them before moving on to the next batch.

This approach helps keep memory usage low and avoids overloading your Kafka Connect worker. If you have 10,000 rows and `batch.max.rows` is set to 100, the connector will make 100 separate queries, each time fetching 100 rows until all records are processed.

### How to update your connector configuration
Below is the original Source Connector configuration that we used previously:

```yml
name=mysql-jdbc-connector
connector.class=io.confluent.connect.jdbc.JdbcSourceConnector
tasks.max=1
connection.url=jdbc:mysql://localhost:3306/users?user=root&password=1234
mode=timestamp+incrementing
timestamp.column.name=last_updated
incrementing.column.name=id
topic.prefix=users-
table.whitelist=users.user_profiles
```

To control how many records are read per poll, just add the `batch.max.rows` property. For example, if you want to fetch 500 rows per poll, update your config like this:

```yml
name=mysql-jdbc-connector
connector.class=io.confluent.connect.jdbc.JdbcSourceConnector
tasks.max=1
connection.url=jdbc:mysql://localhost:3306/users?user=root&password=1234
mode=timestamp+incrementing
timestamp.column.name=last_updated
incrementing.column.name=id
topic.prefix=users-
table.whitelist=users.user_profiles
batch.max.rows=500
```

Now, every time the connector polls the database, it will fetch up to 500 rows instead of the default 100.

### When should you change this value?
- If your system has enough memory and you want to move data faster, you can increase `batch.max.rows`.

- If you notice memory issues or slowdowns, try lowering the value.

That’s it!

Just remember, `batch.max.rows` is the key setting for controlling how much data your Source Connector reads from the database in each poll. Adjust it based on your hardware and how fast you want to move data through Kafka Connect.

### Commands
- `./bin/connect-standalone.sh config/connect-standalone.properties config/mysql-jdbc-connector.properties`
- `./bin/connect-standalone.sh config/connect-standalone.properties config/mysql-jdbc-connector.properties config/postgresql-jdbc-sink-connector.properties`