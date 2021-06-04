# Building Apache Ignite 

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._     
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Ignite binaries are available and can be downloaded from [here](https://ignite.apache.org/download.cgi#binaries). Following are the dependencies to be installed. 
 
_**Note:** Apache Ignite(v2.10.0) was verified at the time of creation of these instructions_

####  1. Install Java (RHEL(7.8, 7.9, 8.1, 8.2, 8.3), SLES(12 SP5, 15 SP2), Ubuntu(18.04, 20.04, 20.10))
  * Download and install AdoptOpenJDK 11 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=openj9#s390x_linux)  
      _**Note:** At the time of creation of these build instructions Apache Ignite was verified with AdoptOpenJDK version (build 
jdk-11.0.10+9) ._


#### 2. Start a node
To start an Ignite node, unzip binary to `$SOURCE_ROOT` and follow the steps given below.   
  ```sh
  export SOURCE_ROOT=/<source_root>/
  export IGNITE_HOME=$SOURCE_ROOT/<apache_ignite_binary_folder>
  cd $SOURCE_ROOT/<apache_ignite_binary_folder>
  bin/ignite.sh  
  ```

#### References:
* https://ignite.apache.org/  
* https://github.com/apache/ignite  
* https://apacheignite.readme.io/docs/getting-started  
