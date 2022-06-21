# Building C MongoDB Driver

Below versions of C MongoDB Driver are available in respective distributions at the time of creation of these build instructions:

*  RHEL 7.8, 7.9 have `1.9.2`
*  RHEL 8.4, 8.5, 8.6 have `1.21.1`
*  Ubuntu 18.04 has `1.9.2`
*  Ubuntu 20.04 has `1.16.1`
*  Ubuntu 21.10 has `1.18.0`
*  Ubuntu 22.04 has `1.21.0`

The instructions provided below specify the steps to build [C MongoDB Driver](https://mongoc.org/) version 1.21.2 on Linux on IBM Z for following distributions:
*	RHEL (7.8, 7.9, 8.4, 8.5, 8.6)
*	Ubuntu (18.04, 20.04, 21.10, 22.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install MongoDB C Driver

#### 1.1) Install build dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
  * RHEL (7.8, 7.9, 8.4, 8.5, 8.6)
    ```
    sudo yum install -y cyrus-sasl-devel gcc-c++ make openssl-devel pkgconfig tar wget
    ```

    * CMake 3.3.2

      ```
      cd $SOURCE_ROOT
      wget https://cmake.org/files/v3.3/cmake-3.3.2.tar.gz
      tar -xzf cmake-3.3.2.tar.gz
      cd cmake-3.3.2
      ./bootstrap --prefix=/usr
      make
      sudo make install
      ```

  * Ubuntu (18.04, 20.04, 21.10, 22.04)
    ```
    sudo apt-get update
    sudo apt-get install -y cmake gcc libsasl2-dev libssl-dev make pkg-config tar wget
    ```

#### 1.2) Configure, build and install the MongoDB C Driver
```shell
cd $SOURCE_ROOT
wget https://github.com/mongodb/mongo-c-driver/releases/download/1.21.2/mongo-c-driver-1.21.2.tar.gz
tar -xzf mongo-c-driver-1.21.2.tar.gz
cd mongo-c-driver-1.21.2
mkdir cmake-build
cd cmake-build
cmake -DENABLE_AUTOMATIC_INIT_AND_CLEANUP=OFF ..
make
sudo make install
```

## Step 2: Basic validation test

The example code given below is used to perform a basic test to ensure that the MongoDB C Driver is working as expected, and can connect to, modify and query a MongoDB server.
Instructions to install MongoDB can be found on their official website [here](https://docs.mongodb.com/manual/installation/).

#### 2.1) Start MongoDB

  To run this validation test, MongoDB must be running on the default port, 27017.
  The following commands are an example of how to start a MongoDB server and then connect to it with the client shell.

  Issue the following command to start mongod and to check if it is up, connect to it with the MongoDB shell.
  ```shell
  mongosh --host <hostname or IP address> --port 27017
  ```
The output should be similar to:
  ```shell
  Current Mongosh Log ID:	61e05ef9edddf3d8aac307aa
  Connecting to:		mongodb://<hostname or IP address>:27017/?directConnection=true&serverSelectionTimeoutMS=2000
  Using MongoDB:		5.0.2
  Using Mongosh:		1.0.6
  ...
  test>
  ```

#### 2.2) The Test Code

  Create a file named `test.c` with the content shown below. This code connects to a MongoDB server, inserts some documents and then queries the database to read them back and display them.
  If you are connecting to a remote server then you need to substitute the `localhost` with the hostname or IP address of the MongoDB server.
  ```
#include <bson.h>
#include <mongoc.h>
#include <stdio.h>

const char* server="localhost";
const char* test_db="ibm_test_db";
const char* collection_name="mongodb_c_driver";

int main (int argc, char *argv[])
{
    mongoc_client_t *client;
    mongoc_collection_t *collection;
    mongoc_cursor_t *cursor;
    bson_error_t error;
    bson_oid_t oid;
    bson_t *doc, query;
    const bson_t *gotdoc;
    char *str;
    int i;
    char istr[2], server_addr[50];

    sprintf(server_addr, "mongodb://%s:27017/", server);

    mongoc_init ();

    client = mongoc_client_new (server_addr);

    collection = mongoc_client_get_collection (client, test_db, collection_name);

    if (!mongoc_collection_drop (collection, &error)) {
        printf ("%s\n", error.message);
    }

    doc = bson_new ();
    BSON_APPEND_UTF8 (doc, "company", "IBM");
    BSON_APPEND_UTF8 (doc, "project", "MongoDB Driver");
    BSON_APPEND_UTF8 (doc, "language", "C");
    BSON_APPEND_UTF8 (doc, "version", "1.21.2");

    if (!mongoc_collection_insert (collection, MONGOC_INSERT_NONE, doc, NULL, &error)) {
        printf ("%s\n", error.message);
    }
    bson_destroy (doc);

    for ( i = 0; i < 3; i++) {
        doc = bson_new ();
        sprintf (istr, "%d", i);
        BSON_APPEND_UTF8 (doc, "line", istr);

        if (!mongoc_collection_insert (collection, MONGOC_INSERT_NONE, doc, NULL, &error)) {
            printf ("%s\n", error.message);
        }
        bson_destroy (doc);
    }

    bson_init (&query);

    cursor = mongoc_collection_find_with_opts (collection, &query, NULL, NULL);

    while (mongoc_cursor_next (cursor, &gotdoc)) {
            str = bson_as_json (gotdoc, NULL);
        fprintf (stdout, "%s\n", str);
        bson_free (str);
    }

    bson_destroy (&query);

    mongoc_cursor_destroy (cursor);
    mongoc_collection_destroy (collection);
    mongoc_client_destroy (client);

    return 0;
}
  ```

#### 2.3) Execute

  Set environment variables:
  ```bash
  # For RHEL
  export LD_LIBRARY_PATH=/usr/local/lib64
  export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig
  # For Ubuntu
  export LD_LIBRARY_PATH=/usr/local/lib
  export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
  ```

  Compile and run the test program by:
  ```
  gcc -o test test.c $(pkg-config --libs --cflags libmongoc-1.0)
  ./test
  ```

  The output should be similar to this (Object ID will vary):
  ```shell
  { "_id" : { "$oid" : "61e0524e3e9c9dd14a788942" }, "company" : "IBM", "project" : "MongoDB Driver", "language" : "C", "version" : "1.21.2" }
{ "_id" : { "$oid" : "61e0524e3e9c9dd14a788943" }, "line" : "0" }
{ "_id" : { "$oid" : "61e0524e3e9c9dd14a788944" }, "line" : "1" }
{ "_id" : { "$oid" : "61e0524e3e9c9dd14a788945" }, "line" : "2" }
  ```

  _**Note:**_ More examples can be found [here](http://mongoc.org/libmongoc/current/tutorial.html#starting-mongodb) on the official mongoc tutorial page.

### References:
* [MongoDB C Driver](http://mongoc.org/)
* [MongoDB C Driver Installation](http://mongoc.org/libmongoc/current/installing.html)
