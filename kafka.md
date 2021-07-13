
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
