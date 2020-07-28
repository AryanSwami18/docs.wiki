# Building Elasticsearch

Below versions of Elasticsearch are available in respective distributions at the time of creation of these build instructions.

* Ubuntu 16.04 has `1.7.3`

The instructions provided below specify the steps to build [Elasticsearch](https://www.elastic.co/products/elasticsearch) 7.8.0 on Linux on IBM Z for following distributions:

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES 12 SP5
* Ubuntu (16.04, 18.04)

The binary for Elasticsearch version 7.8.0 can be downloaded from [here](https://www.elastic.co/downloads/elasticsearch). Please note that, starting of server as mentioned in Step 10 below is the only verification performed on the binary.

_**General Notes**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and installing Elasticsearch

### 1) Build using script

If you want to build Elasticsearch using manual steps, go to STEP 2.

Use the following commands to build Elasticsearch using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Elasticsearch ). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Elasticsearch/7.8.0/build_elasticsearch.sh

# Build Elasticsearch
bash build_elasticsearch.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 8. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2) Install Build Dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)

  ```bash
  sudo yum install -y curl git gzip tar wget patch
  ```

* SLES 12 SP5

  ```bash
  sudo zypper install -y curl git gzip tar wget patch
  ```

* Ubuntu (16.04, 18.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y curl git gzip tar wget patch locales
  sudo locale-gen en_US.UTF-8
  ```

### 3) Install AdoptOpenJDK

Download and install OpenJDK 14 with HotSpot [here](https://adoptopenjdk.net/releases.html?variant=openjdk14&jvmVariant=hotspot#s390x_linux).  
_**Note:** At the time of creation of these build instructions, Elasticsearch was verified with AdoptOpenJDK 14 version (build 14.0.1+7)._

### 4) Set the environment variables

```bash
unset JAVA_TOOL_OPTIONS
export LANG="en_US.UTF-8"
export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
export JAVA_HOME=/<Path to AdoptOpenJDK 14>/
export JAVA14_HOME=/<Path to AdoptOpenJDK 14>/
export PATH=$JAVA_HOME/bin:$PATH
```

_**Note:** Ensure system locale is set up correctly for Elasticsearch to build without encoding errors._

### 5) Download Elasticsearch and apply patches

```bash
cd $SOURCE_ROOT
git clone https://github.com/elastic/elasticsearch
cd elasticsearch
git checkout v7.8.0
```

* Apply gradle patches to create s390x distribution 

```bash
 export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Elasticsearch/7.8.0/patch"
 wget $PATCH_URL/build.gradle -P $SOURCE_ROOT/elasticsearch/distribution/archives/linux-s390x-tar
 wget $PATCH_URL/build.gradle -P $SOURCE_ROOT/elasticsearch/distribution/archives/oss-linux-s390x-tar
 wget $PATCH_URL/build.gradle -P $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-deb
 wget $PATCH_URL/build.gradle -P $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-oss-deb
 wget $PATCH_URL/build.gradle -P $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-oss-rpm
 wget $PATCH_URL/build.gradle -P $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-rpm
 wget $PATCH_URL/build.gradle -P $SOURCE_ROOT/elasticsearch/distribution/docker/docker-s390x-export
 wget $PATCH_URL/build.gradle -P $SOURCE_ROOT/elasticsearch/distribution/docker/oss-docker-s390x-export
 wget $PATCH_URL/docker_build_context_build.gradle -P $SOURCE_ROOT/elasticsearch/distribution/docker/docker-s390x-build-context
 mv $SOURCE_ROOT/elasticsearch/distribution/docker/docker-s390x-build-context/docker_build_context_build.gradle $SOURCE_ROOT/elasticsearch/distribution/docker/docker-s390x-build-context/build.gradle
 wget $PATCH_URL/oss_docker_build_context_build.gradle -P $SOURCE_ROOT/elasticsearch/distribution/docker/oss-docker-s390x-build-context
 mv $SOURCE_ROOT/elasticsearch/distribution/docker/oss-docker-s390x-build-context/oss_docker_build_context_build.gradle $SOURCE_ROOT/elasticsearch/distribution/docker/oss-docker-s390x-build-context/build.gradle
 wget -O - $PATCH_URL/diff.patch | git apply
```


### 6) Build

```bash
cd $SOURCE_ROOT/elasticsearch
./gradlew :distribution:archives:oss-linux-s390x-tar:assemble --parallel
```

### 7) Testing (Optional)

```bash
cd $SOURCE_ROOT/elasticsearch
./gradlew --continue test -Dtests.haltonfailure=false -Dtests.jvm.argline="-Xss2m"
```

_**Notes:**_

* _You can set `RUNTIME_JAVA_HOME` optionally to the location of the JDK(another version of the JDK that act as the runtime) that you'd like to use during testing. AdoptOpenJDK 11 with Hotspot was used at the time of this writing._
* _If using java 11, ensure that you have `JAVA11_HOME` set to the location of the version 11 JDK. Likewise if using java 8, set JAVA8_HOME, etc..._
* _Certain test cases may require an individual rerun to pass. There may be false negatives due to seccomp not supporting s390x properly._
* _If there is an stack overflow error, increase the `-Xss` arg value in the above command._
* _Some X-Pack test cases will fail as X-Pack plugins are not supported on s390x, such as Machine Learning features._
* _The node.processors setting is now bounded by the number of available processors. Some X-Pack Test case may fail for this reason. To fix this, ensure the value of node.processors setting does not exceed the number of available processors. 
* _`Illegal reflective access` warnings in the logs are known issues. See https://github.com/elastic/elasticsearch/issues/40334._  
* _For more information regarding Elasticsearch testing, please refer to their testing [documentation](https://github.com/elastic/elasticsearch/blob/v7.7.1/TESTING.asciidoc)._
* _User can also create distributions as deb, rpm and docker using below commands. In case of docker distribution, User needs to change Dockerfile to use built tar distribution instead of downloading it._
```bash
./gradlew :distribution:packages:s390x-oss-deb:assemble
./gradlew :distribution:packages:s390x-oss-rpm:assemble
./gradlew :distribution:docker:oss-docker-s390x-build-context:assemble
```   

### 8) Install Elasticsearch

```bash
cd $SOURCE_ROOT/elasticsearch
sudo mkdir /usr/share/elasticsearch
sudo tar -xzf distribution/archives/oss-linux-s390x-tar/build/distributions/elasticsearch-oss-7.8.0-SNAPSHOT-linux-s390x.tar.gz -C /usr/share/elasticsearch --strip-components 1
sudo ln -sf /usr/share/elasticsearch/bin/* /usr/bin/

sudo groupadd [username]
sudo chown [username]:[username] -R /usr/share/elasticsearch/
```

### 9) Verify Elasticsearch Server

```bash
> elasticsearch --version
Version: 7.8.0-SNAPSHOT, Build: oss/tar/757314695644ea9a1dc2fecd26d1a43856725e65/2020-07-08T18:58:23.631281Z, JVM: 14.0.1
```

### 10) Start Elasticsearch Server

```bash
elasticsearch
```

Use `curl -X GET http://localhost:9200/` when running Elasticsearch. The output should be similar to this:

```json
{
  "name" : "<HostName>",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "ebSD3w5bR5Kj6pNeUWX8cg",
  "version" : {
    "number" : "7.8.0-SNAPSHOT",
    "build_flavor" : "oss",
    "build_type" : "tar",
    "build_hash" : "757314695644ea9a1dc2fecd26d1a43856725e65",
    "build_date" : "2020-07-08T18:58:23.631281Z",
    "build_snapshot" : true,
    "lucene_version" : "8.5.1",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

_**Note:**_

* _Elasticsearch needs to be run by a non-root user which has standard permission rights, hence we have changed the owner in the above step._
* _If Access denied to Keystore error occurs on starting Elasticsearch, try updating/created new password for the keystore using
```bash
elasticsearch-keystore create -p
```

## Installing Elasticsearch Curator client (Optional)  

Elasticsearch Curator can be used to curate, or manage, Elasticsearch indices and snapshots. It can be installed using below steps:

### 1) Install dependencies

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)

  ```bash
  sudo yum install -y python3-devel
  ```

* SLES 12 SP5

  ```bash
  sudo zypper install -y python3 python3-pip
  ```

* Ubuntu (16.04, 18.04)

  ```bash  
  sudo apt-get update
  sudo apt-get install -y python3-pip
  ```
 
### 2) Install Elasticsearch Curator  
   
  ```bash  
    sudo -H pip3 install elasticsearch-curator
  ```
_**Note:**_

* _In case of an error `sudo: pip3: command not found`, Run above command as `sudo env PATH=$PATH -H pip3 install elasticsearch-curator`._

### 3) Verify Elasticsearch Curator installation  
   
  ```bash  
    curator --version
  ```
_**Note:**_

* _In case an error related to ASCII encoding is thrown by Click, ensure your locale is correctly set. For more details, refer [this](https://www.elastic.co/guide/en/elasticsearch/client/curator/current/faq_unicode.html) ._

## References:

<https://www.elastic.co/products/elasticsearch>  
<https://www.elastic.co/guide/en/elasticsearch/client/curator/5.x/index.html>  
