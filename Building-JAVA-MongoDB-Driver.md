# Building MongoDB Java Driver

Below versions of [MongoDB Java Driver](https://mongodb.github.io/mongo-java-driver/) are available in respective distributions at the time of creation of these build instructions:

* Ubuntu (18.04, 20.04, 22.04, 22.10) has `3.6.3`
* RHEL (7.8, 7.9) has `3.6.3`

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


MongoDB Java Driver Jars are available and can be downloaded from [here](https://repo1.maven.org/maven2/org/mongodb/mongodb-driver-sync/). Refer to instructions [here](https://docs.mongodb.com/drivers/java/sync/current/) for installation and usage of this driver. To use these Jars, Java needs to be installed on mentioned distributions.

_**Note:** MongoDB Java Driver (v4.10.2) was verified at the time of creation of these instructions._

## Step 1: Install JAVA

*   RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1) , SLES (12 SP5, 15 SP4) and Ubuntu (18.04, 20.04, 22.04, 22.10)
*   OpenJDK17 is available for RHEL(8.x, 9.x) , Ubuntu(18.04, 20.04, 22.04, 22.10) and SLES 15-sp4

    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)

        * Download and install IBM Semeru Runtime (Java 11, 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    
        * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
        * Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/temurin/releases/).

    ```bash
    export JAVA_HOME=/<Path to Java installation directory>/
    export PATH=$JAVA_HOME/bin:$PATH
    ```

    _At the time of creating these instructions, MongoDB Java driver has been verified with IBM Semeru Runtime (`build 11.0.17+8, 17.0.5+8`) and Eclipse Adoptium Temurin Runtime (`build 11.0.9.1+1, 17.0.6+10`)._

## Step 2: Basic validation test

The example code section given below is used to perform a basic test to ensure that the MongoDB Java Driver is working as expected, and can connect to, modify and query a MongoDB server.
Instructions to install MongoDB and MongoDB Shell (`mongosh`) can be found on their official website [here](https://docs.mongodb.com/manual/installation/).

### 2.1) Start MongoDB

To run this test, MongoDB must be running on the default port, 27017.
The following commands are an example of how to start a MongoDB server and then connect to it with the client shell.

Issue the following commands to start a MongoDB server: 

```shell
sudo mkdir -p /var/lib/mongo
sudo mkdir -p /var/log/mongodb
sudo mongod --dbpath /var/lib/mongo --logpath /var/log/mongodb/mongod.log --bind_ip_all --fork
```
Issue the following command to check if the MongoDB Server is up, connect to it with the MongoDB shell (`mongosh`):

```shell
mongosh --host <hostname or IP address> --port 27017
```

The output should be similar to:

```shell
Current Mongosh Log ID:	61f7d8f084722a405ed097ea
Connecting to:		mongodb://<hostname or IP address>:27017/?directConnection=true&appName=mongosh+1.1.9
Using MongoDB:		5.0.5
Using Mongosh:		1.1.9
...
test>
```

### 2.2) Create test program

Create a file named `test.java` with the content shown below. This code connects to a MongoDB server, inserts some documents and then queries the database to read them back and display them.  
**Note:** If you are connecting to a remote server, you need to substitute the `localhost` with the hostname or IP address of the MongoDB server.

```java
import java.util.ArrayList;
import java.util.List;
import org.bson.Document;
import com.mongodb.ConnectionString;
import com.mongodb.client.MongoClients;
import com.mongodb.client.MongoClient;
import com.mongodb.client.MongoCollection;
import com.mongodb.client.MongoCursor;
import com.mongodb.client.MongoDatabase;

public class test {
    public static void main(String[] args) {

        String server_name="localhost";
        String database_name="ibm_test_db";
        String collection_name="mongodb_java_driver";

        MongoClient mongoClient = MongoClients.create("mongodb://"+server_name+":27017");
        MongoDatabase database = mongoClient.getDatabase(database_name);
        MongoCollection<Document> collection = database.getCollection(collection_name);

        collection.drop();

        Document doc = new Document("company", "IBM")
            .append("MongoDB Driver", new Document("language", "Java").append("version", "4.10.2"));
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

### 2.3) Compile and run the test program

```bash
#Set Java classpath
export CLASSPATH=<Path to mongodb-driver-sync jar>:<Path to mongodb-driver-core jar>:<Path to bson jar>:.
javac -verbose test.java
java test
```

Executing the test program should produce output similar to this (the Object Ids will vary, but typically will be consecutive):

```json
[main] INFO org.mongodb.driver.connection - Opened connection [connectionId{localValue:3, serverValue:592}] to localhost:27017
{"_id": {"$oid": "62191b78059ab161569b1b3b"}, "company": "IBM", "MongoDB Driver": {"language": "Java", "version": "4.10.2"}}
{"_id": {"$oid": "62191b78059ab161569b1b3c"}, "line": 0}
{"_id": {"$oid": "62191b78059ab161569b1b3d"}, "line": 1}
{"_id": {"$oid": "62191b78059ab161569b1b3e"}, "line": 2}
```

**Note:** If you are getting SLF4J warning, add [SLF4J](http://www.slf4j.org/download.html) to your classpath to see missing logs.
```bash
#Set classpath
export CLASSPATH=<Path to mongodb-driver-sync jar>:<Path to mongodb-driver-core jar>:<Path to bson jar>:<Path to slf4j-api jar>:<Path to slf4j-simple jar>
```
## References:

- [MongoDB Java Driver Documentation](https://docs.mongodb.com/ecosystem/drivers/java/)
- [MongoDB Java Driver GitHub](https://github.com/mongodb/mongo-java-driver)
- [MongoDB Java Driver Compatibility](https://docs.mongodb.com/drivers/java/sync/current/compatibility/)
- [MongoDB Java Driver Quick Start](https://mongodb.github.io/mongo-java-driver/4.3/driver/getting-started/quick-start/)
