<!---PACKAGE:Elasticsearch--->
<!---DISTRO:SLES 12.x:2.4--->
<!---DISTRO:RHEL 7.x:2.4--->
<!---DISTRO:Ubuntu 16.x:2.4--->

# Building Elasticsearch

Below versions of Elasticsearch are available in respective distributions at the time of this recipe creation:

*    Ubuntu 16.04 has `1.7.3`

The instructions provided below specify the steps to build [Elasticsearch](https://www.elastic.co/products/elasticsearch) 5.2 on Linux on the IBM z Systems for 
* RHEL (7.1,7.2,7.3)
* SLES (12 SP1,12 SP2) 
* Ubuntu (16.04 ,16.10)

##### General Notes
      
i) When following the steps below please use a standard permission user unless otherwise specified.

ii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it.

#### Install Build Dependencies

1. RHEL (7.1,7.2,7.3)
    
    	sudo yum install java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x tar wget unzip curl which git gcc-c++ make automake autoconf libtool libstdc++-static tar wget patch words libXt-devel libX11-devel texinfo ant ant-junit.noarch 
        
2. SLES (12 SP1,12 SP2 )
  
    	sudo zypper install java-1_8_0-openjdk java-1_8_0-openjdk-devel tar wget unzip curl which git tar words gcc-c++ patch libtool automake autoconf ccache java-1_8_0-openjdk-devel xorg-x11-proto-devel xorg-x11-devel alsa-devel cups-devel libffi48-devel libstdc++6-locale glibc-locale libstdc++-devel libXt-devel libX11-devel texinfo ant ant-junit.noarch 

3. Ubuntu (16.04, 16.10)
  
    	sudo apt-get update
        sudo apt-get install tar wget unzip curl maven openjdk-8-jdk openjdk-8-jre  git make automake autoconf libtool  patch libx11-dev libxt-dev pkg-config texinfo locales-all ant ant-junit.noarch 

#### Get Gradle 2.13

1. Download Gradle 2.13 and add to the path
	
	```
    cd /<source_root>/
	wget https://services.gradle.org/distributions/gradle-2.13-bin.zip
	unzip gradle-2.13-bin.zip
	export PATH=$PATH:<source_root>/gradle-2.13/bin
	```

2. Set the environment variable 
	
	```
	unset JAVA_TOOL_OPTIONS
	export LANG="en_US.UTF-8"
    export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
	export JAVA_HOME=/usr/lib/jvm/java (Only for RHEL(7.1,7.2,7.3))
	export JAVA_HOME=/usr/lib64/jvm/java ((Only for SLES(12 SP1,12 SP2))
	export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-s390x (Only for Ubuntu (16.04,16.10))
	export _JAVA_OPTIONS="-Xmx10g"
	```
	
####  Obtain required version of Elasticsearch

1. Download Elasticsearch

	```
	cd /<source_root>/
    git clone https://github.com/elastic/elasticsearch
	cd elasticsearch
    git checkout v5.2.0
	```
	
#### Build the package
	
	cd /<source_root>/elasticsearch
	gradle assemble
	
	
#### Testing(Optional)

1.  Build JNA

	```
	cd /<source_root>/
	git clone https://github.com/java-native-access/jna.git
	cd jna
        git checkout 4.3.0
	ant
	```
	
2.  Replace the jar files

	```
	cd $HOME/.gradle/caches/modules-2/files-2.1/net.java.dev.jna/jna/4.2.2/5012450aee579c3118ff09461d5ce210e0cdc2a9 
	mv jna-4.2.2.jar jna-4.2.2.jar.old
	cp /<source_root>/jna/build/jna.jar jna-4.2.2.jar 
	```
	
3. Run Network test cases
  
    ```
	 cd /<source_root>/elasticsearch
	 gradle test --continue -Dtests.haltonfailure=false -Dtests.es.node.mode=network 
	```	
	
4. Run Local test cases
  
    ```
	 cd /<source_root>/elasticsearch
	 gradle test --continue -Dtests.haltonfailure=false -Dtests.es.node.mode=local 
	```	
_**Note:**_ You may resolve some test case failures by increasing the timeout through command promt as follows:

    * gradle :modules:transport-netty4:test -Dtests.seed=EEA86A3C2EE16CB8 -Dtests.class=org.elasticsearch.traport.netty4.Netty4ScheduledPingTests -Dtests.method="testScheduledPing" -Dtests.security.manager=true  -Dtests.timeoutSuite=4050000! -Dtests.locale=ko -Dtests.timezone=Atlantic/Stanley

    * gradle :core:test -Dtests.seed=AA0DD1BE22656DC1 -Dtests.class=org.elasticsearch.cluster.routing.allocation.BalanceUnbalancedClusterTests -Dtests.method="testRun" -Dtests.security.manager=true -Dtests.timeoutSuite=5000000! -Dtests.locale=en-IE -Dtests.timezone=Atlantic/Faeroe
	
	* gradle :modules:reindex:test -Dtests.seed=814140C42DB27BC -Dtests.class=org.elasticsearch.index.reindex.AsyncBulkByScrollActionTests -Dtests.method="testScrollDelay" -Dtests.security.manager=true -Dtests.locale=ar-YE -Dtests.timezone=America/Bogota -Dtests.timeoutSuite=4500000!

_**Note:**_  Click [here](https://www.elastic.co/downloads/elasticsearch) to know more about starting the Elasticsearch service.

#### References:
https://www.elastic.co/downloads/elasticsearch
