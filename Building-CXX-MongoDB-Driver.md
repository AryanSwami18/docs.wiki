# Building CXX MongoDB Driver

The instructions provided below specify the steps to build CXX MongoDB Driver r3.2.0 on Linux on IBM Z for following distributions:

* RHEL (7.3, 7.4, 7.5)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_ 
 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory  `/<source_root>/`  will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Build and Install CXX MongoDB Driver r3.2.0

#### 1.1) Install dependencies	

* RHEL (7.3, 7.4, 7.5)
	```shell
	sudo yum install -y openssl-devel cyrus-sasl-devel pkgconfig wget curl tar git automake boost-devel libtool gcc-c++ make which autoconf
	```
  
* SLES (12 SP3)
	```shell
	sudo zypper install -y automake boost-devel libtool gcc-c++ git make openssl-devel cyrus-sasl-devel pkgconfig wget which curl 
	```
* SLES (15)
	```shell
	sudo zypper install -y automake boost-devel libtool gcc-c++ git make openssl-devel cyrus-sasl-devel pkgconfig wget which curl cmake
	```  
	
* Ubuntu 16.04 
	```shell
	sudo apt-get update
	sudo apt-get install -y libboost-dev openssl libpkgconfig-perl libclang1-4.0 git libtool wget tar  dh-autoreconf pkg-config curl
	```
	
* Ubuntu (18.04)
	```shell
	sudo apt-get update
	sudo apt-get install -y libboost-dev openssl libpkgconfig-perl libclang1-4.0 git libtool wget tar  dh-autoreconf pkg-config curl cmake
	```
	

#### 1.2) Build and Install cmake 3.7.1 

* RHEL, SLES and Ubuntu (16.04)

```shell
     wget https://cmake.org/files/v3.7/cmake-3.7.1.tar.gz
     tar xzf cmake-3.7.1.tar.gz && cd cmake-3.7.1
     ./bootstrap --prefix=/usr
     gmake && sudo gmake install -e LD_LIBRARY_PATH=/opt/gcc4.8/lib64/       ### For RHEL and SLES 12SP3
     make && sudo make install -e LD_LIBRARY_PATH=/opt/gcc4.8/lib64/         ### For Ubuntu 16.04 
     cmake --version
```

#### 1.3) Build and Install C Driver

```shell
     cd /<source_root>/
     git clone https://github.com/mongodb/mongo-c-driver.git
     cd mongo-c-driver
     git checkout r1.9
     ./autogen.sh
     ./configure --prefix=/usr --libdir=/usr/lib64       ### For RHEL 
     ./configure                                         ### For Ubuntu and SLES
     make && sudo make install	
```
    
#### 1.4) Build and Install CXX MongoDB driver
	
```shell
     cd /<source_root>
     curl -OL https://github.com/mongodb/mongo-cxx-driver/archive/r3.2.0.tar.gz
     tar -xzf r3.2.0.tar.gz
     cd mongo-cxx-driver-r3.2.0/build
     cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local ..  
```

_**Note:** If you are using the default MNMLSTC polyfill and are installing to a directory requiring root permissions, you should install the polyfill with `sudo` before running `make` so you don’t have to run all of make with sudo:_  
	
```shell
	sudo make EP_mnmlstc_core
```

Once MNMLSTC is installed, or if you are using a different polyfill, build and install the driver:  

```shell
	make && sudo make install
```    
    	
### Step 2: Basic validation test
The example code section given below is used to perform a basic test to ensure that the CXX MongoDB Driver is working as expected, and can connect to, modify and query a MongoDB server. 

#### 2.1) Prerequisites

The MongoDB Driver needs access to a running MongoDB server, either on your local server or a remote system.
Download MongoDB binaries from [here](https://repo.mongodb.com), install them and run MongoDB server.

#### 2.2) Test code  

Save the following source file with the filename test.cpp underneath any directory:

```shell
     #include <iostream>
     #include <bsoncxx/builder/stream/document.hpp>
     #include <bsoncxx/json.hpp>
     #include <mongocxx/client.hpp>
     #include <mongocxx/instance.hpp>

     int main(int, char**) {
		mongocxx::instance inst{};
		mongocxx::client conn{mongocxx::uri{}};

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
Compile the test program with following command:
	
```shell
     export LD_LIBRARY_PATH=/usr/local/lib/
     export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
     c++ --std=c++11 test.cpp -o test $(pkg-config --cflags --libs libmongocxx)
```
_**Note:**_	
The default location of pkg-config is `/usr/local`. If installed to different path then set the PKG_CONFIG_PATH environment variable accordingly:
```shell
     export PKG_CONFIG_PATH="$MY_INSTALL_PREFIX/lib/pkgconfig"
```

Execute the test program with following command:

```shell
    ./test
```
Executing the script should produce output similar to this:

```shell
    { "_id" : { "$oid" : "58f885a951e6e39b297d7ab2" }, "hello" : "world" }
```

## References
[Installing the mongocxx driver](https://mongodb.github.io/mongo-cxx-driver/mongocxx-v3/installation/)