## Quiz 1: Kafka Connect and its Core Components

### Question 1:
**What is Kafka Connect?**

- [ ] A stream processing library used for complex event procvessing  
- [x] A framework to move data into and out of Apache Kafka using connectors  
- [ ] A command-line tool to manage Kafka broker settings  

> **📘**  
> Kafka Connect is designed to make it easy to stream data into and out of Kafka. It uses connectors for different data systems and handles scalability, fault tolerance, and offset management.

### Question 2:
**When should you use Kafka Connect?**

- [ ] When you need to build a web application using Kafka  
- [ ] When you want to write custom consumer code for consuming Kafka topics
- [x] When you want to integrate Kafka with external systems like database or message queues  

> **📘**  
> Kafka Connect is the right tool when you need to connect Kafka with external systems like PostgreSQL, MongoDB, Elasticsearch, or JDBC sources.

### Question 3:
**What is the main difference between a Source Connector and a Sink Connector?**

- [x] Source connectors pull data into Kafka, while sink connectors push data out of Kafka  
- [ ] Sink connectors are only in standalone mode
- [ ] Source connectors require a Kafka topic, but sink connectors do not

> **📘**  
> Source connectors are used to bring data from external systems to Kafka, while sink connectors send data from Kafka to external systems.

### Question 4:
**What is a Kafka Connect “task”?**

- [ ] A lightweight wrapper around Kafka Streams
- [x] A unit of work that performs data movement within a connector
- [ ] A configuration script for deploying connectors

> **📘**  
> Each connector can have one or more tasks. Each task handles part of the work of reading or writing data to the external system.

### Question 5:
**What is a Kafka Connect worker?**

- [ ] A Kafka broker that manages producers and consumers
- [x] A process that runs connectors and tasks in Kafka Connect
- [ ] A background thread inside a connector used to pull data

> **📘**  
> A worker is the core process in Kafka Connect that runs connector instances and their tasks. It can run in standalone or distributed mode and is responsible for executing the actual data movement logic.

## Quiz 2: Kafka Connect Distributed Mode

### Question 1:
**What is the main difference between Standalone and Distributed mode in Kafka Connect?**

- [x] Standalone mode uses a single process, while Distributed mode uses a group of worker nodes
- [ ] Distributed mode does not support offset storage
- [ ] Standalone mode is faster and preferred for production workloads

> **📘**  
> In standalone mode, one process handles all tasks and connectors. In distributed mode, multiple workers share the load, support fault tolerance, and are better for production.

### Question 2:
**What happens if a Kafka Connect worker fails in Distributed mode?**

- [ ] All tasks are lost and must be restarted manually
- [x] The tasks from the failed worker are automatically rebalanced across the remaining workers
- [ ] Kafka brokers will automatically restart the failed worker

> **📘**  
> In distribution mode, if a worker goes down, Kafka Connect rebalances the connectors and tasks to other available workers. This happens automatically using the internal config and status topics.

### Question 3:
**How do Kafka Connect workers share connector configuration and task status in Distributed mode?**

- [ ] They store this information in memory and sync on startup
- [x] They use special Kafka topics to store and read shared data
- [ ] Each worker keeps a local file that contains all configs and status info

> **📘**  
> In distributed mode, workers use Kafka topics to store connector configs, offsets, and task status. These internal topics allow all workers to stay in sync and recover from failures.

### Question 4:
**Where are offsets stored in Standalone mode?**

- [ ] In an internal Kafka topic
- [x] In a file on the local filesystem
- [ ] In a separate offset database

> **📘**  
> Standalone mode writes offsets to a local file on the disk. You configure the file path in the worker configuration.

### Question 5:
**What is the role of the internal `consumer_offsets` topic in Kafka Connect?**

- [ ] To store the messages that connectors write into Kafka
- [x] To store Kafka consumer group offsets, including Kafka Connect's internal tracking
- [ ] To store log files for the Kafka Connect REST API

> **📘**  
> The `consumer_offsets` topic is a core Kafka topic that stores committed offsets for all Kafka consumers, including those used by Kafka Connect.
