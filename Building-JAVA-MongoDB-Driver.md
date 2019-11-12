# Building MongoDB Java Driver

Below versions of MongoDB Java Driver are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 16.04 has `2.12.4`
* Ubuntu (18.04, 19.04) has `3.6.3`

The instructions provided below specify the steps to build MongoDB Java Driver version 3.11.0 on Linux on IBM Z for following distributions:
* RHEL (7.5, 7.6, 7.7, 8)
* SLES (12 SP4, 15, 15 SP1)
* Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and installing MongoDB Java Driver
#### 1.1) Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.5, 7.6, 7.7, 8)
  ```bash
  sudo yum install -y git tar wget
  ```

* SLES (12 SP4, 15, 15 SP1)
  ```bash
  sudo zypper install -y git tar wget gzip
  ```

* Ubuntu (16.04, 18.04, 19.04)
  ```bash
  sudo apt-get update
  sudo apt-get install -y git tar wget
  ```

#### 1.2) Install AdoptOpenJDK 11

Please download and install the AdoptOpenJDK 11 (with HotSpot and OpenJ9) binary from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11#s390x_linux).  

```bash
export JAVA_HOME=/<Path to AdoptOpenJDK>/
export PATH=$JAVA_HOME/bin:$PATH
```
**Notes:**   
* _At the time of creating these instructions, MongoDB Java driver has been verified with AdoptOpenJDK 11 with Hotspot (`build 11.0.4+11`) and AdoptOpenJDK 11 with OpenJ9 (`build 11.0.4+11`)._
* _For RHEL 6.10, only AdoptOpenJDK 11 with HotSpot is supported._

#### 1.3) Download the source tree and checkout the required version
```bash
cd $SOURCE_ROOT
git clone git://github.com/mongodb/mongo-java-driver.git
cd mongo-java-driver
git checkout r3.11.0
```

#### 1.4) Start the build process
```bash
./gradlew assemble
```

#### 1.5) Run test cases (Optional)
```bash
./gradlew check --continue
```
**Notes**:
* _The test suite requires mongod to be running with [enableTestCommands](https://docs.mongodb.com/manual/reference/parameters/#param.enableTestCommands), which may be set with the `--setParameter enableTestCommands=1` command-line parameter._
* _If MongoDB server is running on remote machine, you can call `./gradlew check` with `-Dorg.mongodb.test.uri=mongodb://example.com:27017/` and use the appropriate remote address._
* _A test case in the `com.mongodb.operation.CreateCollectionOperationSpecification` module will fail due to the usage of MMAPv1. MMAPv1 Storage Engine is only supported on x86_64. MongoDB 4.0 has deprecated MMAPv1 and it will be removed in a future release. We can ignore this failure as it is even seen on x86_64 using the latest MongoDB version._

## Step 2: Basic validation test

The example code section given below is used to perform a basic test to ensure that the MongoDB Java Driver is working as expected, and can connect to, modify and query a MongoDB server.
Instructions to install MongoDB can be found on their official website [here](https://docs.mongodb.com/manual/installation/).

#### 2.1) Starting MongoDB

To run this test, MongoDB must be running on the default port, 27017.
The following commands are an example of how to start a MongoDB server and then connect to it with the client shell.

Issue the following command to start mongod and to check if it is up, connect to it with the MongoDB shell.
```shell
mongod > /tmp/mongodb.log &
mongo --host localhost --port 27017
```

```shell
MongoDB shell version v4.0.6
connecting to: mongodb://localhost:27017/?gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("2346a634-5bd8-4047-8927-fd5a09a88878") }
MongoDB server version: 4.0.6
Welcome to the MongoDB shell.
...
>
```

#### 2.2) The test code

Create a file named `test.java` with the content shown below. This code connects to a MongoDB server, inserts some documents and then queries the database to read them back and display them.  
**Note:** If you are connecting to a remote server then you need to substitute the `localhost` with the hostname or IP address of the MongoDB server.

```java
import java.util.ArrayList;
import java.util.List;
import org.bson.Document;
import com.mongodb.MongoClient;
import com.mongodb.client.MongoCollection;
import com.mongodb.client.MongoCursor;
import com.mongodb.client.MongoDatabase;

public class test {
    public static void main(String[] args) {

        String server_name="localhost";
        String database_name="ibm_test_db";
        String collection_name="mongodb_java_driver";

        MongoClient mongoClient = new MongoClient(server_name);
        MongoDatabase database = mongoClient.getDatabase(database_name);
        MongoCollection<Document> collection = database.getCollection(collection_name);

        collection.drop();

        Document doc = new Document("company", "IBM")
            .append("MongoDB Driver", new Document("language", "Java").append("version", "3.11.0"));
        collection.insertOne(doc);

        List<Document> documents = new ArrayList<Document>();
        for (int i = 0; i < 3; i++) {
            documents.add(new Document("line", i));
        }
        collection.insertMany(documents);

        Document myDoc = collection.find().first();
        System.out.println(myDoc.toJson());
        MongoCursor<Document> cursor = collection.find().iterator();
        try {
            cursor.next();
            while (cursor.hasNext()) {
                System.out.println(cursor.next().toJson());
            }
        } finally {
            cursor.close();
        }
    }
}
```

#### 2.3) Compile and run the test program

```bash
javac -cp $SOURCE_ROOT/mongo-java-driver/mongo-java-driver/build/libs/mongo-java-driver-3.11.0.jar test.java
java -cp $SOURCE_ROOT/mongo-java-driver/mongo-java-driver/build/libs/mongo-java-driver-3.11.0.jar:. test
```

Executing the test program should produce output similar to this (the Object Ids will vary, but typically will be consecutive):

```bash
{ "_id" : { "$oid" : "560562bf35203f023ee2f7db" }, "company" : "IBM", "MongoDB Driver" : { "language" : "Java", "version" : "3.11.0" } }
{ "_id" : { "$oid" : "560562bf35203f023ee2f7dc" }, "line" : 0 }
{ "_id" : { "$oid" : "560562bf35203f023ee2f7dd" }, "line" : 1 }
{ "_id" : { "$oid" : "560562bf35203f023ee2f7de" }, "line" : 2 }
```

## References:
[Java MongoDB Driver Document](https://docs.mongodb.com/ecosystem/drivers/java/)  
[Java MongoDB Driver GitHub](https://github.com/mongodb/mongo-java-driver)
