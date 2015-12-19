MTP is simple application that implements one possible way how to process data with todays streaming APIs.
Application is consuming and processing transaction data that is described in Input data chapter.
Application has next components:

1. mtp-client - simulates HTTP sending of transaction payload
1. mtp-consumption - receives HTTP requests from any HTTP client, does basic validation, stores data in Cassandra DB and forwards request over Kafka producer to the processor
1. mtp-processor - has embedded Kafka that receives data from producer, spark streaming job works as consumer that validates additionally transaction and if all is OK aggregates data; aggregated data is stored in Cassandra DB 
1. mtp-frontend - has embedded Tomcat that servers as HTTP server for serving end-user login, and presentation of processed transactions and aggregated data.

![Logical components](https://github.com/vpugar/mtp/blob/master/doc/draw.io/png/application%20components.png?raw=true)
