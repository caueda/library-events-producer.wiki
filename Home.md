## Working with Kafka
This is a project to demonstrate how to use Kafka with Spring Boot.
### Start Kafka with three brokers/servers
- First go to the bin directory of the Kafka installation
- Start Zookeeper: 
```
./zookeeper-server-start.sh ../config/zookeeper.properties
```
- Start server: 
```
./kafka-server-start.sh ../config/server.properties
```
- Start server1: 
```
./kafka-server-start.sh ../config/server1.properties
```
- Start server2: 
```
./kafka-server-start.sh ../config/server2.properties
```
- Starting Kafka Console Consumer in order to see the messages arriving
```
./kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic library-events
```
