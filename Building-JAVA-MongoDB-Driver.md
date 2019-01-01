# Building MongoDB Java Driver

Below versions of MongoDB Java Driver are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 16.04 has `2.12.4`
* Ubuntu 18.04 has `3.6.2`

The instructions provided below specify the steps to build MongoDB Java Driver version 3.9.1 on Linux on IBM Z for following distributions:
* RHEL (6.10, 7.4, 7.5, 7.6)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and installing MongoDB Java Driver
#### 1.1) Install dependencies

* RHEL (6.10, 7.4, 7.5, 7.6)
  ```bash
  sudo yum install git
  ```
  To install Adopt OpenJDK 11, download Adopt OpenJDK 11 binary from [Adopt OpenJDK 11](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux).

* SLES (12 SP3, 15)
  ```bash
  sudo zypper install git
  ```
  To install Adopt OpenJDK 11, download Adopt OpenJDK 11 binary from [Adopt OpenJDK 11](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux).

* Ubuntu (16.04, 18.04)
  ```bash
  sudo apt-get update
  sudo apt-get install git
  ```
  To install Adopt OpenJDK 11, download Adopt OpenJDK 11 binary from [Adopt OpenJDK 11](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux).

_**Note:** You may required to install `wget` and `tar` to download and install Adopt OpenJDK 11 binaries, additionally you may have to install `awk` on SLES distributions._

#### 1.2) Download the source tree and checkout the required version
```bash
cd /<source_root>/
git clone git://github.com/mongodb/mongo-java-driver.git
cd /<source_root>/mongo-java-driver
git checkout r3.9.1
```

#### 1.3) Set environment variables

```bash
  export JAVA_HOME=/<path to java>/
  export PATH=$JAVA_HOME/bin:$PATH
```

#### 1.4) Start the build process
```bash
./gradlew assemble
```

#### 1.5) Run test cases (Optional)
```bash
./gradlew check --continue
```
_**Note:** The MongoDB Driver needs access to a running MongoDB server, either on your local server or a remote system._

_**Note**: The test suite requires mongod to be running with [enableTestCommands](https://docs.mongodb.com/manual/reference/parameters/#param.enableTestCommands), which may be set with the `--setParameter enableTestCommands=1` command-line parameter._

_**Note:** If MongoDB server is running on remote machine, pass a connection string/argument `-Dorg.mongodb.test.uri=mongodb://example.com:27017/` while running test cases._ 

_**Note:** Test case in the `com.mongodb.operation.CreateCollectionOperationSpecification` module fails due to mmapv1 issue.  MMAPv1 Storage Engine only supports x86, and will be deprecated after MongoDB 4.0. We can ignore this failure._

## Step 2: Basic validation test

The example code section given below is used to perform a basic test to ensure that the MongoDB Java Driver is working as expected, and can connect to, modify and query a MongoDB server.

#### 2.1) Prerequisites

The MongoDB Driver needs access to a running MongoDB server, either on your local server or a remote system. The following commands are an example of how to start up a MongoDB server and then connect to it with the client shell, but note that MongoDB has not been installed as part of these instructions, and typically you would be running MongoDB on a remote server.

```bash
<path to mongod binary> --setParameter enableTestCommands=1 &
```

_**Note:** The example code below will need to be modified to use your remote server hostname or IP address instead of "localhost", if you are attempting to connect to your own (remote) server._

#### 2.2) Create the test code file
    
_Create a file named `test.java` with the content shown below. This code connects to a MongoDB server, inserts some documents and then queries the database to read them back and display them._

_**Note:** if you are connecting to a remote server then you need to substitute the `localhost` with the hostname or IP address of the MongoDB server._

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
            .append("MongoDB Driver", new Document("language", "Java").append("version", "r3.9.1"));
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
javac -cp /<source_root>/mongo-java-driver/mongo-java-driver/build/libs/mongo-java-driver-3.9.1.jar test.java
java -cp /<source_root>/mongo-java-driver/mongo-java-driver/build/libs/mongo-java-driver-3.9.1.jar:. test
```

Executing the test program should produce output similar to this (the Object Ids will vary, but typically will be consecutive):

```bash
{ "_id" : { "$oid" : "560562bf35203f023ee2f7db" }, "company" : "IBM", "MongoDB Driver" : { "language" : "Java", "version" : "r3.9.1" } }
{ "_id" : { "$oid" : "560562bf35203f023ee2f7dc" }, "line" : 0 }
{ "_id" : { "$oid" : "560562bf35203f023ee2f7dd" }, "line" : 1 }
{ "_id" : { "$oid" : "560562bf35203f023ee2f7de" }, "line" : 2 }
```

## References:
[Java MongoDB Driver Document](https://docs.mongodb.com/ecosystem/drivers/java/)   
[MongoDB](https://www.mongodb.com/)
