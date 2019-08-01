# Building Apache Kafka  

_**General Notes:**_  
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _When following the steps below please use a standard permission user unless otherwise specified._

The binary for Apache Kafka version 2.12-2.3.0 can be downloaded from [here](https://kafka.apache.org/downloads).

## Step 1: Installing Apache Kafka

#### 1.1) Install dependencies

  * RHEL (6.10, 7.5, 7.6, 8.0)
	
     With IBM SDK
      
        sudo yum install -y wget tar java-1.8.0-ibm-devel java-1.8.0-ibm
		
	
     With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9 , OpenJDK11 with OpenJ9 and Hotspot) 
      
        sudo yum install -y wget tar   
     	  
       * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9 , OpenJDK11 with OpenJ9 and Hotspot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux)       
    
  
  * SLES (12 SP4, 15)
    
     With IBM SDK
      
        sudo zypper install -y wget tar java-1_8_0-ibm-devel
		 
     
     With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9 , OpenJDK11 with OpenJ9 and Hotspot)  
      
        sudo zypper install -y wget tar   
     
       * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9 , OpenJDK11 with OpenJ9 and Hotspot)  from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).  	 
      

  * Ubuntu (16.04, 18.04, 19.04)
    
     With IBM SDK
	      
        sudo apt-get update
        sudo apt-get -y install wget tar 
      
		 
	   * Download IBM Java 8 SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per the given link.
		
	
     With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9 , OpenJDK11 with OpenJ9 and Hotspot)  
      
        sudo apt-get -y install wget tar   
     
	* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9 , OpenJDK11 with OpenJ9 and Hotspot)  from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).  	 
      	
   
#### 1.2) Set environment variables

  ```bash
    export SOURCE_ROOT=/<source_root>/
    export JAVA_HOME=<path to java>
    export PATH=$JAVA_HOME/bin:$PATH
  ```

#### 1.3) Download and launch the two single node servers
Extract Apache Kafka binary tar to `$SOURCE_ROOT` and follow steps given below.
				
  ```bash
  cd $SOURCE_ROOT/<apache-kafka-directory>/
  bin/zookeeper-server-start.sh config/zookeeper.properties &  
  bin/kafka-server-start.sh config/server.properties &  
  ```
		
#### 1.4) Now create and list a simple test topic and messages file

  ```bash
  bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
  bin/kafka-topics.sh --list --zookeeper localhost:2181 
  ```

  Create a quick messages file (you can also enter it on the console) then produce those messages onto the test topic created earlier

  ```bash
  echo -e "Congratulations\nThe build is working\n\nWelcome to Apache Kafka with Linux on z Systems" > /tmp/msg.log
  bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test < /tmp/msg.log
  ```

#### 1.5) Run the consumer and check the results

  And finally run a consumer to pull these messages back off the node

  ```bash
  bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning --max-messages 4 
  ```

  You should see the following:

  ```bash
  Congratulations
  The build is working
			
  Welcome to Apache Kafka with Linux on z Systems
  Consumed 4 messages
  ```
		
_**Note:** If the producer is run to accept input from the console (without the `< /tmp/msg.log` part) and the consumer is run without `--max-messages 4` from two different terminals you can see response as you enter each line._  

## References:
http://kafka.apache.org/  
https://kafka.apache.org/quickstart
