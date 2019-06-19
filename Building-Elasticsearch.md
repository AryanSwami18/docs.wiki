# Building Elasticsearch

Below versions of Elasticsearch are available in respective distributions at the time of creation of these build instructions.

* Ubuntu 16.04 has `1.7.3`

The instructions provided below specify the steps to build [Elasticsearch](https://www.elastic.co/products/elasticsearch) 7.0.1 on Linux on IBM Z for following distributions:
* RHEL (7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04)

The binary for Elasticsearch version 7.0.1 can be downloaded from [here](https://www.elastic.co/downloads/elasticsearch). Please note that, starting of server as mentioned in Step 8 below is the only verification performed on the binary.

_**General Notes**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and installing Elasticsearch

### 1) Build using script

If you want to build Elasticsearch using manual steps, go to STEP 2.

Use the following commands to build Elasticsearch using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Elasticsearch ). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Elasticsearch/7.0.1/build_elasticsearch.sh

# Build Elasticsearch
bash build_elasticsearch.sh   [Provide -t option for executing build with tests]

```

If the build completes successfully, go to STEP 8. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.


### 2) Install Build Dependencies

* RHEL (7.4, 7.5, 7.6)

  ```bash
  sudo yum install unzip curl which git gcc-c++ make automake autoconf libtool libstdc++-static tar wget patch libXt-devel libX11-devel texinfo ant ant-junit.noarch hostname
  ```

* SLES (12 SP4, 15)

  ```bash
  sudo zypper install tar wget unzip curl which git gcc-c++ patch libtool automake autoconf ccache xorg-x11-proto-devel xorg-x11-devel alsa-devel cups-devel libstdc++6-locale glibc-locale libstdc++-devel libXt-devel libX11-devel texinfo ant ant-junit.noarch make net-tools
  ```

* Ubuntu (16.04, 18.04)

  ```bash  
  sudo apt-get update
  sudo apt-get install tar wget unzip curl maven git make automake autoconf libtool  patch libx11-dev libxt-dev pkg-config texinfo locales-all ant hostname
  ```

### 3) Download and install AdoptOpenJDK (OpenJDK12 with HotSpot) [here](https://adoptopenjdk.net/releases.html?variant=openjdk12&jvmVariant=hotspot#s390x_linux)
_**Note:** At the time of creation of these build instructions Elasticsearch was verified with AdoptOpenJDK version (build 12.0.1+12) ._

### 4) Set the environment variables
```bash
unset JAVA_TOOL_OPTIONS
export LANG="en_US.UTF-8"
export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
export JAVA_HOME=/<path to AdoptOpenJDK 12>/        
export PATH=$JAVA_HOME/bin:$PATH
export _JAVA_OPTIONS="-Xmx10g"    
export JAVA12_HOME=/<path to AdoptOpenJDK 12>/      
export SOURCE_ROOT=/<source_root>/            
```

### 5) Download Elasticsearch source code and apply patch
```bash
cd $SOURCE_ROOT
git clone https://github.com/elastic/elasticsearch
cd elasticsearch
git checkout v7.0.1
```
Apply below patch to generate tar for s390x
```diff
diff --git a/distribution/archives/build.gradle b/distribution/archives/build.gradle
index 7240ee0..0e2c72c 100644
--- a/distribution/archives/build.gradle
+++ b/distribution/archives/build.gradle
@@ -167,7 +167,7 @@ task buildOssNoJdkDarwinTar(type: Tar) {
 
 task buildLinuxTar(type: Tar) {
   configure(commonTarConfig)
-  archiveClassifier = 'linux-x86_64'
+  archiveClassifier = 'linux-s390x'
   with archiveFiles(modulesFiles(false), 'tar', 'linux', false, true)
 }
 
```
Apply below patch to resolve `StartupException: ElasticsearchException[X-Pack is not supported and Machine Learning is not available for [linux-s390x]`
```diff
diff --git a/distribution/src/config/elasticsearch.yml b/distribution/src/config/elasticsearch.yml
index 445c6f5c07f..dbd20eecc49 100644
--- a/distribution/src/config/elasticsearch.yml
+++ b/distribution/src/config/elasticsearch.yml
@@ -86,3 +86,4 @@ ${path.logs}
 # Require explicit names when deleting indices:
 #
 #action.destructive_requires_name: true
+xpack.ml.enabled: false
```

Apply below patch to calculate no. of physical cores on s390x.
```diff
diff --git a/buildSrc/src/main/groovy/org/elasticsearch/gradle/BuildPlugin.groovy b/buildSrc/src/main/groovy/org/elasticsearch/gradle/BuildPlugin.groovy
index ad06e19d266..405ebaef3f5 100644
--- a/buildSrc/src/main/groovy/org/elasticsearch/gradle/BuildPlugin.groovy
+++ b/buildSrc/src/main/groovy/org/elasticsearch/gradle/BuildPlugin.groovy
@@ -1033,6 +1033,13 @@ class BuildPlugin implements Plugin<Project> {
                         socketToCore[currentID] = Integer.valueOf(value)
                         currentID = ""
                     }
+                    //check for s390x arch
+                    if (name == "vendor_id") {
+                        if (value == "IBM/S390") {
+                            currentID = value
+                            socketToCore[currentID] = findDefaultParallel_s390x()
+                        }
+                    }
                 }
             })
             return socketToCore.values().sum()
@@ -1049,6 +1056,44 @@ class BuildPlugin implements Plugin<Project> {
         return Runtime.getRuntime().availableProcessors() / 2
     }
 
+	//calculate no. of physical cpu cores on s390x
+	private static int findDefaultParallel_s390x() {
+		String s = null;
+		int processors = 0;
+		// code to count the  number of Physical cores for s390x
+		try {
+
+			// run the Unix "lscpu" command
+			// using the Runtime exec method:
+			Process p = Runtime.getRuntime().exec("lscpu");
+
+			BufferedReader stdInput = new BufferedReader(new InputStreamReader(p.getInputStream()));
+			BufferedReader stdError = new BufferedReader(new InputStreamReader(p.getErrorStream()));
+			// read the output from the command
+			while ((s = stdInput.readLine()) != null) {
+				if (s.contains(":")) {
+					String[] strings = s.split(":");
+					String name = strings[0], value = strings[1];
+					if (name.equals("CPU(s)")) {
+						processors = Integer.valueOf(value.trim()).intValue();
+					}
+				}
+			}
+
+			return processors;
+
+			// read any errors from the attempted command
+			while ((s = stdError.readLine()) != null) {
+				System.out.println(s);
+			}
+
+			System.exit(0);
+		} catch (IOException e) {
+			e.printStackTrace();
+			System.exit(-1);
+		}
+	}
+
     private static configurePrecommit(Project project) {
         Task precommit = PrecommitTasks.create(project, true)
         project.check.dependsOn(precommit)
```

### 6) Build and Install
```bash
cd $SOURCE_ROOT/elasticsearch
./gradlew assemble

sudo tar -C /usr/share/ -xf distribution/archives/linux-tar/build/distributions/elasticsearch-7.0.1-SNAPSHOT-linux-s390x.tar.gz
sudo mv /usr/share/elasticsearch-7.0.1-SNAPSHOT /usr/share/elasticsearch
sudo /usr/sbin/groupadd [username]        # If group is not already created
sudo chown [username]:[username] -R /usr/share/elasticsearch
sudo ln -sf /usr/share/elasticsearch/bin/elasticsearch /usr/bin/  #to access elasticsearch from anywhere
sudo ln -sf /usr/share/elasticsearch/bin/elasticsearch-env /usr/bin/ # elasticsearch calls this file internally
```


### 7) Testing(Optional)


_**7.1)** Run Network test cases_

```bash
cd /<source_root>/elasticsearch
./gradlew test --continue -Dtests.haltonfailure=false -Dtests.es.node.mode=network
```

_**7.2)** Run Local test cases_

```bash
cd /<source_root>/elasticsearch
./gradlew test --continue -Dtests.haltonfailure=false -Dtests.es.node.mode=local
```

* _If some test case fails with stack overflow error, export `_JAVA_OPTIONS="-Xss1g -Xmx10g"`_

* _You may resolve some test case failures by running them individually or increasing the timeout through command prompt as follows:_

   ```bash
   ./gradlew :core:test -Dtests.seed=EA6105E71255C23E  -Dtests.timeoutSuite=5000000! -Dtests.class=org.elasticsearch.cluster.routing.allocation.BalanceUnbalancedClusterTests -Dtests.method="testRun" -Dtests.security.manager=true -Dtests.locale=ar-BH -Dtests.timezone=America/Cordoba
    ```
	
	```bash
	./gradlew :core:test -Dtests.seed=EA6105E71255C23E -Dtests.timeoutSuite=5000000! -Dtests.class=org.elasticsearch.search.geo.GeoShapeQueryTests -Dtests.method="testContainsShapeQuery" -Dtests.security.manager=true -Dtests.locale=sq -Dtests.timezone=Europe/Sarajevo
	```

_**Note:**_
* _Few extra unit test case failures are observed on s390x as X-Pack plugin is not supported and Machine Learning is not available for s390x._
* _The `server:test` module failures are observed on both Intel x86 as well as s390x._
* _To execute tests with with `JDK8`, Install `OpenJDK8` & set `RUNTIME_JAVA_HOME`. Then execute commands mentioned in `Step 7: Testing`._


### 8) Starting Elasticsearch Server

```bash
elasticsearch --version
elasticsearch
```

_**Note:**_
* _Elasticsearch needs to be run by a non-root user which has standard permission rights, hence we have changed the owner in the above step. Click [here](https://www.elastic.co/downloads/elasticsearch) to know more about starting the Elasticsearch service._

* _To use the pre-built binary, comment out the line `10-:-XX:UseAVX=2` in `config/jvm.options` before launching the server._

## Installing Elasticsearch Curator client(Optional)  

Elasticsearch Curator can be used to curate, or manage, Elasticsearch indices and snapshots. It can be installed using below steps:

### 1) Install dependencies

* RHEL (7.4, 7.5, 7.6)
   ```bash
   sudo yum install -y python-setuptools  
   sudo easy_install pip  
   ```
* SLES (12 SP4, 15)
   ```bash
   sudo zypper install -y python-pip python-devel  
   ```
* Ubuntu (16.04, 18.04)
   ```bash  
   sudo apt-get update
   sudo apt-get install -y python-pip
   ```
### 2) Install Elasticsearch Curator  

```bash  
  sudo pip install elasticsearch-curator
```

## References:
https://www.elastic.co/downloads/elasticsearch

https://www.elastic.co/guide/en/elasticsearch/client/curator/5.x/about.html
