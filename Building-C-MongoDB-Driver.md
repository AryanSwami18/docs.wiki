# Building MongoDB C Driver

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

MongoDB C Driver can be installed with Package Manager as mentioned [here](http://mongoc.org/libmongoc/current/installing.html#install-libmongoc-with-a-package-manager)

_**Note:** MongoDB C Driver(v1.23.1) was verified at the time of creation of these instructions_

## Step 1: Install MongoDB C Driver

* RHEL (8.4, 8.6, 8.7, 9.0, 9.1)
  ```shell
  sudo yum install mongo-c-driver.s390x mongo-c-driver-devel.s390x gcc-c++ wget tar diffutils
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
    BSON_APPEND_UTF8 (doc, "version", "1.23.1");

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

  Compile and run the test program by:
  ```
  gcc -o test test.c $(pkg-config --libs --cflags libmongoc-1.0)
  ./test
  ```

  The output should be similar to this (Object ID will vary):
  ```shell
  { "_id" : { "$oid" : "61e0524e3e9c9dd14a788942" }, "company" : "IBM", "project" : "MongoDB Driver", "language" : "C", "version" : "1.23.1" }
{ "_id" : { "$oid" : "61e0524e3e9c9dd14a788943" }, "line" : "0" }
{ "_id" : { "$oid" : "61e0524e3e9c9dd14a788944" }, "line" : "1" }
{ "_id" : { "$oid" : "61e0524e3e9c9dd14a788945" }, "line" : "2" }
  ```

  _**Note:**_ More examples can be found [here](http://mongoc.org/libmongoc/current/tutorial.html#starting-mongodb) on the official mongoc tutorial page.

### References:
* [MongoDB C Driver](http://mongoc.org/)
* [MongoDB C Driver Installation](http://mongoc.org/libmongoc/current/installing.html)
