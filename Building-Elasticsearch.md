# Building Elasticsearch

Below versions of Elasticsearch are available in respective distributions at the time of creation of these build instructions.

*   Ubuntu 16.04 has `1.7.3`

The instructions provided below specify the steps to build [Elasticsearch](https://www.elastic.co/products/elasticsearch) 7.2.0 on Linux on IBM Z for following distributions:

*   RHEL (7.4, 7.5, 7.6)
*   SLES (12 SP4, 15)
*   Ubuntu (16.04, 18.04)

The binary for Elasticsearch version 7.2.0 can be downloaded from [here](https://www.elastic.co/downloads/elasticsearch). Please note that, starting of server as mentioned in Step 9 below is the only verification performed on the binary.

_**General Notes**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and installing Elasticsearch

### 1) Build using script

If you want to build Elasticsearch using manual steps, go to STEP 2.

Use the following commands to build Elasticsearch using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Elasticsearch ). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Elasticsearch/7.2.0/build_elasticsearch.sh

# Build Elasticsearch
bash build_elasticsearch.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 8. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.


### 2) Install Build Dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.4, 7.5, 7.6)
    ```bash
    sudo yum install -y curl git gzip tar wget
    ```

*   SLES (12 SP4, 15)
    ```bash
    sudo zypper install -y curl git gzip tar wget
    ```

*   Ubuntu (16.04, 18.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y curl git gzip tar wget
    ```

### 3) Install AdoptOpenJDK

Download and install OpenJDK 12 with HotSpot [here](https://adoptopenjdk.net/releases.html?variant=openjdk12&jvmVariant=hotspot#s390x_linux).  
_**Note:** At the time of creation of these build instructions, Elasticsearch was verified with AdoptOpenJDK 12 version (build 12.0.1+12)._

### 4) Set the environment variables

```bash
unset JAVA_TOOL_OPTIONS
export LANG="en_US.UTF-8"
export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
export JAVA_HOME=/<Path to AdoptOpenJDK 12>/
export JAVA12_HOME=/<Path to AdoptOpenJDK 12>/
export PATH=$JAVA_HOME/bin:$PATH
```
_**Note:** Ensure system locale is set up correctly for Elasticsearch to build without encoding errors._

### 5) Download Elasticsearch and apply patches

```bash
cd $SOURCE_ROOT
git clone https://github.com/elastic/elasticsearch
cd elasticsearch
git checkout v7.2.0
```

Apply below patch to generate tar with s390x suffix. Create patch file `build_gradle_patch.diff`:
```diff
diff --git a/distribution/archives/build.gradle b/distribution/archives/build.gradle
index 14a7e566587..cd464109c50 100644
--- a/distribution/archives/build.gradle
+++ b/distribution/archives/build.gradle
@@ -173,7 +173,7 @@ task buildLinuxTar(type: Tar) {

 task buildOssLinuxTar(type: Tar) {
   configure(commonTarConfig)
-  archiveClassifier = 'linux-x86_64'
+  archiveClassifier = 'linux-s390x'
   with archiveFiles(modulesFiles(true, 'linux'), 'tar', 'linux', true, true)
 }
```  
```  
git apply build_gradle_patch.diff
```  

Apply below patch to calculate no. of physical cores on s390x. Create patch file `build_patch.diff`:
```diff
diff --git a/buildSrc/src/main/groovy/org/elasticsearch/gradle/BuildPlugin.groovy b/buildSrc/src/main/groovy/org/elasticsearch/gradle/BuildPlugin.groovy
index d02d9d417c9..f8824c2eb12 100644
--- a/buildSrc/src/main/groovy/org/elasticsearch/gradle/BuildPlugin.groovy
+++ b/buildSrc/src/main/groovy/org/elasticsearch/gradle/BuildPlugin.groovy
@@ -1062,7 +1062,16 @@ class BuildPlugin implements Plugin<Project> {
     }
 
     private static int numberOfPhysicalCores(Project project) {
-        if (project.file("/proc/cpuinfo").exists()) {
+        if ('s390x'.equals(System.getProperty('os.arch'))) {
+         // Ask s390x to count physical CPUs for us
+         ByteArrayOutputStream stdout = new ByteArrayOutputStream();
+         project.exec{
+             executable 'nproc'
+             args '--all'
+             standardOutput = stdout
+         }
+            return Integer.parseInt(stdout.toString('UTF-8').trim())
+        } else if (project.file("/proc/cpuinfo").exists()) {
             // Count physical cores on any Linux distro ( don't count hyper-threading )
             Map<String, Integer> socketToCore = [:]
             String currentID = ""

```
```
git apply build_patch.diff
```

### 6) Build

```bash
cd $SOURCE_ROOT/elasticsearch
./gradlew -p distribution/archives/oss-linux-tar assemble --parallel
```

### 7) Testing (Optional)

```bash
cd $SOURCE_ROOT/elasticsearch
./gradlew test -Dtests.haltonfailure=false
```

_**Note:**_
*   _Run `export JAVA_OPTIONS="-Xss1g -Xmx10g"`, if there is an stack overflow error._
*   _Some X-Pack test cases will fail as X-Pack plugins are not supported on s390x, such as Machine Learning features._
*   _To execute tests using JDK 11 runtime, install JDK 11 and set `JAVA11_HOME` and `RUNTIME_JAVA_HOME` pointing to the Java home of a JDK 11 installation._
*   _For more information regarding Elasticsearch testing, please refer to their testing [documentation](https://github.com/elastic/elasticsearch/blob/master/TESTING.asciidoc)._


### 8) Install Elasticsearch

```
cd $SOURCE_ROOT/elasticsearch
sudo mkdir /usr/share/elasticsearch
sudo tar -xzf distribution/archives/oss-linux-tar/build/distributions/elasticsearch-oss-7.2.0-SNAPSHOT-linux-s390x.tar.gz -C /usr/share/elasticsearch --strip-components 1
sudo ln -sf /usr/share/elasticsearch/bin/* /usr/bin/

sudo groupadd [username] 
sudo chown [username]:[username] -R /usr/share/elasticsearch/
```

### 9) Verify Elasticsearch Server

```
> elasticsearch --version
> Version: 7.2.0-SNAPSHOT, Build: oss/tar/508c38a/2019-07-02T19:53:25.172658Z, JVM: 12.0.1
```

Use `curl -X GET http://localhost:9200/` when running Elasticsearch. The output should be similar to this:
```
{
  "name" : "01c363f9cfa6",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "ZkwawoJVRcSgNAmjyeybYw",
  "version" : {
    "number" : "7.2.0-SNAPSHOT",
    "build_flavor" : "oss",
    "build_type" : "tar",
    "build_hash" : "508c38a",
    "build_date" : "2019-07-02T19:53:25.172658Z",
    "build_snapshot" : true,
    "lucene_version" : "8.0.0",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

### 10) Start Elasticsearch Server

```bash
elasticsearch
```
_**Note:**_
*   _Elasticsearch needs to be run by a non-root user which has standard permission rights, hence we have changed the owner in the above step._

## Installing Elasticsearch Curator client (Optional)  

Elasticsearch Curator can be used to curate, or manage, Elasticsearch indices and snapshots. It can be installed using below steps:

### 1) Install dependencies

*   RHEL (7.4, 7.5, 7.6)
    ```bash
    sudo yum install -y python-setuptools
    sudo easy_install pip
    ```

*   SLES (12 SP4, 15)
    ```bash
    sudo zypper install -y python-devel python-setuptools
    sudo easy_install pip
    ```

*   Ubuntu (16.04, 18.04)
    ```bash  
    sudo apt-get update
    sudo apt-get install -y python-pip
    ```

### 2) Install Elasticsearch Curator  

```bash  
sudo pip install elasticsearch-curator
```

## References:
[https://www.elastic.co/products/elasticsearch](https://www.elastic.co/products/elasticsearch)  
[https://www.elastic.co/guide/en/elasticsearch/client/curator/5.x/index.html](https://www.elastic.co/guide/en/elasticsearch/client/curator/5.x/index.html)
