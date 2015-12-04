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
+ `./gradlew clean distZip`

# Installation
From 
* mtp-client/build/distributions/mtp-client-0.1.0.zip,
* mtp-consumption/build/distributions/mtp-consumption-0.1.0.zip,
* mtp-processor/build/distributions/mtp-processor-0.1.0.zip,
* mtp-frontend/build/distributions/mtp-frontend-0.1.0.zip
copy files in a working directory. Unzip files in a working directory.

# Run




TODO