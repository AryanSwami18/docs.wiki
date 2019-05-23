# Building Logstash

The instructions provided below specify the steps to build Logstash v7.0.0 on Linux on IBM Z for following distributions:

* RHEL (6.10, 7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 
  * _When following the steps below please use a standard permission user unless otherwise specified._

  * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

#### 1) Build using script

If you want to build Logstash using manual steps, go to STEP 2.

Use the following commands to build Logstash using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Logstash). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Logstash/7.0.0/build_logstash.sh

# Build Logstash
bash build_logstash.sh   

```

If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.


#### 2) Install dependencies
  ```
  export SOURCE_ROOT=/<source_root>/
  ```

 *	RHEL 6.10
	```
	sudo yum install -y java-1.8.0-ibm java-1.8.0-ibm-devel wget zip unzip tar gcc make
	```

 *	RHEL (7.4, 7.5, 7.6)

	With IBM SDK:

	```
	sudo yum install -y java-1.8.0-ibm-devel ant wget zip unzip make gcc tar
	```  

	With OpenJDK:  
	```
	sudo yum install -y java-1.8.0-openjdk java-1.8.0-openjdk-devel ant wget zip unzip make gcc tar
	```

	With AdoptOpenJDK
    ```bash
    sudo yum install -y ant wget zip unzip make gcc tar
    ```
    * Download and install AdoptOpenJDK 8 (with hotspot or with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/nightly.html).


 *	SLES (12 SP4, 15)

	With IBM SDK:

	```
	sudo zypper install -y --type pattern Basis-Devel      # for SLES 12 SP4
	sudo zypper install java-1_8_0-ibm-devel ant wget zip unzip make gcc tar
	```

	With OpenJDK:  
	```
	sudo zypper install -y java-1_8_0-openjdk java-1_8_0-openjdk-devel ant wget zip unzip make gcc tar
	```

	With AdoptOpenJDK
    ```bash
    sudo zypper install -y ant wget zip unzip make gcc tar
    ```
    * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/nightly.html?variant=openjdk8&jvmVariant=openj9).

 *  Ubuntu (16.04, 18.04)

	With IBM SDK:
	```			
	sudo apt-get install -y ant make wget zip unzip tar gcc
	```			
	* Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)

	With OpenJDK:
	```		
	sudo apt-get install -y ant make wget zip unzip tar gcc openjdk-8-jdk
	```

	With AdoptOpenJDK
    ```bash
    sudo apt-get update
    sudo apt-get install -y ant make wget zip unzip tar gcc
    ```
    * Download and install AdoptOpenJDK 8 (with hotspot or with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/nightly.html).

 * Install Ant (for RHEL 6.10):
    ```bash
	cd $SOURCE_ROOT
	wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.10.0-bin.tar.gz
	tar -zxvf apache-ant-1.10.0-bin.tar.gz
	export ANT_HOME=`pwd`/apache-ant-1.10.0
    ```

#### 3) Set Environment Variables

```bash  
    export JAVA_HOME=<path to java>
    export PATH=$JAVA_HOME/bin:$PATH
    export PATH=$ANT_HOME/bin:$PATH  # for RHEL 6.10
```

#### 4) Jruby runs on JVM and needs a native library (libjffi-1.2.so: java foreign language interface). Get `jffi` source code and build. 
```bash
    cd $SOURCE_ROOT
    wget https://github.com/jnr/jffi/archive/jffi-1.2.18.zip
    unzip -u jffi-1.2.18.zip
    cd jffi-jffi-1.2.18
    ant
```
 Add libjffi-1.2.so to `LD_LIBRARY_PATH`
```bash
    export LD_LIBRARY_PATH=/$SOURCE_ROOT/jffi-jffi-1.2.18/build/jni/:$LD_LIBRARY_PATH
```

#### 5) Download Logstash Binary , copy types.conf to platform.conf and re-create jruby-complete jar
```bash
    cd $SOURCE_ROOT
    wget https://artifacts.elastic.co/downloads/logstash/logstash-7.0.0.zip
    unzip -u logstash-7.0.0.zip
	
	cd $SOURCE_ROOT/logstash-7.0.0/logstash-core/lib/jars
	unzip -d jruby-complete-9.2.6.0.jar-dir jruby-complete-9.2.6.0.jar
	cd $SOURCE_ROOT/logstash-7.0.0/logstash-core/lib/jars/jruby-complete-9.2.6.0.jar-dir/META-INF/jruby.home/lib/ruby/stdlib/ffi/platform/s390x-linux
	cp -n types.conf platform.conf
	cd $SOURCE_ROOT/logstash-7.0.0/logstash-core/lib/jars/jruby-complete-9.2.6.0.jar-dir
	zip -r jruby-complete-9.2.6.0.jar *
	mv -f jruby-complete-9.2.6.0.jar ..
	rm -rf $SOURCE_ROOT/logstash-7.0.0/logstash-core/lib/jars/jruby-complete-9.2.6.0.jar-dir
			
    sudo ln -s $SOURCE_ROOT/logstash-7.0.0/bin/logstash /usr/bin/
```


#### 6) Verify
```bash
logstash -V
```

_**NOTE :**_ AdoptOpenJDK yields better performance as compare to OpenJDK 8.

## References:

[logstash](https://www.elastic.co/products/logstash)
