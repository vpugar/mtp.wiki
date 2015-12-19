Processor receives data from consumption component, then process and stores data with Spark streaming API.
Processor component is implemented as spring-boot application with following functional parts:
* EmbeddedKafka - transaction broker that receives new transactions from consumption producers
* KafkaStreamingActor - uses spark streaming API to consume transactions from Kafka, validates transactions, and stores transactions in Cassandra with  Spark Cassandra Connector, also aggregates all transactions and stores data in DB

![Processor sequence](https://github.com/vpugar/mtp/blob/master/doc/draw.io/png/producer%20sequece.png?raw=true)