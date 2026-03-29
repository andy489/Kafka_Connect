### Run kafka on docker
`docker compose -f docker-compose-kafka-cluster-confluent.yml --env-file environment.env up`

## Check image (from where apache kafka is installed: ~/kafka/bin)

### Create new kafka topic
`./kafka-topics.sh --create --topic topic1 --partitions 3 --replication-factor 3 --bootstrap-server localhost:9092`

### Describe topic
`./kafka-topics.sh --describe --topic topic1 --bootstrap-server localhost:9094`