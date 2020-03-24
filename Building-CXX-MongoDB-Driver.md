# Building CXX MongoDB Driver

The instructions provided below specify the steps to build CXX MongoDB Driver 3.4.1 on Linux on IBM Z for following distributions:

* RHEL (7.5, 7.6, 7.7, 8.0, 8.1)
* SLES (12 SP4, 12 SP5, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_ 
 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

### Step 1: Build and Install CXX MongoDB Driver 3.4.1

#### 1.1) Install dependencies	
  ```
  export SOURCE_ROOT=/<source_root>/
  ```   

* RHEL (7.5, 7.6, 7.7)
  ```shell
  sudo yum install -y cyrus-sasl-devel gcc-c++ git make openssl-devel pkgconfig snappy-devel tar wget 
  ```
  * CMake 3.3.2
  
    ```
	cd $SOURCE_ROOT
	wget https://cmake.org/files/v3.3/cmake-3.3.2.tar.gz
	tar -xzvf cmake-3.3.2.tar.gz
	cd cmake-3.3.2
	./bootstrap --prefix=/usr
	make
	sudo make install
    ```
    
* RHEL (8.0, 8.1)
  ```shell
  sudo yum install -y cyrus-sasl-devel gcc-c++ git make openssl-devel pkgconfig snappy-devel tar wget diffutils cmake
  ```
  
* SLES (12 SP4, 12 SP5, 15 SP1)
  ```shell
  sudo zypper install -y cmake cyrus-sasl-devel gcc-c++ git make libopenssl-devel pkg-config snappy-devel tar wget
  ```

* Ubuntu (16.04, 18.04, 19.10) 
  ```shell
  sudo apt-get update
  sudo apt-get install -y cmake gcc git libsasl2-dev libssl-dev libsnappy-dev make pkg-config tar wget
  ```

#### 1.2) Build and Install MongoDB C Driver
```shell
cd $SOURCE_ROOT
wget https://github.com/mongodb/mongo-c-driver/releases/download/1.14.0/mongo-c-driver-1.14.0.tar.gz
tar -xzvf mongo-c-driver-1.14.0.tar.gz
cd mongo-c-driver-1.14.0
mkdir cmake-build
cd cmake-build
cmake -DENABLE_AUTOMATIC_INIT_AND_CLEANUP=OFF ..
make
sudo make install
```

#### 1.3) Build and Install MongoDB CXX Driver
```shell
cd $SOURCE_ROOT
git clone https://github.com/mongodb/mongo-cxx-driver.git
cd mongo-cxx-driver
git checkout r3.4.1
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local ..
```
If you are using the default MNMLSTC polyfill and are installing to a directory requiring root permissions, you should install the polyfill with `sudo` before running `make` so you don’t have to run all of make with sudo:	
```shell
sudo make EP_mnmlstc_core
```
Once MNMLSTC is installed, or if you are using a different polyfill, build and install the driver:  
```shell
make
sudo make install
```    
    	
### Step 2: Basic validation test
The example code given below is used to perform a basic test to ensure that the CXX MongoDB Driver is working as expected, and can connect to, modify and query a MongoDB server. 
Instructions to install MongoDB can be found on their official website [here](https://docs.mongodb.com/manual/installation/).

#### 2.1) Starting MongoDB

  To run this validation test, MongoDB must be running on the default port, 27017. 
  The following commands are an example of how to start a MongoDB server and then connect to it with the client shell. 
  
  Issue the following command to start mongod and to check if it is up, connect to it with the MongoDB shell.
  ```shell
  mongod > /tmp/mongodb.log &
  mongo --host localhost --port 27017
  ```
  
  ```shell
  MongoDB shell version v4.2.3
  connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
  Implicit session: session { "id" : UUID("b80129a3-5a55-423e-a6bc-b33fcff9fcbb") }
  MongoDB server version: 4.2.3
  Welcome to the MongoDB shell.
  ...
  >
  ```
  
#### 2.2) The Test Code

Save the following source file with the filename `test.cpp` in any directory:  
If you are connecting to a remote server then you need to substitute the `localhost` with the hostname or IP address of the MongoDB server.  
```shell
#include <iostream>

#include <bsoncxx/builder/stream/document.hpp>
#include <bsoncxx/json.hpp>

#include <mongocxx/client.hpp>
#include <mongocxx/instance.hpp>

int main(int, char**) {
    mongocxx::instance inst{};
    mongocxx::client conn{mongocxx::uri("mongodb://localhost:27017")};

    bsoncxx::builder::stream::document document{};

    auto collection = conn["testdb"]["testcollection"];
    document << "hello" << "world";

    collection.insert_one(document.view());
    auto cursor = collection.find({});

    for (auto&& doc : cursor) {
        std::cout << bsoncxx::to_json(doc) << std::endl;
    }
}
```

#### 2.3) Compile and execute the test

Set environment variables:
```
# For RHEL and SLES
export LD_LIBRARY_PATH=/usr/local/lib64
export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig
# For Ubuntu
export LD_LIBRARY_PATH=/usr/local/lib
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
```

Compile and run the test program:
```shell
c++ --std=c++11 test.cpp -o test $(pkg-config --cflags --libs libmongocxx)
./test
```

The output should be similar to this (Object ID will vary):
```shell
{ "_id" : { "$oid" : "58f885a951e6e39b297d7ab2" }, "hello" : "world" }
```

## References
[Installing the mongocxx driver](http://mongocxx.org/mongocxx-v3/installation/)
