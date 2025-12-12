# Order Processing System with Kafka Event-Driven Microservices

### Setup Kafka on Podman

```
# Create a network
podman network create kafkanet
```

```
# Run Kafka 4.1.0 in KRaft mode
podman run -it --rm \
  --network kafkanet \
  --name kafkaserver \
  --hostname kafkaserver \
  -p 9092:9092 -p 9093:9093 \
  -e KAFKA_NODE_ID=1 \
  -e KAFKA_PROCESS_ROLES=broker,controller \
  -e KAFKA_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 \
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://kafkaserver:9092 \
  -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT \
  -e KAFKA_CONTROLLER_QUORUM_VOTERS=1@kafkaserver:9093 \
  -e KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
  -e KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=1 \
  -e KAFKA_TRANSACTION_STATE_LOG_MIN_ISR=1 \
  docker.io/apache/kafka:4.1.0

```

### Verify Kafka is working

#### Create a topic (inside Kafka container)
```
podman exec -it kafkaserver kafka-topics.sh --create \
  --topic orders \
  --bootstrap-server localhost:9092 \
  --replication-factor 1 --partitions 1
```

#### List topics
```
podman exec -it kafkaserver kafka-topics.sh --list --bootstrap-server localhost:9092
```

or - if on windows and using git-bash Use sh -c "..." prevents Git Bash from rewriting paths.

#### Create a topic
```
podman exec -it kafkaserver sh -c "/opt/kafka/bin/kafka-topics.sh --create \
  --topic orders \
  --bootstrap-server localhost:9092 \
  --replication-factor 1 \
  --partitions 1"
```
#### Produce message to the orders topic
```
podman exec -it kafkaserver sh -c "/opt/kafka/bin/kafka-console-consumer.sh \
  --topic orders --bootstrap-server localhost:9092 --from-beginning"
```
Add a new message 

#### Consume Message
```
podman exec -it kafkaserver sh -c "/opt/kafka/bin/kafka-console-consumer.sh \
  --topic orders --bootstrap-server localhost:9092 --from-beginning"
```

Verify if the message is available

### Kafka UI (Provectus) Setup for Podman

#### Run Kafka UI
```
podman run -d --name kafka-ui \
  --network kafkanet \
  -p 8080:8080 \
  -e KAFKA_CLUSTERS_0_NAME=local \
  -e KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=kafkaserver:9092 \
  docker.io/provectuslabs/kafka-ui:latest
```

Check if the Kafka UI is up and running. Try accessing it using `http://localhost:8080`

#### Verify UI connectivity

Go to > ` Cluster -> local -> orders -> Messages `
We should be able to see the message produces earlier