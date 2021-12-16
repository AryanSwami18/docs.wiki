# Building Strimzi Kafka Bridge


**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

The instructions provided below specify the steps to build or install Strimzi Kafka Bridge 0.20.2 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.2, 8.3, 8.4)
* SLES (12 SP5, 15 SP2, 15 SP3)
* Ubuntu (18.04, 20.04, 21.04)

The binary for Strimzi Kafka Bridge (kafka-bridge-0.20.2.tar.gz) can be downloaded from [here](https://github.com/strimzi/strimzi-kafka-bridge/releases/download/0.20.2/kafka-bridge-0.20.2.tar.gz). Strimzi Kafka Bridge works after `zstd-jni-1.4.5-6.jar` in `kafka-bridge-0.20.2\libs` directory being replaced with the corresponding jar file built in Step 1.5). You also need to install Java 11 as mentioned in Step 1.8). Please note that the evaluation process mentioned in Step 4) below is the only verification performed on the binary.

## _**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified_
* _Directory `/<source root>/` and `/<s390x_jni_jar_dir>/` will be referred to in these instructions, these are temporary writable directories anywhere you'd like to place them_

## Step 1: Build and Deploy Strimzi Kafka Bridge

### Step 1.1: Build environment set up (Only needed when you want to build the docker image as well)

* Set environment variables:

If you want to build the docker image for Strimzi Kafka Bridge and push it to a Docker Registry, `DOCKER_REGISTRY` and `DOCKER_ORG` environment variables should be set to the Docker Registry URL (and port) and username on that Docker Registry. `REGISTRY_PASS` environment variable should also be set to the password on that Docker Registry for `DOCKER_ORG` if the registry requires authentication.

  ```bash
  export DOCKER_REGISTRY=docker_registry_name       #defaults to docker.io if unset
  export DOCKER_ORG=your_organization_name          #username (organization name) on DOCKER_REGISTRY
  export REGISTRY_PASS=your_password_on_registry    #password (if needed) on DOCKER_REGISTRY
  ```
* Ensure the current user belongs to group `docker`:

Use the below command to add group `docker` if it does not exist:
  ```bash
  sudo groupadd docker
  ```
Use the below command to add current user to group `docker` if it has not been done:
  ```bash
  sudo usermod -aG docker $USER && newgrp docker
  ```

### Step 1.2: Build using script

If you want to build Strimzi Kafka Bridge using manual steps, go to Step 1.3.

Use the following commands to build Strimzi Kafka Bridge using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/strimzi-kafka-bridge). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/strimzi-kafka-bridge/0.20.2/build_strimzi-kafka-bridge.sh
# Build Strimzi Kafka Operator
bash build_strimzi-kafka-bridge.sh [Provide -m option if you want to build the docker image, provide -p option if you want to push the built image to a specified registry, provide -i option if you are using an insecure private docker registry, provide -h option to check usage]
```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.3 to follow manual build steps.

### Step 1.3: Install the dependencies

* Set environment variables:

  ```bash
  export SOURCE_ROOT=/<source_root>/
  export PATCH_URL=https://github.com/linux-on-ibm-z/scripts/tree/master/strimzi-kafka-bridge/0.20.2/patch
  export CURPATH=$PATH
  export S390X_JNI_JAR_DIR=/<s390x_jni_jar_dir>/
  ```

* RHEL (7.8, 7.9)

  ```bash
  sudo yum install -y git make autoconf gcc gcc-c++ tar wget patch curl bzip2
  ```
  If you want to build the docker image as well, please run the following commands:
  ```bash
  sudo yum install -y yum-utils
  sudo yum-config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
  sudo yum-config-manager --enable docker-ce-stable
  sudo yum install -y docker-ce
  ```

* RHEL (8.2, 8.3, 8.4)

  ```bash
  sudo yum install -y git make gcc gcc-c++ tar wget patch maven curl hostname binutils
  ```
  If you want to build the docker image as well, please run the following commands:
  ```bash
  sudo yum remove -y podman buildah
  sudo yum install -y yum-utils
  sudo yum-config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
  sudo yum install -y docker-ce docker-ce-cli containerd.io
  ```

* SLES (12 SP5)

  ```bash
  sudo zypper install -y git gcc7 gcc7-c++ make autoconf tar wget patch curl which
  update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-7 40
  update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 40
  update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 40
  update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-7 40
  ```
  If you want to build the docker image as well, please run the following commands:
  ```bash
  sudo zypper install -y docker-20.10.6_ce-98.66.1
  ```

* SLES (15 SP2, 15 SP3)

  ```bash
  sudo zypper install -y git gcc gcc-c++ make tar wget patch curl which
  ```
  If you want to build the docker image as well, please run the following commands:
  ```bash
  sudo zypper install -y  docker-20.10.6_ce-6.49.3
  ```

* Ubuntu (18.04, 20.04, 21.04)
  ```bash
  sudo apt-get update
  sudo apt-get install -y git make gcc-7 g++-7 tar wget patch curl
  update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-7 40
  update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 40
  update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 40
  update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-7 40
  ```
  If you want to build the docker image as well, please run the following commands:
  ```bash
  sudo apt-get install -y docker.io
  ```
### Step 1.4: Build GCC 7.3.0 (Only on RHEL 7.x)
  ```bash
    cd $SOURCE_ROOT
    url=http://ftp.mirrorservice.org/sites/sourceware.org/pub/gcc/releases/gcc-7.3.0/gcc-7.3.0.tar.gz
    curl -sSL $url | tar xzf -

    cd gcc-7.3.0
    ./contrib/download_prerequisites
    mkdir build-gcc; cd build-gcc
    ../configure --enable-languages=c,c++ --disable-multilib
    make -j$(nproc)
    sudo make install

    sudo update-alternatives --install /usr/bin/cc cc /usr/local/bin/gcc-7 40
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/local/bin/gcc-7 40
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/local/bin/g++-7 40
    sudo update-alternatives --install /usr/bin/c++ c++ /usr/local/bin/g++-7 40
  ```
### Step 1.5: Build zstd-jni-1.4.5-6.jar locally
* Install AdoptOpenJDK8 + OpenJ9 with Large heap
  ```bash
  cd $SOURCE_ROOT
  wget https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u282-b08_openj9-0.24.0/OpenJDK8U-jdk_s390x_linux_openj9_linuxXL_8u282b08_openj9-0.24.0.tar.gz
  sudo tar zxf OpenJDK8U-jdk_s390x_linux_openj9_linuxXL_8u282b08_openj9-0.24.0.tar.gz -C /opt/
  export JAVA_HOME=/opt/jdk8u282-b08
  export PATH=$JAVA_HOME/bin:$CURPATH
  ```
* Install SBT
  ```bash
  cd $SOURCE_ROOT
  get -O sbt.tgz https://github.com/sbt/sbt/releases/download/v1.3.13/sbt-1.3.13.tgz
  tar -zxvf sbt.tgz
  export PATH=${PATH}:$SOURCE_ROOT/sbt/bin/
  ```
* Build SBT-JNI
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/joprice/sbt-jni.git
  cd sbt-jni/ && git checkout v0.2.0
  sbt compile package && sbt +publishLocal
  ```
* Build Zstd JNI for s390x
  ```bash
  cd $SOURCE_ROOT
  git clone -b v1.4.5-6 https://github.com/luben/zstd-jni.git
  cd zstd-jni
  wget -O - "https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/3.0.1/patch/ZstdBuild.diff" | git apply
  sbt compile package
  # Store zstd-jni.jar in a temporary directory
  cp -f target/zstd-jni-1.4.5-6.jar $S390X_JNI_JAR_DIR/zstd-jni-1.4.5-6.jar
  sha1sum $S390X_JNI_JAR_DIR/zstd-jni-1.4.5-6.jar > $S390X_JNI_JAR_DIR/zstd-jni-1.4.5-6.jar.sha1
  sed -i "s/ .*$//g" $S390X_JNI_JAR_DIR/zstd-jni-1.4.5-6.jar.sha1
  
  export PATH=$CURPATH
  ```
### Step 1.6: Install Maven (Only on SLES, Ubuntu and RHEL 7.x)
  ```bash
  cd $SOURCE_ROOT
  wget https://archive.apache.org/dist/maven/maven-3/3.8.2/binaries/apache-maven-3.8.2-bin.tar.gz
  tar -zxf apache-maven-3.8.2-bin.tar.gz
  export PATH=$SOURCE_ROOT/apache-maven-3.8.2/bin:$PATH
  ```
### Step 1.7: Start docker service (Only needed when you want to build the docker image as well)
  ```bash
  sudo service docker start
  ```
If you are using an insecure private docker registry, please create or edit `/etc/docker/daemon.json` with super user permission, and add the following lines in it:
  ```bash
  {
    "insecure-registries": ["__PUT_DOCKER_REGISTRY_NAME_HERE__"]
  }
  ```
Please remember to replace the above string `__PUT_DOCKER_REGISTRY_NAME_HERE__` with the value of environment variable `$DOCKER_REGISTRY`. Then restart docker service with the below command:
  ```bash
  sudo service docker restart
  ```
If the docker registry where the built Strimzi Kafka Bridge image would be pushed to also requires authentication, you should run the below command to login to it:
  ```bash
  docker login --username=$DOCKER_ORG --password=$REGISTRY_PASS $DOCKER_REGISTRY
  ```
Next, install `buildx` for docker (Only on Ubuntu and SLES):
  ```bash
  cd $SOURCE_ROOT
  wget https://github.com/docker/buildx/releases/download/v0.6.1/buildx-v0.6.1.linux-s390x
  mkdir -p ~/.docker/cli-plugins
  mv buildx-v0.6.1.linux-s390x ~/.docker/cli-plugins/docker-buildx
  chmod a+x ~/.docker/cli-plugins/docker-buildx
  ```        
### Step 1.8: Install Java 11
* RHEL (7.8, 7.9, 8.2, 8.3, 8.4)
  * With OpenJDK:
    ```
    sudo yum install -y java-11-openjdk java-11-openjdk-devel
    ```
  * With AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  
	  * Download and install AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  from [here](https://adoptopenjdk.net/releases.html?variant=OpenJDK11-openj9#s390x_linux).	

* SLES (12 SP5, 15 SP2, 15 SP3)
  * With OpenJDK:
    ```
    sudo zypper install -y java-11-openjdk java-11-openjdk-devel
    ```
   * With AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  
	   * Download and install AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  from [here](https://adoptopenjdk.net/releases.html?variant=OpenJDK11-openj9#s390x_linux).

* Ubuntu (18.04, 20.04, 21.04)
  * With OpenJDK
    ```
    sudo apt-get install -y openjdk-11-jdk
    ```
	
  * With AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  
    * Download and install AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  from [here](https://adoptopenjdk.net/releases.html?variant=OpenJDK11-openj9#s390x_linux).  

_**Note:** At the time of creation of these build instructions, Strimzi was verified with `OpenJDK 11 (build 11.0.12+7-LTS)` and `AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot) (build 11.0.12+7)` on all above distributions._

* Set the environment variables for Java 11
  ```bash
  export JAVA_HOME=/<Path to JDK 11>/
  export PATH=$JAVA_HOME/bin:$PATH
  ```
### Step 1.9: Build Strimzi-kafka-bridge binary (and docker image)
* Download the source and patches
  ```bash
  cd $SOURCE_ROOT
  wget --no-check-certificate $PATCH_URL/bridge.diff
  git clone https://github.com/strimzi/strimzi-kafka-bridge.git
  cd strimzi-kafka-bridge/
  git checkout 0.20.2
  ```
* Apply patches
  ```bash
  patch -p1 < $SOURCE_ROOT/bridge.diff
  ```
* Set up environment vairables (Only needed when you want to build the docker image as well)
  ```bash
  export DOCKER_TAG=0.20.2
  export DOCKER_BUILDX=buildx
  export DOCKER_BUILD_ARGS="--platform linux/s390x --load"
  ```
* Build Strimzi-kafka-bridge binaries
  ```bash
  make clean
  #Skip the tests run during the build
  make MVN_ARGS='-DskipTests' java_package
  cp -r target/kafka-bridge-0.20.2/kafka-bridge-0.20.2 ${SOURCE_ROOT}/
  ```
* Build Strimzi-kafka-bridge docker image, push it to your repository (Only when you want to build the docker image as well)
  ```bash
  make docker_build docker_push
  ```
  Once this completes, you should have the following new repository under your username (organization name) on docker registry:
  ```bash
  $DOCKER_REGISTRY/$DOCKER_ORG/kafka-bridge
  ```

## Step 2: Run unit tests (optional)

### Step 2.1: Replace JNI Jar files with their s390x peers
  ```bash
  cp -f $S390X_JNI_JAR_DIR/zstd-jni-1.4.5-6.jar $HOME/.m2/repository/com/github/luben/zstd-jni/1.4.5-6/zstd-jni-1.4.5-6.jar
  cp -f $S390X_JNI_JAR_DIR/zstd-jni-1.4.5-6.jar.sha1 $HOME/.m2/repository/com/github/luben/zstd-jni/1.4.5-6/zstd-jni-1.4.5-6.jar.sha1
  ```

### Step 2.2: Prepare the Kafka environment for testing
* Build Kafka for s390x:
  Please follow the instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Kafka) to build Kafka binaries in directory `$SOURCE_ROOT/kafka`.

* Edit `config/server.properties` file in directory `$SOURCE_ROOT/kafka`, replace `#listeners=PLAINTEXT://:9092` (line 28) with `listeners=PLAINTEXT://localhost:9092`, so that the Kafka server will listen on port `9092` of `localhost`.

* Start Kafka Server
  Run the following commands in order to start all services in the correct order:
  ```bash
  cd $SOURCE_ROOT/kafka
  bin/zookeeper-server-start.sh config/zookeeper.properties
  ```
  Open another terminal session and run:
  ```bash
  # Start the Kafka broker service
  bin/kafka-server-start.sh config/server.properties
  ```
  Once all services have successfully launched, you will have a basic Kafka environment running and ready to use.

### Step 2.3: Run the test suite
  Use the following commands to run the test suite:
  ```bash
  cd $SOURCE_ROOT/strimzi-kafka-bridge
  mvn test
  ```
All tests should pass.

### Step 2.4: Terminate the Kafka environment
1. Stop the Kafka broker service with `Ctrl-C`.
2. Stop the ZooKeeper server with `Ctrl-C`.

## Step 3: Run integration tests (optional)
In order to run integration tests, you will need to install `docker` first by following the instructions in Step 1.1 and Step 1.7, since strimzi-kafka-bridge uses [test-containers](https://www.testcontainers.org).

### Step 3.1 Build Strimzi Kafka container for s390x
Please follow instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Strimzi-Kafka-Operator) to build the kafka repository under your username (organization name) on docker registry:
  ```bash
  $DOCKER_REGISTRY/$DOCKER_ORG/kafka
  ```

Use the following commands to pull the image and add a tag to it locally:
  ```bash
  docker pull $DOCKER_REGISTRY/$DOCKER_ORG/kafka:0.25.0-kafka-2.8.0
  docker tag $DOCKER_REGISTRY/$DOCKER_ORG/kafka:0.25.0-kafka-2.8.0 quay.io/strimzi/kafka:0.25.0-kafka-2.8.0
  ```

### Step 3.2 Edit pom.xlm to use newer version of Kafka image
Edit `pom.xml` in `$SOURCE_ROOT/strimzi-kafka-bridge` direcotory, change the vaule of `test-container.version` from `0.23.0` to `0.25.0` (line 110).

### Step 3.3 Run the test suite
  Use the following commands to run the test suite with  test-containers:
  ```bash
  cd $SOURCE_ROOT/strimzi-kafka-bridge
  mvn integration-test
  ```
The integration tests will use in-memory `Kafka` and in-memory `Kafka Bridge`. All tests should pass.

## Step 4: Evaluate the functionality of Strimzi Kafka Bridge in a standalone environment (Optional)

### Step 4.1: Prepare the Kafka environment for testing
Please follow the instructions in Step 2.2 to start the Kafka server.

### Step 4.2: Create a Kafka topic with 3 partitions
  ```bash
  cd $SOURCE_ROOT/kafka
  bin/kafka-topics.sh --create --topic bridge-quickstart-topic --partitions 3 --bootstrap-server localhost:9092
  ```
  You will see the below info printed in the console:
  ```bash
  Created topic bridge-quickstart-topic.
  ```
### Step 4.3: Start Kafka Bridge instance 
  ```bash
  cd $SOURCE_ROOT/kafka-bridge-0.20.2
  bin/kafka_bridge_run.sh --config-file config/application.properties
  ```
The Kafka Bridge instance will listen on port `8080` on `localhost`.
### Step 4.4: Use Kafka Bridge to produce/receive messages and perform consumer operations
* Open another terminal session, use `curl` command to produce 3 messages to the Kafka topic created in Step 4.2:
```bash
curl -X POST \
  http://localhost:8080/topics/bridge-quickstart-topic \
  -H 'content-type: application/vnd.kafka.json.v2+json' \
  -d '{
    "records": [
        {
            "key": "my-key",
            "value": "sales-lead-0001"
        },
        {
            "value": "sales-lead-0002",
            "partition": 2
        },
        {
            "value": "sales-lead-0003"
        }
    ]
  }'
```
  If the request is successful, the Kafka Bridge returns an `offsets` array. The output will look like:
```bash
{"offsets":[{"partition":0,"offset":0},{"partition":2,"offset":0},{"partition":2,"offset":1}]}
```
* Create a Kafka Bridge consumer in a new consumer group named `bridge-quickstart-consumer-group`:
```bash
curl -X POST http://localhost:8080/consumers/bridge-quickstart-consumer-group \
  -H 'content-type: application/vnd.kafka.v2+json' \
  -d '{
    "name": "bridge-quickstart-consumer",
    "auto.offset.reset": "earliest",
    "format": "json",
    "enable.auto.commit": false,
    "fetch.min.bytes": 512,
    "consumer.request.timeout.ms": 30000
  }'
```
  The consumer is named `bridge-quickstart-consumer`. If the request is successful, the Kafka Bridge returns the consumer ID (instance_id) and base URL (base_uri) in the response body as follows:
```bash
{"instance_id":"bridge-quickstart-consumer","base_uri":"http://localhost:8080/consumers/bridge-quickstart-consumer-group/instances/bridge-quickstart-consumer"}
```
* Subscribe the consumer to the `bridge-quickstart-topic` topic created earlier:
```bash
curl -X POST http://localhost:8080/consumers/bridge-quickstart-consumer-group/instances/bridge-quickstart-consumer/subscription \
  -H 'content-type: application/vnd.kafka.v2+json' \
  -d '{
    "topics": [
        "bridge-quickstart-topic"
    ]
  }'
```
  You will see the below info in the log of Kafka broker service if the request is successful:
```bash
SUBSCRIBE Response:  statusCode = 200, message = OK
```
* Retrieve the latest messages from the Kafka Bridge consumer:
```bash
curl -X GET http://localhost:8080/consumers/bridge-quickstart-consumer-group/instances/bridge-quickstart-consumer/records \
  -H 'accept: application/vnd.kafka.json.v2+json'
```
After creating and subscribing to a Kafka Bridge consumer, a first `GET` request will return an empty response. Repeat this step to retrieve messages from the Kafka Bridge consumer. The Kafka Bridge will return an array of messages like this:
```bash
[{"topic":"bridge-quickstart-topic","key":"my-key","value":"sales-lead-0001","partition":0,"offset":0},{"topic":"bridge-quickstart-topic","key":null,"value":"sales-lead-0002","partition":2,"offset":0},{"topic":"bridge-quickstart-topic","key":null,"value":"sales-lead-0003","partition":2,"offset":1}]
```
* Commit offsets to the log for the `bridge-quickstart-consumer`:
```bash
curl -X POST http://localhost:8080/consumers/bridge-quickstart-consumer-group/instances/bridge-quickstart-consumer/offsets
```
  You will see the below info in the log of Kafka broker service if the request is successful:
```bash
COMMIT Response:  statusCode = 200, message = OK
```
* Seek to a specific offset for partition 2 of the `quickstart-bridge-topic` topic:
```bash
curl -X POST http://localhost:8080/consumers/bridge-quickstart-consumer-group/instances/bridge-quickstart-consumer/positions \
  -H 'content-type: application/vnd.kafka.v2+json' \
  -d '{
    "offsets": [
        {
            "topic": "bridge-quickstart-topic",
            "partition": 2,
            "offset": 0
        }
    ]
  }'
```
Then submit a GET request to the records endpoint:
```bash
curl -X GET http://localhost:8080/consumers/bridge-quickstart-consumer-group/instances/bridge-quickstart-consumer/records \
  -H 'accept: application/vnd.kafka.json.v2+json'
```
The Kafka Bridge will return messages from the offset that you seeked to:
```bash
["topic":"bridge-quickstart-topic","key":null,"value":"sales-lead-0002","partition":2,"offset":0},{"topic":"bridge-quickstart-topic","key":null,"value":"sales-lead-0003","partition":2,"offset":1}]
```
* Restore the default message retrieval behavior by seeking to the last offset for the same partition:
```bash
curl -X POST http://localhost:8080/consumers/bridge-quickstart-consumer-group/instances/bridge-quickstart-consumer/positions/end \
  -H 'content-type: application/vnd.kafka.v2+json' \
  -d '{
    "partitions": [
        {
            "topic": "bridge-quickstart-topic",
            "partition": 2
        }
    ]
}'
```
* Finally, delete the Kafa Bridge consumer:
```bash
curl -X DELETE http://localhost:8080/consumers/bridge-quickstart-consumer-group/instances/bridge-quickstart-consumer
```
  You will see the below info in the log of Kafka broker service if the request is successful:
```bash
DELETE_CONSUMER Response:  statusCode = 204, message = No Content
```
### Step 4.5: Stop Kafka Bridge instance 
Stop the Kafka Bridge instance with `Ctrl-C`.

### Step 4.6: Terminate the Kafka environment
Please follow the instructions in Step 2.4 to stop the Kafka server.

## Step 5: Evaluate the functionality of Strimzi Kafka Bridge in a Kubernetes cluster along with Strimzi Kafka Operator (Optional)
* Please follow the instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Strimzi-Kafka-Operator) to build and deploy Strimzi Kafka Operator.
* Refer to [Documentation](https://strimzi.io/docs/operators/latest/using.html#assembly-kafka-bridge-quickstart-str) for instructions to deploy the Strimzi Kafka Bridge docker image in a Kubernetes cluster using Strimzi Kafka Operator and evaluate its functionality.

## Reference

* <https://strimzi.io/>
* <https://github.com/strimzi/strimzi-kafka-bridge>
* <https://github.com/strimzi/strimzi-kafka-bridge/blob/main/development-docs/TESTING.md>
* <https://strimzi.io/docs/operators/latest/using.html#assembly-kafka-bridge-quickstart-str>
