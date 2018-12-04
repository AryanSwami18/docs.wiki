# Building Elasticsearch

Below versions of Elasticsearch are available in respective distributions at the time of creation of these build instructions.

* Ubuntu 16.04 has `1.7.3`

The instructions provided below specify the steps to build [Elasticsearch](https://www.elastic.co/products/elasticsearch) 6.4.2 on Linux on IBM Z for following distributions:
* RHEL (7.3, 7.4, 7.5)
* SLES (12 SP3, 15) 
* Ubuntu (16.04, 18.04)

The binary for Elasticsearch version 6.4.2 can be downloaded from [here](https://www.elastic.co/downloads/elasticsearch). Please note that, starting of server as mentioned in Step 3 below is the only verification performed on the binary.

_**General Notes**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Building and installing Elasticsearch

#### 1) Build using script

If you want to build Elasticsearch using manual steps, go to STEP 2.

Use the following commands to build Elasticsearch using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Elasticsearch ). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Elasticsearch/build_elasticsearch.sh

# Build Elasticsearch
bash build_elasticsearch.sh   [Provide -t option for executing build with tests]

```	
	
If the build completes successfully, go to STEP 8. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.


#### 2) Install Build Dependencies

* RHEL (7.3, 7.4, 7.5)

  ```bash
  sudo yum install unzip curl which git gcc-c++ make automake autoconf libtool libstdc++-static tar wget patch libXt-devel libX11-devel texinfo ant ant-junit.noarch hostname
  ```
 
* SLES (12 SP3, 15)

  ```bash
  sudo zypper install tar wget unzip curl which git gcc-c++ patch libtool automake autoconf ccache xorg-x11-proto-devel xorg-x11-devel alsa-devel cups-devel libstdc++6-locale glibc-locale libstdc++-devel libXt-devel libX11-devel texinfo ant ant-junit.noarch make net-tools
  ```

* Ubuntu (16.04, 18.04)
 
  ```bash  
  sudo apt-get update
  sudo apt-get install tar wget unzip curl maven git make automake autoconf libtool  patch libx11-dev libxt-dev pkg-config texinfo locales-all ant hostname 
  ```

#### 3) Download and install AdoptOpenJDK (OpenJDK10 with HotSpot) [here](https://adoptopenjdk.net/nightly.html?variant=openjdk10&jvmVariant=hotspot)
_**Note:** At the time of creation of these build instructions, Elasticsearch was verified with  AdoptOpenJDK version (build 10.0.2+13-201809271310) ._  

#### 4) Set the environment variables 
```bash
unset JAVA_TOOL_OPTIONS
export LANG="en_US.UTF-8"
export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
export JAVA_HOME=/<path to AdoptOpenJDK 10>/        
export PATH=$JAVA_HOME/bin:$PATH
export _JAVA_OPTIONS="-Xmx10g"                        
export ANT_HOME=/usr/share/ant/                    #  for SLES
export PATH=$ANT_HOME/bin:$PATH                    #  for SLES 
```
	
#### 5) Download Elasticsearch source code and apply patch
```bash
cd /<source_root>/
git clone https://github.com/elastic/elasticsearch
cd elasticsearch
git checkout v6.4.2
```
Apply below patch to resolve `Error: Could not create the Java Virtual Machine`
```diff
diff --git a/distribution/src/config/jvm.options b/distribution/src/config/jvm.options
index e486735eb8f..e61281f2b22 100644
--- a/distribution/src/config/jvm.options
+++ b/distribution/src/config/jvm.options
@@ -102,4 +102,4 @@ ${error.file}
 9-:-Djava.locale.providers=COMPAT

 # temporary workaround for C2 bug with JDK 10 on hardware with AVX-512
-10-:-XX:UseAVX=2
+#10-:-XX:UseAVX=2
      } 
```
Apply below patch to resolve `StartupException: ElasticsearchException[X-Pack is not supported and Machine Learning is not available for [linux-s390x]`
```diff
diff --git a/distribution/src/config/elasticsearch.yml b/distribution/src/config/elasticsearch.yml
index 445c6f5..dbd20ee 100644
--- a/distribution/src/config/elasticsearch.yml
+++ b/distribution/src/config/elasticsearch.yml
@@ -86,3 +86,4 @@ ${path.logs}
 # Require explicit names when deleting indices:
 #
 #action.destructive_requires_name: true
+xpack.ml.enabled: false
```
	
#### 6) Build and Install
```bash
cd /<source_root>/elasticsearch
./gradlew assemble

sudo tar -C /usr/share/ -xf distribution/archives/tar/build/distributions/elasticsearch-6.4.2-SNAPSHOT.tar.gz
sudo mv /usr/share/elasticsearch-6.4.2-SNAPSHOT /usr/share/elasticsearch
sudo /usr/sbin/groupadd [username]        # If group is not already created
sudo chown [username]:[username] -R /usr/share/elasticsearch
sudo ln -sf /usr/share/elasticsearch/bin/elasticsearch /usr/bin/  #to access elasticsearch from anywhere
sudo ln -sf /usr/share/elasticsearch/bin/elasticsearch-env /usr/bin/ # elasticsearch calls this file internally
```


#### 7) Testing(Optional)
To execute tests, `JDK7` and `JDK8` are also required. Install and set `JAVA_HOME` as shown below._

* Download and install JAVA 7 from [here](http://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/)

* Install JAVA 8

   * RHEL
  ```bash
  sudo yum install java-1.8.0-openjdk java-1.8.0-openjdk-devel java-1.8.0-openjdk-headless
  ```

   * SLES 
  ```bash
  sudo zypper install java-1_8_0-openjdk-devel java-1_8_0-openjdk 
  ```

  * Ubuntu
  ```bash
  sudo apt-get install openjdk-8-jdk
  ```

* Set the environment variables
```bash
export JAVA7_HOME=/<path to JAVA 7>/  
export JAVA8_HOME=/<path to JAVA 8>/  
export JAVA10_HOME=/<path to AdoptOpenJDK 10>/ 
export PATH=$JAVA10_HOME/bin:$JAVA8_HOME/bin:$JAVA7_HOME/bin:$PATH      
```
	
* Run test cases
```bash
cd /<source_root>/elasticsearch
./gradlew check --continue -Dtests.haltonfailure=false
```	

If some test case fails with stack overflow error, export `_JAVA_OPTIONS="-Xss1g -Xmx10g"`

You may resolve some test case failures by increasing the timeout through command prompt as follows:

   ```bash 
   ./gradlew :core:test -Dtests.seed=EA6105E71255C23E  -Dtests.timeoutSuite=5000000! -Dtests.class=org.elasticsearch.cluster.routing.allocation.BalanceUnbalancedClusterTests -Dtests.method="testRun" -Dtests.security.manager=true -Dtests.locale=ar-BH -Dtests.timezone=America/Cordoba
   ```
   ```bash 
   ./gradlew :core:test -Dtests.seed=EA6105E71255C23E -Dtests.timeoutSuite=5000000! -Dtests.class=org.elasticsearch.search.geo.GeoShapeQueryTests -Dtests.method="testContainsShapeQuery" -Dtests.security.manager=true -Dtests.locale=sq -Dtests.timezone=Europe/Sarajevo	
   ```
_**Note:** Few extra unit test case failures are observed on s390x as X-Pack plugin is not supported and Machine Learning is not available for s390x._


#### 8) Starting Elasticsearch Server

```bash
elasticsearch --version 
elasticsearch 
```

_**Note:**  Elasticsearch needs to be run by a non-root user which has standard permission rights, hence we have changed the owner in the above step. Click [here](https://www.elastic.co/downloads/elasticsearch) to know more about starting the Elasticsearch service._   

## Installing Elasticsearch Curator client(Optional)  

Elasticsearch Curator can be used to curate, or manage, Elasticsearch indices and snapshots. It can be installed using below steps:

#### 1) Install dependencies

* RHEL (7.3, 7.4, 7.5)
   ```bash
   sudo yum install -y python-setuptools  
   sudo easy_install pip  
   ```
* SLES (12 SP3, 15)
   ```bash
   sudo zypper install -y python-pip python-devel  
   ```
* Ubuntu (16.04, 18.04)
   ```bash  
   sudo apt-get update
   sudo apt-get install -y python-pip 
   ```
#### 2) Install Elasticsearch Curator  

```bash  
  sudo pip install elasticsearch-curator
```

## References:
https://www.elastic.co/downloads/elasticsearch

https://www.elastic.co/guide/en/elasticsearch/client/curator/5.x/about.html