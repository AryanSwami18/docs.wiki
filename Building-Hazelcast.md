# Building Hazelcast

The DRAFT instructions provided below specify the steps to install [Hazelcast](https://github.com/hazelcast/hazelcast) version 3.10.6 on Linux on IBM Z for following distributions:
* Ubuntu (16.04)


_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


1. Install the dependencies
    * Ubuntu (16.04)
    ```shell
        sudo apt-get update
        sudo apt-get install tar wget maven git
    ```
    
    * Download and install AdoptOpenJDK 8 (with hotspot or with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html)
    
2. Set Environment Variables
    ```shell
    export JAVA_HOME=<path to java>
    export PATH=$JAVA_HOME/bin:$PATH
    ```
    
3. Build Hazelcast
    ```shell
     cd /<source_root>/
     git clone https://github.com/hazelcast/hazelcast.git
     cd hazelcast
     git checkout 3.10.6
     mvn clean install -DskipTests
    ```
    _**Note:**_ _Targets are generated at `/<source_root>/hazelcast/hazelcast-all/target/hazelcast-all-3.10.4.jar`, `/<source_root>/hazelcast/hazelcast/target/hazelcast-3.10.4.jar` and `/<source_root>/hazelcast/hazelcast-client/target/hazelcast-client-3.10.4.jar`_

3. Run Test (Optional)
    ```shell
    cd /<source_root>/hazelcast
    mvn clean install
    ```

### References:
https://github.com/hazelcast/hazelcast