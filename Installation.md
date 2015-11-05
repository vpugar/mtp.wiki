# Prerequisites
* Java 8
`add-apt-repository ppa:webupd8team/java \
 && apt-get -q update \
 && apt-get --force-yes -y -qq upgrade \
 && echo debconf shared/accepted-oracle-license-v1-1 select true | debconf-set-selections \
 && apt-get --force-yes -y -qq install oracle-java8-installer \
 && apt-get clean`
* bower (or remove line: `processResources.dependsOn 'bower'` in mtp-frontend/build.gradle)
`apt-get install git` - if missing
`apt-get install node`
`apt-get install npm`
`npm install -g bower`

# Build
./gradlew clean distZip