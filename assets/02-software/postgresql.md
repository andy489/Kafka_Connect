### Creates and starts a new container from a PostgreSQL DB image
`docker run --name postgres-kafka -e POSTGRES_PASSWORD=1234 -p 5435:5435 -d postgres:latest`

### Check if container is running
`docker ps`

### Open PostgreSQL command-line client (shell) directly inside the running Docker container
`docker exec -it postgres-kafka psql -U postgres`
> 1234

```sql 
CREATE DATABASE users;
\c users

CREATE TABLE user_profiles (
    id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO user_profiles (first_name, last_name) VALUES ('Andrey', 'stoev');

SELECT * FROM user_profiles;

UPDATE user_profiles SET last_name='Stoev' WHERE id=1;

SELECT * FROM user_profiles;

UPDATE user_profiles SET last_name='Stoev', last_updated=CURRENT_TIMESTAMP where id=1;
```

### Additional
`quit` - quit postgres
`docker rm -f postgres-kafka` - remove docker container