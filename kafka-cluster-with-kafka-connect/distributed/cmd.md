### Create docker image
`docker build -f dockerfile-kafka-connect -t kafka-connect-with-plugins:1.0.0 .`

### Run Kafka Connect worker 1 in Docker container
`docker run --env-file environment.env --name kafka-connect-worker-1 -e CONNECT_REST_ADVERTISED_HOST_NAME=127.0.0.1 -e CONNECT_REST_ADVERTISED_PORT=8083 -p 8083:8083 kafka-connect-with-plugins:1.0.0`

### Run Kafka Connect worker 2 in Docker container
`docker run --env-file environment.env --name kafka-connect-worker-2 -e CONNECT_REST_ADVERTISED_HOST_NAME=127.0.0.1 -e CONNECT_REST_ADVERTISED_PORT=8085 -p 8085:8083 kafka-connect-with-plugins:1.0.0`