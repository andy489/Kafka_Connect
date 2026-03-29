### Creates and starts a new container from a MySQL DB image
`docker run --name mysql-kafka -e MYSQL_ROOT_PASSWORD=1234 -p 3306:3306 -d mysql:latest`

### Open MySQL command-line client (shell) directly inside the running Docker container
`docker exec -it mysql-kafka mysql -u root -p`
> 1234

### Open MySQL command-line client from docker desktop (Container -> Exec)
`mysql -u root -p`
> 1234 

```sql 
CREATE DATABASE users;
USE users;

CREATE TABLE user_profiles (
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    last_updated TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

INSERT INTO user_profiles (first_name, last_name) VALUES ('Andrey', 'stoev');

SELECT * FROM user_profiles;

UPDATE user_profiles SET last_name='Stoev' WHERE id=1;

SELECT * FROM user_profiles;
```

### Additional
`quit` - quit mysql
`docker rm -f mysql-kafka` - remove docker container