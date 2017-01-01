## Description
There are two main images mtp-build and mtp-data that are build from:
* **Dockerfile_mtp-build** - based on jdk8 ubuntu docker image that uses mtp submodules to build all artifacts needed for running all mtp parts
* **Dockerfile_mtp-data** - based on cassandra docker image that uses cqlsh and spark to build cassandra instance that is needed for mtp submodules running.

During build process data in cassandra is stored on docker named volume called _mtp-data_

After build process docker-compose.yml and Dockerfile_mtp-module define running environment of the mtp project.


## Build and Startup

Build basic images:
`cd $SRC_HOME/mtp/docker-compose`
`./build-images.sh`
After build that takes some time result is two images: mtp-build:0.5 and mtp-data:0.5 (this must be visible in the result of the command _docker images_)

`./start-compose.sh`


## Environment

