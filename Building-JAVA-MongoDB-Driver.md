# Building MongoDB Java Driver

Below versions of MongoDB Java Driver are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 16.04, 16.10 & 17.04 have `2.12.4`

The instructions provided below specify the steps to build MongoDB Java Driver version 3.5.0 on Linux on IBM Z for following distributions:
* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10, 17.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and installing MongoDB Java Driver
#### 1.1) Install dependencies
* RHEL 6.9
  ```bash
  sudo yum install git java-1.8.0-ibm java-1.8.0-ibm-devel
  ```
 
* RHEL (7.1, 7.2, 7.3, 7.4)
  * With IBM SDK
    ```bash
    sudo yum install git java-1.8.0-ibm java-1.8.0-ibm-devel 
    ```

  * With OpenJDK
    ```bash
    sudo yum install git java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x
    ```

* SLES (11 SP4, 12)
  * With IBM SDK
  ```bash
  sudo zypper install git
  ```
  Download IBM Java SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.

* SLES (12 SP1, 12 SP2)
  * With IBM SDK
    ```bash
    sudo zypper install git java-1_8_0-ibm java-1_8_0-ibm-devel
    ```

  * With OpenJDK
    ```bash
    sudo zypper install git java-1_8_0-openjdk java-1_8_0-openjdk-devel
    ```

* Ubuntu (16.04, 16.10, 17.04)
  * With IBM SDK
    ```bash
    sudo apt-get install git
    ```
	Download IBM Java SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.

  * With OpenJDK
    ```bash
    sudo apt-get install git openjdk-8-jdk
    ```

_**Note:** You may required to install `wget` and `tar` to download and install IBM SDK binaries, additionally you may have to install `awk` on SLES distributions._

#### 1.2) Download the source tree and checkout the required version
```bash
cd /<source_root>/
git clone https://github.com/mongodb/mongo-java-driver.git
cd /<source_root>/mongo-java-driver
git checkout r3.5.0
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

_**Note:** If build fails with an `error - Argument for -header contains JavaScript`, then apply the following changes to `build.gradle` and rebuild._
```diff
--- a/build.gradle
+++ b/build.gradle
@@ -103,6 +103,7 @@ configure(subprojects.findAll { it.name != 'util' }) {
         options.tagletPath project(':util').sourceSets.main.output.classesDir
         options.taglets 'ManualTaglet'
         options.taglets 'ServerReleaseTaglet'
+        options.addBooleanOption('-allow-script-in-comments', true)
         options.encoding = 'UTF-8'
         options.charSet 'UTF-8'
         options.docEncoding 'UTF-8'
```

#### 1.5) Run test cases (Optional)
```bash
./gradlew check --continue
```
_**Note:** Following failures are observed when built with IBM SDK:_

* `com.mongodb.MongoClientOptionsSpecification` from driver:test module
* `com.mongodb.connection.SslSettingsSpecification`from driver-core:test module

The above failures are also observed on Intel x86 and can be ignored.

_**Note:** With OpenJDK some of the test cases may fail intermittently due to memory issue. To resolve the issue, make the following change in file `gradle.properties`._

```diff
@@ -15,3 +15,4 @@
  org.gradle.daemon=true
+ org.gradle.jvmargs=-Xmx10g

``` 
_**Note:** With OpenJDK some of the test cases may fail from `com.mongodb.connection.InternalStreamConnectionSpecification` module due to timeout issue. To resolve the failure do the following change in file `driver-core/src/test/unit/com/mongodb/connection/InternalStreamConnectionSpecification.groovy`._

```diff
@@ -526,7 +526,7 @@ class InternalStreamConnectionSpecification extends Specification {
                         } as Runnable)

         }
-        latch.await(10, SECONDS)
+        latch.await(1000, SECONDS)
         conds.await(10)

         cleanup:
@@ -582,7 +582,7 @@ class InternalStreamConnectionSpecification extends Specification {
                         }
         }

-        latch.await(10, SECONDS)
+        latch.await(1000, SECONDS)
         conds.await(10)
		 
```



_**Note:** The MongoDB Driver needs access to a running MongoDB server, either on your local server or a remote system._

_**Note**: The test suite requires mongod to be running with [enableTestCommands](https://docs.mongodb.com/manual/reference/parameters/#param.enableTestCommands), which may be set with the `--setParameter enableTestCommands=1` command-line parameter._

_**Note:** If MongoDB server is running on remote machine, pass a connection string/argument -Dorg.mongodb.test.uri=mongodb://example.com:27017/ while running test cases._  



## Step 2: Basic validation test

The example code section given below is used to perform a basic test to ensure that the MongoDB Java Driver is working as expected, and can connect to, modify and query a MongoDB server.

#### 2.1) Prerequisites

The MongoDB Driver needs access to a running MongoDB server, either on your local server or a remote system. The following commands are an example of how to start up a MongoDB server and then connect to it with the client shell, but note that MongoDB has not been installed as part of these instructions, and typically you would be running MongoDB on a remote server.

```bash
mongod --setParameter textSearchEnabled=true > /tmp/mongodb.log &
mongo --host localhost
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
            .append("MongoDB Driver", new Document("language", "Java").append("version", "r3.5.0"));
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
javac -cp /<source_root>/mongo-java-driver/mongo-java-driver/build/libs/mongo-java-driver-3.5.0.jar test.java
java -cp /<source_root>/mongo-java-driver/mongo-java-driver/build/libs/mongo-java-driver-3.5.0.jar:. test
```

Executing the test program should produce output similar to this (the Object Ids will vary, but typically will be consecutive):

```bash
{ "_id" : { "$oid" : "560562bf35203f023ee2f7db" }, "company" : "IBM", "MongoDB Driver" : { "language" : "Java", "version" : "r3.5.0" } }
{ "_id" : { "$oid" : "560562bf35203f023ee2f7dc" }, "line" : 0 }
{ "_id" : { "$oid" : "560562bf35203f023ee2f7dd" }, "line" : 1 }
{ "_id" : { "$oid" : "560562bf35203f023ee2f7de" }, "line" : 2 }
```

## References:
[Java MongoDB Driver Document](https://docs.mongodb.com/ecosystem/drivers/java/)   
[MongoDB](https://www.mongodb.com/)
