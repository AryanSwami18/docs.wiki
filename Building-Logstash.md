# Building Logstash

The instructions provided below specify the steps to build Apache Logstash v6.2.4 on Linux on IBM Z for following distributions:

* RHEL (6.9, 7.3, 7.4, 7.5)
* SLES (11 SP4, 12 SP2, 12 SP3)
* Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 
  * _When following the steps below please use a standard permission user unless otherwise specified._

  * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and installing Logstash  
#### 1.1) Install dependencies


 *	RHEL 6.9
	```
	sudo yum install -y java-1.8.0-ibm.s390x java-1.8.0-ibm-devel.s390x wget unzip tar gcc make
	```

 *	RHEL (7.3, 7.4, 7.5)

	With IBM SDK:

	```
	sudo yum install -y java-1.8.0-ibm-devel.s390x ant wget unzip make gcc unzip tar
	```  

	With OpenJDK:  
	```
	sudo yum install -y java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x ant wget unzip make gcc tar
	```
	
	With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)
    ```bash
    sudo yum install ant wget unzip make gcc tar 
    ```
    * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).

 *	SLES 11 SP4  
	```
	sudo zypper install -y wget tar gcc make unzip wget-openssl1
	```

	* Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)

 
 *	SLES (12 SP2, 12 SP3)

	With IBM SDK:

	```
	sudo zypper install -y --type pattern Basis-Devel
	sudo zypper install -y java-1_8_0-ibm-devel ant wget unzip make gcc tar
	```

	With OpenJDK:  
	```
	sudo zypper install -y java-1_8_0-openjdk java-1_8_0-openjdk-devel ant wget unzip make gcc tar
	```
	
	With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)
    ```bash
    sudo zypper install ant wget unzip make gcc tar
    ```
    * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).

 *  Ubuntu (16.04, 18.04)

	With IBM SDK:
	```			
	sudo apt-get install -y ant make wget unzip tar gcc 
	```			
	* Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)

	With OpenJDK:
	```		
	sudo apt-get install -y ant make wget unzip tar gcc openjdk-8-jdk
	```
	
	With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)
    ```bash
    sudo apt-get update
    sudo apt-get install ant make wget unzip tar gcc
    ```
    * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).
	
 * Install other dependency for RHEL 6.9 and SLES 11 SP4 i.e. **Ant**:
    ```bash
	cd /<source_root>/
	wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.9.10-bin.tar.gz
	tar -zxvf apache-ant-1.9.10-bin.tar.gz
	export ANT_HOME=`pwd`/apache-ant-1.9.10
    ```
    
#### 1.2) Set Environment Variables
      
```bash  
    export JAVA_HOME=<path to java>
    export PATH=$JAVA_HOME/bin:$PATH
    export PATH=$ANT_HOME/bin:$PATH  # for RHEL 6.9 and SLES 11 SP4
``` 
#### 1.3) Download source code of Logstash

```bash
    cd /<source_root>/
    wget https://artifacts.elastic.co/downloads/logstash/logstash-6.2.4.zip
    unzip -u logstash-6.2.4.zip
```

 Jruby runs on JVM and needs a native library (libjffi-1.2.so: java foreign language interface). Get `jffi` source code and build with `ant`
```bash
    cd /<source_root>/
    wget https://github.com/jnr/jffi/archive/jffi-1.2.16.zip
    unzip -u jffi-1.2.16.zip 
    cd jffi-jffi-1.2.16
    ant
```
#### 1.4) Add libjffi-1.2.so to `LD_LIBRARY_PATH`
```bash
    export LD_LIBRARY_PATH=/<source_root>/jffi-jffi-1.2.16/build/jni/:$LD_LIBRARY_PATH
```
## Step 2: Run Logstash
```bash
cd /<source_root>/logstash-6.2.4
bin/logstash -V
```

_**NOTE :**_ AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)  yields better performance as compare to OpenJDK 8.

## References:

[logstash](https://www.elastic.co/products/logstash)
