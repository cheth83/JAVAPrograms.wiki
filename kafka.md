### What is Kafka?
**Kafka is a distributed messaging system**, designed to move data at high volumes. <br>
* High throughput <br>
* Horizontally scalable <br>
* Reliable & durable <br>
* Loosely coupled Producers & consumers <br>
* Flexible publish-subscribe semantics <br>
* Distributed commit log

### Why Kafka was required?
* Before Kafka, high volume data movement was done through below techniques but wasn’t enough. <br>
* Database replication <br>
* Log shipping <br>
* Extract, Transform & Load (ETL) <br>
* Messaging - Limited scalability, Small messages, Requires rapid consumption, Not fault-tolerant (application) <br>
* Custom middleware magic - increasingly complex, Deceiving, Consistency concerns, Potentially expensive. <br>

### Apache Kafka Architecure
Producer -> TOPIC -> Consumer <br>
**Broker**: Kafka keeps and maintains TOPICs in Broker. Broker is a S/W process/executable/daemon service runs in physical/virtual machine. Broker has access to resources in the machine ex: file system which it uses to store messages.
More than one broker can be run in a single machine but each should have unique settings. <br>
**Cluster**: grouping of multiple brokers. <br>
**Apache zookeeper**:  manages distributed system/cluster (in Kafka, zookeeper manages multiple brokers as one cluster). <br>
Centralised service for maintaining metadata (configuration information, health status, group membership, etc) about a cluster of distributed nodes <br>
**TOPICS**<br>  
* Partitions
* Message Retention Policy
* Consumer Offset
* Replication factor
* In-sync repllica

**Producer**<br>
a

**Consumer**<br>
a

### Distributed system
Collection of resources that are instructed to achieve a specific goal. <br>
Consist of multiple workers/nodes, Coordination among workers/nodes to ensure consistency & progress towards a common goal is required. <br>
Each nodes communicates with other nodes through messages. <br>
Controller does Election - leader is elected and leader maintains attendance, work items, status, etc. <br>
other keywords of distributed systems: quorum, consensus/gossip protocol among nodes. <br>
To achieve data redundancy (reliability), data is saved in multiple nodes. In Kafka term it’s called Replication factor. <br>


### Commands
**Kafka installed from Homebrew** <br>
`zookeeper-server-start /usr/local/opt/kafka/libexec/config/zookeeper.properties` <br>
`kafka-server-start /usr/local/opt/kafka/libexec/config/server.properties` <br>
**To start kafka connect couchbase** <br>
`cd $KAFKA_CONNECT_COUCHBASE_HOME` <br>
`env CLASSPATH=lib/\* /usr/local/opt/kafka/bin/connect-standalone /usr/local/opt/kafka/libexec/config/connect-standalone.properties etc/quickstart-couchbase-source.properties` <br>
<br>

**To start the Kafka environment**, Go to Kafka installation directory  
Start the ZooKeeper service `$ bin/zookeeper-server-start.sh config/zookeeper.properties`  
To test zookeeper is working or not `telnet localhost 2181`  
Start the Kafka broker service `$ bin/kafka-server-start.sh config/server.properties`  

`kafka-console-consumer.sh --bootstrap-server server_name:port,server_name:port,server_name:9092 --topic topic_name --from-beginning` To view messages in kafka topic  

`kafka-topics.sh --zookeeper server_name:port,server_name:port,server_name:2181 --list` To list all topics in kafka cluster  

`kafka-topics.sh --create --zookeeper server_name:port,server_name:port,server_name:2181 --replication-factor 2 --partitions 6 --topic topic_name` To create topic in kafka cluster  

**To start/stop/restart Kafka**  
`systemctl status kafka`  
`systemctl start kafka`  
`systemctl stop kafka`  
`systemctl restart kafka`  

**To start/stop/restart Kafka Connect**  
`systemctl enable kafkaconnect.service`  
`systemctl startkafkaconnect.service`  
`systemctl stopkafkaconnect.service`  
`systemctl restartkafkaconnect.service`

**test**  
systemctl enable kafkaconnect.service  
systemctl startkafkaconnect.service  
systemctl stopkafkaconnect.service  
systemctl restartkafkaconnect.service  
