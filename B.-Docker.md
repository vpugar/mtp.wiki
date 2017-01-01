## Description
There are two main images mtp-build and mtp-data that are build from:
* _$SRC_HOME/mtp/Dockerfile_mtp-build_ - based on jdk8 ubuntu docker image that uses mtp submodules to build all artifacts needed for running all mtp parts
* _$SRC_HOME/mtp/Dockerfile_mtp-data_ - based on cassandra docker image that uses cqlsh and spark to build cassandra instance that is needed for mtp submodules running.

During build process data in cassandra is stored on docker named volume called _mtp-data_

After build of main two images, we use _$SRC_HOME/mtp/docker-compose/docker-compose.yml_ and _$SRC_HOME/mtp/docker-compose/Dockerfile_mtp-module_ to define running environment.
Exposed to host are ports: 8080 and 9090.
Use 8080 to open pages, for example URL: _http://localhost:8080/_ (u/p: demo/demo123)

## Build and Startup

Build basic images:
* `cd $SRC_HOME/mtp/docker-compose`
* `./build-images.sh`

After build that takes some time result are two images: 
* mtp-build:0.5 and 
* mtp-data:0.5 

Images must be visible in the result of the command `docker images`.

To start all containers:
* `cd $SRC_HOME/mtp/docker-compose`
* `./start-compose.sh`


## Environment
Tested on:
* docker v1.12.5
* docker-compose v1.9.0