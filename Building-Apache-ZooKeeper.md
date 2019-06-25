# Building Apache ZooKeeper

Below versions of Apache ZooKeeper are available in respective distributions at the time of creation of these instructions:

* Ubuntu 16.04 has `3.4.8`
* Ubuntu 18.04 has `3.4.10` 
* Ubuntu 19.04 has `3.4.13` 

#### _General Notes:_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

Apache ZooKeeper binaries are available and can be downloaded from [here](https://archive.apache.org/dist/zookeeper/). To use these binaries, different Java flavors can be installed on mentioned distributions.

#### 1. Install Java  

* RHEL (6.10)
  ```bash
  sudo yum install -y java-1.8.0-ibm
  ```

* RHEL (7.4, 7.5, 7.6)
  ```bash
  sudo yum install -y java-11-openjdk
  ```

* SLES (12 SP4, 15) and Ubuntu (16.04)
    *   Download and install AdoptOpenJDK 11 with OpenJ9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=openj9#s390x_linux).
  
* Ubuntu (18.04, 19.04)
  ```bash
  sudo apt-get update
  sudo apt-get install -y openjdk-11-jdk
  ``` 
  
#### 2. Set Environment Variables
      
```shell  
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
``` 

#### 3. Start server  
  
To start the server, extract binary tar to `/<source_root>/` and follow steps given below.   
   ```bash
   cd /<source_root>/<apache_zookeeper_binary_folder>/
   mv conf/zoo_sample.cfg conf/zoo.cfg

   bin/zkServer.sh start
   bin/zkCli.sh
   ```

_**Note:** User can rename existing sample config file or create their own zoo.cfg._

### References:

https://zookeeper.apache.org/