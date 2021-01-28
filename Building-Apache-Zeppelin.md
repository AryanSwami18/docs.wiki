# Building Apache Zeppelin
​
#### _General Notes:_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

[Apache Zeppelin](https://zeppelin.apache.org/) binaries are available and can be downloaded from [here](https://mirrors.estointernet.in/apache/zeppelin/). To use these binaries, different Java flavors can be installed on mentioned distributions.
​
#### Step 1: Install Java  
```bash
 export SOURCE_ROOT=/<source_root>/
```
	
* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
​
  * With Open JDK:
    ```
    sudo yum install -y java-1.8.0-openjdk-devel 
    ```
	
  * With AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9)  
    ```shell
    sudo apt-get -y install wget tar
	```
	* Download and install AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9)  from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=openj9#s390x_linux).	
​
* Ubuntu (18.04, 20.04, 20.10)
​
  * With Open JDK
    ```
    sudo apt-get update
    sudo apt-get install -y openjdk-8-jdk-headless openjdk-8-jdk
    ```
	
  * With AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9)  
    ```shell
    sudo apt-get -y install wget tar 
	```
	* Download and install AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9)  from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=openj9#s390x_linux).

#### Step 2: Set Environment Variables
```bash
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
```
 	    	
#### Step 3: Start Apache Zeppelin  
Extract Apache Zeppelin binary tar to $SOURCE_ROOT and follow steps given below.
```bash
cd $SOURCE_ROOT/<Apache Zeppelin_binary_folder>/
bin/zeppelin-daemon.sh start      # Start the server
bin/zeppelin-daemon.sh status     # Check status of server
bin/zeppelin-daemon.sh stop       # Stop the server
```

 Open ```http://<ip_address>:8080/``` in your browser to access Web UI.  
  
_**Note:**_ In order to access Zeppelin UI through web browser, you might need to change `ZEPPELIN_ADDR` to `0.0.0.0` by `export ZEPPELIN_ADDR="0.0.0.0"`.
​
### References
* https://zeppelin.apache.org/ 