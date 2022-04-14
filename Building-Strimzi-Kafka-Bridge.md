# Building Strimzi Kafka Bridge

**Note:** This package uses Log4j. Please see details [here](https://strimzi.io/blog/2021/12/14/strimzi-and-log4shell/), for the updates on security vulnerabilities.

The instructions provided below specify the steps to build or install Strimzi Kafka Bridge 0.21.4 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* SLES (12 SP5, 15 SP3)
* Ubuntu (18.04, 20.04, 21.10)

## _**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _Directory `/<source root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and install Strimzi Kafka Bridge binary        
### Step 1.1: Install Java 11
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
    sudo apt-get update
    sudo apt-get install -y openjdk-11-jdk
    ```	
_**Note:** At the time of creation of these build instructions, Strimzi Kafka Bridge was verified with IBM Semeru Runtime (`build 11.0.14.1+1 with openj9-0.30.1`), Eclipse Adoptium Temurin Runtime (`build 11.0.14.1+1`) and OpenJDK 11 (latest distro provided version) on all above distributions._

* Set the environment variables for Java 11
  ```bash
  export JAVA_HOME=/<Path to JDK 11>/
  export PATH=$JAVA_HOME/bin:$PATH
  ```
### Step 1.2: Download the  Strimzi-kafka-bridge binary
  ```bash
  cd $SOURCE_ROOT
  wget https://github.com/strimzi/strimzi-kafka-bridge/releases/download/0.21.4/kafka-bridge-0.21.4.tar.gz
  tar xvf kafka-bridge-0.21.4.tar.gz
  ```
## Step 2: Evaluate the functionality of Strimzi Kafka Bridge binary (Optional)
### Step 2.1: Prepare the Kafka environment
* Build Kafka for s390x:
  Please follow the instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Kafka) to build Kafka binary in directory `$SOURCE_ROOT/kafka`.

* Edit `config/server.properties` file in directory `$SOURCE_ROOT/kafka`, replace `#listeners=PLAINTEXT://:9092` (line 31) with `listeners=PLAINTEXT://localhost:9092`, so that the Kafka server will listen on port `9092` of `localhost`.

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

### Step 2.2: Create a Kafka topic with 3 partitions
  ```bash
  cd $SOURCE_ROOT/kafka
  bin/kafka-topics.sh --create --topic bridge-quickstart-topic --partitions 3 --replication-factor 1 --bootstrap-server localhost:9092
  ```
  You will see the below info printed in the console:
  ```bash
  Created topic bridge-quickstart-topic.
  ```
### Step 2.3: Start Kafka Bridge instance 
  ```bash
  cd $SOURCE_ROOT/kafka-bridge-0.21.4
  bin/kafka_bridge_run.sh --config-file config/application.properties
  ```
The Kafka Bridge instance will listen on port `8080` on `localhost`.
### Step 2.4: Use Kafka Bridge to produce/receive messages and perform consumer operations
* Open another terminal session, use `curl` command to produce 3 messages to the Kafka topic created in Step 2.2:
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
* List the details of a specific topic partition:
```bash
curl -X GET \
  http://localhost:8080/topics/bridge-quickstart-topic/partitions/2
```
The output will look like:
```bash
{"partition":2,"leader":0,"replicas":[{"broker":0,"leader":true,"in_sync":true}]}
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
[{"topic":"bridge-quickstart-topic","key":null,"value":"sales-lead-0002","partition":2,"offset":0},{"topic":"bridge-quickstart-topic","key":null,"value":"sales-lead-0003","partition":2,"offset":1}]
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
### Step 2.5: Stop Kafka Bridge instance 
Stop the Kafka Bridge instance with `Ctrl-C`.

### Step 2.6: Terminate the Kafka environment
1. Stop the Kafka broker service with `Ctrl-C`.
2. Stop the ZooKeeper server with `Ctrl-C`.

## Step 3: Evaluate the functionality of Strimzi Kafka Bridge image in a Kubernetes cluster along with Strimzi Kafka Operator images (Optional)
* Official Strimzi Kafka Bridge s390x docker image could be obtained from https://quay.io/repository/strimzi/kafka-bridge with the below commmand:
  ```script
  docker pull quay.io/strimzi/kafka-bridge:0.21.4
  ```
* Please follow the instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Strimzi-Kafka-Operator) to build and deploy Strimzi Kafka Operator.
* Refer to [Documentation](https://strimzi.io/docs/operators/latest/using.html#assembly-kafka-bridge-quickstart-str) for instructions to deploy the Strimzi Kafka Bridge docker image in a Kubernetes cluster using Strimzi Kafka Operator and evaluate its functionality.

## Reference

* <https://strimzi.io/>
* <https://github.com/strimzi/strimzi-kafka-bridge>
