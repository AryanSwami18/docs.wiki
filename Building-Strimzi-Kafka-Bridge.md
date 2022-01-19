# Building Strimzi Kafka Bridge

_**ATTENTION!!! This package uses Log4j. Please see details [here](https://strimzi.io/blog/2021/12/14/strimzi-and-log4shell/), for the updates on security vulnerabilities.**_

The instructions provided below specify the steps to build or install Strimzi Kafka Bridge 0.21.3 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* SLES (12 SP5, 15 SP3)
* Ubuntu (18.04, 20.04, 21.04, 21.10)

The binary for Strimzi Kafka Bridge (kafka-bridge-0.21.3.tar.gz) can be downloaded from [here](https://github.com/strimzi/strimzi-kafka-bridge/releases/download/0.21.3/kafka-bridge-0.21.3.tar.gz). You need to install Java 11 as mentioned in Step 1.6) to run it. Please note that the evaluation process mentioned in Step 4) below is the only verification performed on the binary.

## _**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _Directory `/<source root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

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
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/strimzi-kafka-bridge/0.21.3/build_strimzi-kafka-bridge.sh
# Build Strimzi Kafka Operator
bash build_strimzi-kafka-bridge.sh [Provide -m option if you want to build the docker image, provide -p option if you want to push the built image to a specified registry, provide -i option if you are using an insecure private docker registry, provide -h option to check usage]
```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.3 to follow manual build steps.

### Step 1.3: Install the dependencies

* Set environment variables:

  ```bash
  export SOURCE_ROOT=/<source_root>/
  export PATCH_URL=https://github.com/linux-on-ibm-z/scripts/tree/master/strimzi-kafka-bridge/0.21.3/patch
  ```

* RHEL (7.8, 7.9)

  ```bash
  sudo yum install -y git make autoconf tar gzip wget patch curl
  ```
  If you want to build the docker image as well, please run the following commands:
  ```bash
  sudo yum install -y yum-utils
  sudo yum-config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
  sudo yum-config-manager --enable docker-ce-stable
  sudo yum install -y docker-ce
  ```

* RHEL (8.2, 8.4, 8.5)

  ```bash
  sudo yum install -y git make tar gzip wget patch maven curl hostname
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
  sudo zypper install -y git make autoconf tar gzip wget patch curl which
  ```
  If you want to build the docker image as well, please run the following commands:
  ```bash
  sudo zypper install -y docker-20.10.6_ce-98.66.1
  ```

* SLES (15 SP3)

  ```bash
  sudo zypper install -y git make tar gzip wget patch curl which
  ```
  If you want to build the docker image as well, please run the following commands:
  ```bash
  sudo zypper install -y  docker-20.10.6_ce-6.49.3
  ```

* Ubuntu (18.04, 20.04, 21.04, 21.10)
  ```bash
  sudo apt-get update
  sudo apt-get install -y git make tar gzip wget patch curl
  ```
  If you want to build the docker image as well, please run the following commands:
  ```bash
  sudo apt-get install -y docker.io
  ```
### Step 1.4: Install Maven (Only on SLES, Ubuntu and RHEL 7.x)
  ```bash
  cd $SOURCE_ROOT
  wget https://archive.apache.org/dist/maven/maven-3/3.8.2/binaries/apache-maven-3.8.2-bin.tar.gz
  tar -zxf apache-maven-3.8.2-bin.tar.gz
  export PATH=$SOURCE_ROOT/apache-maven-3.8.2/bin:$PATH
  ```
### Step 1.5: Start docker service (Only needed when you want to build the docker image as well)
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
### Step 1.6: Install Java 11
* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
  * With OpenJDK:
    ```
    sudo yum install -y java-11-openjdk java-11-openjdk-devel
    ```	
* SLES (12 SP5, 15 SP3)
  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).	
  * With OpenJDK:
    ```
    sudo zypper install -y java-11-openjdk java-11-openjdk-devel
    ```
* Ubuntu (18.04, 20.04, 21.04, 21.10)
  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
  * With OpenJDK
    ```
    sudo apt-get install -y openjdk-11-jdk
    ```	
_**Note:** At the time of creation of these build instructions, Strimzi Kafka Bridge was verified with IBM Semeru Runtime (`build 11.0.13+8 with openj9-0.29.0`), Eclipse Adoptium Temurin Runtime (`build 11.0.13+8`) and OpenJDK 11 (latest distro provided version) on all above distributions._

* Set the environment variables for Java 11
  ```bash
  export JAVA_HOME=/<Path to JDK 11>/
  export PATH=$JAVA_HOME/bin:$PATH
  ```
### Step 1.7: Build Strimzi-kafka-bridge binary (and docker image)
* Download the source code
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/strimzi/strimzi-kafka-bridge.git
  cd strimzi-kafka-bridge/
  git checkout 0.21.3
  ```
* Set up environment vairables (Only needed when you want to build the docker image as well)
  ```bash
  export DOCKER_TAG=0.21.3
  export DOCKER_BUILDX=buildx
  export DOCKER_BUILD_ARGS="--platform linux/s390x --load"
  ```
* Build Strimzi-kafka-bridge binaries
  ```bash
  make clean
  #Skip the tests run during the build
  make MVN_ARGS='-DskipTests' java_package
  cp -r target/kafka-bridge-0.21.3/kafka-bridge-0.21.3 ${SOURCE_ROOT}/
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
### Step 2.1: Prepare the Kafka environment for testing
* Build Kafka for s390x:
  Please follow the instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Kafka) to build Kafka binary in directory `$SOURCE_ROOT/kafka`.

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

### Step 2.2: Run the test suite
  Use the following commands to run the test suite:
  ```bash
  cd $SOURCE_ROOT/strimzi-kafka-bridge
  mvn test
  ```
All tests should pass.

### Step 2.3: Terminate the Kafka environment
1. Stop the Kafka broker service with `Ctrl-C`.
2. Stop the ZooKeeper server with `Ctrl-C`.

## Step 3: Run integration tests (optional)
In order to run integration tests, you will need to install `docker` first by following the instructions in Step 1.1 and Step 1.5, since strimzi-kafka-bridge uses [test-containers](https://www.testcontainers.org).

### Step 3.1: Build Strimzi Kafka container for s390x
Please follow instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Strimzi-Kafka-Operator) to build the kafka repository under your username (organization name) on docker registry:
  ```bash
  $DOCKER_REGISTRY/$DOCKER_ORG/kafka
  ```

Use the following commands to pull the image and add a tag to it locally:
  ```bash
  docker pull $DOCKER_REGISTRY/$DOCKER_ORG/kafka:0.25.0-kafka-2.8.0
  docker tag $DOCKER_REGISTRY/$DOCKER_ORG/kafka:0.25.0-kafka-2.8.0 quay.io/strimzi/kafka:0.25.0-kafka-2.8.0
  ```
### Step 3.2: Run the test suite
  Use the following commands to run the test suite with  test-containers:
  ```bash
  cd $SOURCE_ROOT/strimzi-kafka-bridge
  mvn integration-test
  ```
The integration tests will use in-memory `Kafka` and in-memory `Kafka Bridge`. 

_**Note:**_The following is a list of test cases which would fail intermittently but will pass after rerun the integration tests.__

  * `ConsumerIT.tryReceiveNotValidJsonMessage(VertxTestContext)`
  * `ProducerIT.sendMultipleRecordsWithOneInvalidPartitionTest(VertxTestContext)`
  * `ProducerIT.sendToNonExistingTopicTest(VertxTestContext)`

## Step 4: Evaluate the functionality of Strimzi Kafka Bridge in a standalone environment (Optional)

### Step 4.1: Prepare the Kafka environment for testing
Please follow the instructions in Step 2.1 to start the Kafka server.

### Step 4.2: Create a Kafka topic with 3 partitions
  ```bash
  cd $SOURCE_ROOT/kafka
  bin/kafka-topics.sh --create --topic bridge-quickstart-topic --partitions 3 --replication-factor 1 --bootstrap-server localhost:9092
  ```
  You will see the below info printed in the console:
  ```bash
  Created topic bridge-quickstart-topic.
  ```
### Step 4.3: Start Kafka Bridge instance 
  ```bash
  cd $SOURCE_ROOT/kafka-bridge-0.21.3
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
{"offsets":[{"partition":0,"offset":0},{"partition":2,"offset":0},{"partition":0,"offset":1}]}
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
[{"topic":"bridge-quickstart-topic","key":"my-key","value":"sales-lead-0001","partition":0,"offset":0},{"topic":"bridge-quickstart-topic","key":null,"value":"sales-lead-0003","partition":0,"offset":1},{"topic":"bridge-quickstart-topic","key":null,"value":"sales-lead-0002","partition":2,"offset":0}]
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
[{"topic":"bridge-quickstart-topic","key":null,"value":"sales-lead-0002","partition":2,"offset":0}]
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
