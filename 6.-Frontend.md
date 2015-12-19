Frontend reads data from DB and presents it to the end-user in the web application.
Frontend component is implemented as spring-boot application with following functional parts:
	* Embedded tomcat
	* Spring web, websocker, security and OAuth APIs
	* RestControllers for providing JSON data to the web presentation for different resources (country, currency, transaction)
	* RestController for simulated rate calculator resource
	* Aggregated DAOs
	* User and Role resources and DAOs

![Get transaction sequence](https://github.com/vpugar/mtp/blob/master/doc/draw.io/png/frontend%20-%20sequence.png?raw=true)

![Subscribe on websocket sequence](https://github.com/vpugar/mtp/blob/master/doc/draw.io/png/fontend%20-%20sequence2.png?raw=true)

##Page examples and screenshots

###Transactions page

Displays all transactions stored in Cassandra DB. Uses TransactionResource for getting filtered transactions. TransactionResource uses TransactionDao for filtering functionality. Filtering by date is should be fast because it uses partition and clustering keys for filtering. If other filtering attributes are used then filtering is slower, because all data between dates is loaded in the processor, and then filtered in memory for other filtering attributes. If we need additional performance for filtering other attributes then we need do define and use additional tables for user, country, currency filtering on transaction data.

![Search transactions](https://github.com/vpugar/mtp/blob/master/doc/screenshot/transactions.jpg?raw=true)

###Transaction details page

![Transaction details](https://github.com/vpugar/mtp/blob/master/doc/screenshot/transaction-detail.jpg?raw=true)


###Transactions by status

![Transactions by status](https://github.com/vpugar/mtp/blob/master/doc/screenshot/transactions-by-status.jpg?raw=true)

###Transactions by country

![Transactions by country](https://github.com/vpugar/mtp/blob/master/doc/screenshot/transactions-by-country.jpg?raw=true)
