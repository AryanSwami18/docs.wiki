# Building Logstash

The instructions provided below specify the steps to build Apache Logstash v6.4.2 on Linux on IBM Z for following distributions:

* RHEL (6.10, 7.3, 7.4, 7.5)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 
  * _When following the steps below please use a standard permission user unless otherwise specified._

  * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

#### 1. Build using script

If you want to build Logstash using manual steps, go to STEP 2.

Use the following commands to build Logstash using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Logstash). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Logstash/build_logstash.sh

# Build Logstash
bash build_logstash.sh   [Provide -t option for executing build with tests]

```	
	
If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.


#### 2) Install dependencies

 *	RHEL 6.10
	```
	sudo yum install -y java-1.8.0-ibm java-1.8.0-ibm-devel wget unzip tar gcc make
	```

 *	RHEL (7.3, 7.4, 7.5)

	With IBM SDK:

	```
	sudo yum install -y java-1.8.0-ibm-devel ant wget unzip make gcc tar
	```  

	With OpenJDK:  
	```
	sudo yum install -y java-1.8.0-openjdk java-1.8.0-openjdk-devel ant wget unzip make gcc tar
	```
	
	With AdoptOpenJDK 
    ```bash
    sudo yum install ant wget unzip make gcc tar 
    ```
    * Download and install AdoptOpenJDK 8 (with hotspot or with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/nightly.html).

 
 *	SLES (12 SP3, 15)

	With IBM SDK:

	```
	sudo zypper install -y --type pattern Basis-Devel      # for SLES 12 SP3
	sudo zypper install -y java-1_8_0-ibm-devel ant wget unzip make gcc tar
	```

	With OpenJDK:  
	```
	sudo zypper install -y java-1_8_0-openjdk java-1_8_0-openjdk-devel ant wget unzip make gcc tar
	```
	
	With AdoptOpenJDK
    ```bash
    sudo zypper install ant wget unzip make gcc tar
    ```
    * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/nightly.html?variant=openjdk8&jvmVariant=openj9).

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
	
	With AdoptOpenJDK 
    ```bash
    sudo apt-get update
    sudo apt-get install ant make wget unzip tar gcc
    ```
    * Download and install AdoptOpenJDK 8 (with hotspot or with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/nightly.html).
	
 * Install Ant (for RHEL 6.10):
    ```bash
	cd /<source_root>/
	wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.9.10-bin.tar.gz
	tar -zxvf apache-ant-1.9.10-bin.tar.gz
	export ANT_HOME=`pwd`/apache-ant-1.9.10
    ```
    
#### 3) Set Environment Variables
      
```bash  
    export JAVA_HOME=<path to java>
    export PATH=$JAVA_HOME/bin:$PATH
    export PATH=$ANT_HOME/bin:$PATH  # for RHEL 6.10
``` 

#### 4) Build jffi

Jruby runs on JVM and needs a native library (libjffi-1.2.so: java foreign language interface). Get `jffi` source code and build with `ant`

```bash
    cd /<source_root>/
    wget https://github.com/jnr/jffi/archive/jffi-1.2.16.zip
    unzip -u jffi-1.2.16.zip 
    cd jffi-jffi-1.2.16
    ant

    #### Add libjffi-1.2.so to `LD_LIBRARY_PATH`
    export LD_LIBRARY_PATH=/<source_root>/jffi-jffi-1.2.16/build/jni/:$LD_LIBRARY_PATH
```


#### 5) Install Logstash

```bash
    cd /<source_root>/
    wget https://artifacts.elastic.co/downloads/logstash/logstash-6.4.2.zip
    unzip -u logstash-6.4.2.zip
    sudo mkdir -p /usr/local/logstash/
    sudo cp -Rf <source_root>/logstash-6.4.2 /usr/local/logstash
    sudo ln -s /usr/local/logstash/bin/logstash /usr/bin/
```


#### 6) Verify installation
```bash
logstash -V
```

_**NOTE :**_ AdoptOpenJDK yields better performance as compare to OpenJDK 8.

## References:

[logstash](https://www.elastic.co/products/logstash)
