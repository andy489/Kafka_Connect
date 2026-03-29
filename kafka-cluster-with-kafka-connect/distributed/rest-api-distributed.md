### Deploy source connector
```bash
curl -X POST http://localhost:8083/connectors \
  -H "Content-Type: application/json" \
  -d @connector-config.json
```

**connector-config.json:**
```json
{
  "name": "mysql_source_user_profiles",
  "config": {
    "connector.class": "io.confluent.connect.jdbc.JdbcSourceConnector",
    "connection.url": "jdbc:mysql://host.docker.internal:3306/users",
    "connection.user": "root",
    "connection.password": "1234",
    "table.whitelist": "users.user_profiles",
    "mode": "timestamp+incrementing",
    "timestamp.column.name": "last_updated",
    "incrementing.column.name": "id",
    "topic.prefix": "users_"
  }
}
```

### Deploy sink connector
```bash
curl -X POST http://localhost:8084/connectors \
  -H "Content-Type: application/json" \
  -d @connector-config.json
```

**connector-config.json:**
```json
{
  "name": "postgresql-jdbc-sink-connector",
  "config": {
    "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
    "tasks.max": "1",
    "topics": "users_user_profiles",
    "connection.url": "jdbc:postgresql://host.docker.internal:5432/users?user=postgres&password=1234",
    "insert.mode": "upsert",
    "pk.mode": "record_value",
    "pk.fields": "id",
    "table.name.format": "user_profiles"
  }
}
```

### Get list of deployed connectors
```bash
curl -X GET http://localhost:8083/connectors | json_pp
```

### Get connector config details
```bash
curl -X GET http://localhost:8083/connectors/mysql_source_user_profiles/config
```

### Get connector status
```bash
curl -X GET http://localhost:8083/connectors/mysql_source_user_profiles/status
```

### Pause connector
```bash
curl -X PUT http://localhost:8083/connectors/mysql_source_user_profiles/pause
```

### Resume connector
```bash
curl -X PUT http://localhost:8083/connectors/mysql_source_user_profiles/resume
```

### Update connector
```bash
curl -X PUT http://localhost:8083/connectors/mysql_source_user_profiles/config \
  -H "Content-Type: application/json" \
  -d @connector-config.json
```

**connector-config.json:**
```json
{
    "connector.class": "io.confluent.connect.jdbc.JdbcSourceConnector",
    "mode": "timestamp+incrementing",
    "timestamp.column.name": "last_updated",
    "incrementing.column.name": "id",
    "topic.prefix": "app_users_",  
    "connection.password": "1234",
    "connection.user": "root",
    "name": "mysql_source_user_profiles",
    "connection.url": "jdbc:mysql://host.docker.internal:3306/users",
    "table.whitelist": "users.user_profiles"
}
```

### Delete connector
```bash
curl -X DELETE http://localhost:8083/connectors/postgresql-jdbc-sink-connector
```