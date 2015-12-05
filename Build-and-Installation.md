# Prerequisites
## Java 8
+ `sudo add-apt-repository ppa:webupd8team/java \
 && sudo apt-get -q update \
 && sudo apt-get --force-yes -y -qq upgrade \
 && sudo echo debconf shared/accepted-oracle-license-v1-1 select true | debconf-set-selections \
 && sudo apt-get --force-yes -y -qq install oracle-java8-installer \
 && sudo apt-get clean`

## nodejs
+ `sudo apt-get install git` - if missing
+ `sudo apt-get remove node` (remove Amateur Packet Radio Node program, if exists)
+ `sudo add-apt-repository ppa:chris-lea/node.js`
+ `sudo apt-get update`
+ `sudo apt-get install nodejs`
+ `sudo npm cache clean -f`

## bower
+ `npm install bower -g`

## grunt
+ `npm install grunt-cli -g `

## Cassandra
+ `wget http://downloads.datastax.com/community/dsc-cassandra-2.1.11-bin.tar.gz`
+ see [installTarball](http://docs.datastax.com/en/cassandra/2.2/cassandra/install/installTarball.html)
+ see [configTOC](http://docs.datastax.com/en/cassandra/2.2/cassandra/configuration/configTOC.html)
+ see [referenceStart](http://docs.datastax.com/en/cassandra/2.2/cassandra/initialize/referenceStartCprocess.html)

# Build
+ `cd $SRC_HOME`
+ `git clone https://github.com/vpugar/mtp.git`
+ `cd $SRC_HOME/mtp/mtp-frontend`
+ `npm install`
+ `bower install`
+ `grunt build`
+ `cd $SRC_HOME/mtp/`
+ `./gradlew clean distZip`

# Installation
## Applications
* `cd $WORK_HOME`
* `gunzip $SRC_HOME/mtp-client/build/distributions/mtp-client-0.3.0.zip`
* `gunzip $SRC_HOME/mtp-consumption/build/distributions/mtp-consumption-0.3.0.zip`
* `gunzip $SRC_HOME/mtp-processor/build/distributions/mtp-processor-0.3.0.zip`
* `gunzip $SRC_HOME/mtp-frontend/build/distributions/mtp-frontend-0.3.0.zip`
## Database


# Running
## Running in debug mode
* `cd $WORK_HOME`
* `nohup ./mtp-processor-0.3.0/bin/mtp-processor`
* `nohup ./mtp-consumption-0.3.0/bin/mtp-consumption`
* `nohup ./mtp-frontend-0.3.0/bin/mtp-frontend`
* `nohup ./mtp-client-0.3.0/bin/mtp-client --url http://localhost:9090/transactions --repeatCount 100000 --pauseMs 5000 &`

## Running in prod mode
* `cd $WORK_HOME`
* `export SPRING_PROFILES_ACTIVE=prod` or use command line arguments `--spring.profiles.active=prod`
* `nohup ./mtp-processor-0.3.0/bin/mtp-processor`
* `nohup ./mtp-consumption-0.3.0/bin/mtp-consumption`
* `nohup ./mtp-frontend-0.3.0/bin/mtp-frontend`
* `nohup ./mtp-client-0.3.0/bin/mtp-client --url http://localhost:9090/transactions --repeatCount 100000 --pauseMs 5000 &`
