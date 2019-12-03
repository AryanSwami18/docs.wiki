# Building Python MongoDB Driver
Below versions of Python MongoDB Driver are available in respective distributions at the time of creation of these build instructions:

*   RHEL 8.0 has `3.6.1`
*   Ubuntu 16.04 has `3.2`
*   Ubuntu 18.04 has `3.6.1`
*   Ubuntu 19.10 has `3.7.1`

The instructions provided below specify the steps to build Python MongoDB Driver (PyMongo) version 3.9.0 on Linux on IBM Z for the following distributions:
*   RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
*   SLES (12 SP4, 15, 15 SP1)
*   Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing PyMongo
#### 1.1) Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL 6.10
    ```shell
    sudo yum install -y wget git gcc curl
    ```
    *   Install Python 3.6.x  -- Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.6.x).  

    _**Note**: You may need to use `sudo env PATH=$PATH python3 /<command>/` in order to use Python 3.6.x on RHEL 6.10._

*   RHEL (7.5, 7.6, 7.7)
    ```shell
    sudo yum install -y gcc git python3-devel wget curl
    ``` 
    
*   RHEL 8.0
    ```shell
    sudo yum install -y gcc git python36-devel wget curl
    ``` 
 
*   SLES (12 SP4, 15, 15 SP1)
    ```shell
    sudo zypper install -y gcc git python3-devel wget 
    ```
   
*   Ubuntu (16.04, 18.04, 19.10)
    ```shell
    sudo apt-get update
    sudo apt-get install -y gcc git python3-dev wget curl python3-setuptools
    ```

#### 1.2) Download PyMongo source and Install

```shell
cd $SOURCE_ROOT
git clone git://github.com/mongodb/mongo-python-driver.git pymongo
cd pymongo
git checkout 3.9.0
sudo python3 setup.py install --prefix=/usr/      ( RHEL 8.0 only)
sudo python3 setup.py install
```
   
#### 1.4) Execute test cases 

Access to MongoDB Server is required to execute test cases.

*   If MongoDB Server is running on same machine, then execute the following:
    ```shell
    sudo python3 setup.py test
    ```

*   If MongoDB Server is running on remote machine, then execute the following:
    ```shell
    export DB_IP= <MongoDB_Server_IP>
    sudo -E python3 setup.py test
    ```
   
## Step 2: Basic validation test
    
The example code section given below is used to perform a basic test to ensure that the MongoDB Ruby Driver is working as expected, and can connect to, modify and query a MongoDB server. 
Instructions to install MongoDB can be found on their official website [here](https://docs.mongodb.com/manual/installation/).

#### 2.1) Prerequisites

To run this test, MongoDB must be running on the default port, 27017. 
The following commands are an example of how to start a MongoDB server and then connect to it with the client shell. 
  
Issue the following command to start mongod and to check if it is up, connect to it with the MongoDB shell.
```shell
mongod > /tmp/mongodb.log &
mongo --host localhost --port 27017
```
  
```shell
MongoDB shell version v4.0.9
connecting to: mongodb://localhost:27017/?gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("e5975020-2ebc-4576-800e-55ec3b780ba1") }
MongoDB server version: 4.0.9
Welcome to the MongoDB shell.
...
>
```
    
#### 2.2) The Test Code
    
Create a file named `test.py` with the content shown below.
If you are connecting to a remote server then you need to substitute the `localhost` with the hostname or IP address of the MongoDB server.

```shell
import pprint
import pymongo

from pymongo import MongoClient

server="localhost";
database="ibm_test_db";
collection="mongodb_python_driver";

serverdb="mongodb://" + server + ":27017/";

client = MongoClient(serverdb)
db = client[database];
db[collection].drop();

header = {"company": "IBM",
    "project": "MongoDB Driver",
    "language": "python",
    "version": "3.9.0"};

db[collection].insert_one(header);

for i in range (0, 3):
    doc = {"line": i};
    db[collection].insert_one (doc);

for gotdoc in db[collection].find():
    pprint.pprint(gotdoc);
```								

Execute the test program by:   
```shell
python3 test.py
```
    
Executing the test program should produce a similar output to this (the Object IDs will vary):
```shell
{'_id': ObjectId('5da9a16bd344339bfb40513f'),
'company': 'IBM',
'language': 'python',
'project': 'MongoDB Driver',
'version': '3.9.0'}
{'_id': ObjectId('5da9a16bd344339bfb405140'), 'line': 0}
{'_id': ObjectId('5da9a16bd344339bfb405141'), 'line': 1}
{'_id': ObjectId('5da9a16bd344339bfb405142'), 'line': 2}
```

## References:
* [Python MongoDB installation ](http://api.mongodb.com/python/current/installation.html)
