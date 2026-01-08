# Building Elasticsearch

Below versions of Elasticsearch are available in respective distributions at the time of creation of these build instructions.

The instructions provided below specify the steps to build [Elasticsearch](https://www.elastic.co/products/elasticsearch) 9.2.0 on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.4, 9.6)
* SLES (15 SP7)
* Ubuntu (22.04, 24.04)

### Prerequisites:
* Docker packages are provided for RHEL, SLES and Ubuntu in their respective repositories. More information about Docker CE can be found [here](https://docs.docker.com/install/)
* Ensure the current user belongs to group `docker`:

  Use the below command to add group `docker` if it does not exist:
  ```bash
  sudo groupadd docker
  ```
  Use the below command to add current user to group `docker` if it has not been done:
  ```bash
  sudo usermod -aG docker $USER && newgrp docker
  ```
* Docker Compose is required for some elasticsearch integration tests. Docker Compose should be installed on all platforms where it is available if the integration tests are going to be run.

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build Elasticsearch using manual steps, go to STEP 2.

Use the following commands to build Elasticsearch using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Elasticsearch). Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Elasticsearch/9.2.0/build_elasticsearch.sh

# Build Elasticsearch
bash build_elasticsearch.sh  [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 9. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2. Install build dependencies

```bash
export SOURCE_ROOT=/<source_root>/
export GRADLE_USER_HOME=$SOURCE_ROOT/.gradle
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Elasticsearch/9.2.0/patch"
```
  
* RHEL (8.10, 9.4, 9.6)

  ```bash
  sudo yum install -y curl git gzip tar wget patch make gcc gcc-c++
  ```

* SLES (15 SP7)

  ```bash
  sudo zypper install -y curl git gzip tar wget patch make gcc gcc-c++ fontconfig dejavu-fonts
  ```

* Ubuntu (22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y curl git gzip tar wget patch locales make gcc g++
  sudo locale-gen en_US.UTF-8
  ```

## 3. Install Java

* With Eclipse Adoptium Temurin Runtime (for building Elasticsearch, runtime and test)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 21) from [here](https://adoptium.net/temurin/releases/?version=21).

_**Note:** At the time of creation of these build instructions, Elasticsearch was verified with Eclipse Adoptium Temurin Runtime (Java 21 build 21.0.9+10)_


## 4. Set the environment variables

```bash
export LANG="en_US.UTF-8"
export JAVA_HOME=<Path to JDK>
export ES_JAVA_HOME=/<Path to JDK>/
export PATH=$ES_JAVA_HOME/bin:$PATH
```

_**Note:** Ensure system locale is set up correctly for Elasticsearch to build without encoding errors._

## 5. Build Prerequite Projects

### 5.1 JANSI v2.4.0

```bash
cd $SOURCE_ROOT
git clone -b jansi-2.4.0 https://github.com/fusesource/jansi.git
cd jansi
make clean-native native OS_NAME=Linux OS_ARCH=s390x

mkdir -p $SOURCE_ROOT/jansi-jar
cd $SOURCE_ROOT/jansi-jar
wget https://repo1.maven.org/maven2/org/fusesource/jansi/jansi/2.4.0/jansi-2.4.0.jar
jar xvf jansi-2.4.0.jar
cd org/fusesource/jansi/internal/native/Linux
mkdir s390x
cp $SOURCE_ROOT/jansi/target/native-Linux-s390x/libjansi.so s390x/
cd $SOURCE_ROOT/jansi-jar
jar cvf jansi-2.4.0.jar .

mkdir -p $SOURCE_ROOT/.gradle/caches/modules-2/files-2.1/org.fusesource.jansi/jansi/2.4.0/321c614f85f1dea6bb08c1817c60d53b7f3552fd/
cp jansi-2.4.0.jar $SOURCE_ROOT/.gradle/caches/modules-2/files-2.1/org.fusesource.jansi/jansi/2.4.0/321c614f85f1dea6bb08c1817c60d53b7f3552fd/
export sha256=$(sha256sum jansi-2.4.0.jar | awk '{print $1}')
```

### 5.2 Docker Images for osixia/openldap

```bash
cd $SOURCE_ROOT
git clone -b v1.2.0 https://github.com/osixia/docker-light-baseimage.git
cd docker-light-baseimage/
curl -sSL "${PATCH_URL}/docker-light-baseimage.patch" | git apply -
make build
cd $SOURCE_ROOT
git clone -b v1.4.0 https://github.com/osixia/docker-openldap.git
cd docker-openldap/
curl -sSL "${PATCH_URL}/docker-openldap.patch" | git apply -
make build
```

### 5.3 zstd build from source

```bash
cd $SOURCE_ROOT
export ZSTD_VERSION=1.5.5
wget https://github.com/facebook/zstd/archive/refs/tags/v$ZSTD_VERSION.tar.gz
tar -xzvf v$ZSTD_VERSION.tar.gz
cd zstd-$ZSTD_VERSION
make -j$(nproc) lib
make DESTDIR=$(pwd)/_build install
```

## 6. Download Elasticsearch and apply patches

```bash
cd $SOURCE_ROOT
git clone --depth=1 -b v9.2.0 https://github.com/elastic/elasticsearch
cd elasticsearch
```

* Apply gradle patches to create s390x distribution

  ```bash
  curl -sSL "${PATCH_URL}/elasticsearch.patch" | git apply -
  sed -i 's|6cd91991323dd7b2fb28ca93d7ac12af5a86a2f53279e2b35827b30313fd0b9f|'"${sha256}"'|g' "${SOURCE_ROOT}/elasticsearch/gradle/verification-metadata.xml"

  mkdir -p $SOURCE_ROOT/elasticsearch/libs/
  cp -r $SOURCE_ROOT/zstd-$ZSTD_VERSION/_build/usr/local/lib/ $SOURCE_ROOT/elasticsearch/libs/zstd/
  export LD_LIBRARY_PATH=$SOURCE_ROOT/elasticsearch/libs/zstd/${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
  sudo ldconfig
  ```

* Since the latest Elasticsearch version has added docker-export files in their repo, we also need to do the same for s390x. So create the following directories:
  ```bash
  mkdir -p $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-rpm/
  mkdir -p $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-deb/
  mkdir -p $SOURCE_ROOT/elasticsearch/distribution/archives/linux-s390x-tar/
  mkdir -p $SOURCE_ROOT/elasticsearch/distribution/docker/ubi-docker-s390x-export/
  mkdir -p $SOURCE_ROOT/elasticsearch/distribution/docker/cloud-docker-s390x-export/
  mkdir -p $SOURCE_ROOT/elasticsearch/distribution/docker/cloud-ess-docker-s390x-export/
  mkdir -p $SOURCE_ROOT/elasticsearch/distribution/docker/docker-s390x-export/
  mkdir -p $SOURCE_ROOT/elasticsearch/distribution/docker/ironbank-docker-s390x-export/
  ```

* Inside each directory create a `build.gradle` file with the following content - 
  ```java
  // This file is intentionally blank. All configuration of the
  // export is done in the parent project.
  ```

* Add libzstd.so object file to native libraries in Elasticsearch
  ```bash
  cd "$SOURCE_ROOT"
  mkdir -p "$SOURCE_ROOT/zstd-native-dep/artifacts/linux-s390x/"
  cp "$SOURCE_ROOT/zstd-$ZSTD_VERSION/lib/libzstd.so" "$SOURCE_ROOT/zstd-$ZSTD_VERSION/LICENSE" "$SOURCE_ROOT/zstd-native-dep/artifacts/linux-s390x/"
  jar --create --no-manifest --file "$SOURCE_ROOT/zstd-native-dep/zstd-1.5.5-linux-s390x.jar" -C "$SOURCE_ROOT/zstd-native-dep/artifacts/" .
  sed -i "s#%S390X_ZSTD_DEP_DIR%#$SOURCE_ROOT/zstd-native-dep#" "$SOURCE_ROOT/elasticsearch/libs/native/libraries/build.gradle"
  ```

## 7. Build

```bash
cd $SOURCE_ROOT/elasticsearch
CPU_NUM="$(grep -c ^processor /proc/cpuinfo)"
export GRADLE_USER_HOME=$SOURCE_ROOT/.gradle
export ES9_OPTS="-x :libs:entitlement:bridge:compileMain23Java -x :libs:entitlement:compileMain23Java -x :libs:native:compileMain22Java -x :libs:simdvec:compileMain22Java"
./gradlew :distribution:archives:linux-s390x-tar:assemble $ES9_OPTS --max-workers="$CPU_NUM" --parallel
```

## 8. Testing (Optional)

* Build Docker image for integration tests
  ```bash
  cd $SOURCE_ROOT/elasticsearch/x-pack/test/idp-fixture/src/main/resources/openldap/
  docker build -f Dockerfile -t docker.elastic.co/elasticsearch-dev/openldap-fixture:1.0 .

  cd "$SOURCE_ROOT/elasticsearch/x-pack/test/smb-fixture/src/main/resources"
  docker build -f Dockerfile -t docker.elastic.co/elasticsearch-dev/es-smb-fixture:1.0 .

  cd "$SOURCE_ROOT"
  mkdir -p "minio"
  cd "minio"
  wget "https://raw.githubusercontent.com/linux-on-ibm-z/dockerfile-examples/1297255f6d0b235c23b5eae2644fdd65584199a6/Minio/Dockerfile"
  sed -i 's|COPY --from=build /go/bin/curl\* /usr/bin/|COPY --from=build /usr/bin/curl* /usr/bin/|' Dockerfile
  docker build --build-arg TARGETARCH=s390x --build-arg RELEASE="RELEASE.2025-09-07T16-13-09Z" --build-arg MC_RELEASE="RELEASE.2025-08-13T08-35-41Z" -t  minio/minio:RELEASE.2025-09-07T16-13-09Z --platform=linux/s390x .
  ```

* Run test
  ```bash
  cd $SOURCE_ROOT/elasticsearch
  export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
  export JAVA_HOME=/<Path to JDK>/ # Temurin 21
  export RUNTIME_JAVA_HOME=/<Path to JDK>/ # Only with Temurin 21
  ./gradlew --continue test internalClusterTest -Dtests.haltonfailure=false -Dtests.jvm.argline="-Xss2m" $ES9_OPTS
  ```

_**Notes:**_

* _Environment Variables needed for rerunning tests have been added to $HOME/setenv.sh. To set the Environment Variables needed to rerun tests, please run: source $HOME/setenv.sh_
* _If there is an stack overflow error, increase the `-Xss` arg value in the above command._
* _Some X-Pack test cases will fail as X-Pack plugins are not supported on s390x, such as Machine Learning features._
* _Benchmarks tests (benchmarks:test) fails on s390x due to Java Vector API SIMD width limitations; this is a known hardware/JVM constraint, not an Elasticsearch defect.
* _The node.processors setting is now bounded by the number of available processors. Some X-Pack Test case may fail for this reason. To fix this, ensure the value of node.processors setting does not exceed the number of available processors._
* _For more information regarding Elasticsearch testing, please refer to their testing [documentation](https://github.com/elastic/elasticsearch/blob/v9.2.0/TESTING.asciidoc)._
* _User can also create distributions as deb, rpm and docker using below commands._
  ```bash
  ./gradlew :distribution:packages:s390x-deb:assemble $ES9_OPTS
  ./gradlew :distribution:packages:s390x-rpm:assemble $ES9_OPTS
  ./gradlew distribution:docker:docker-s390x-export:exports390xDockerImage $ES9_OPTS
  ```

## 9. Install Elasticsearch

```bash
cd $SOURCE_ROOT/elasticsearch
sudo mkdir /usr/share/elasticsearch
sudo tar -xzf distribution/archives/linux-s390x-tar/build/distributions/elasticsearch-9.2.0-SNAPSHOT-linux-s390x.tar.gz -C /usr/share/elasticsearch --strip-components 1

sudo ln -sf /usr/share/elasticsearch/bin/* /usr/bin/

sudo /usr/sbin/groupadd elastic
sudo chown [username]:elastic -R /usr/share/elasticsearch/
```

* Update configurations to disable unsupported xpack.ml
  ```bash
  sudo echo 'xpack.ml.enabled: false' >> /usr/share/elasticsearch/config/elasticsearch.yml
  ```

## 10. Verify Elasticsearch Server

```bash
> elasticsearch --version
Version: 9.2.0-SNAPSHOT, Build: tar/25d88452371273dd27356c98598287b669a03eae/2025-11-05T09:34:25.361309315Z, JVM: 21.0.9
```

## 11. Start Elasticsearch Server

```bash
elasticsearch &
export ELASTIC_PASSWORD=[PASSWORD]
```

Use `curl --cacert /usr/share/elasticsearch/config/certs/http_ca.crt -u elastic:$ELASTIC_PASSWORD https://localhost:9200` when running Elasticsearch. The output should be similar to this:
```json
{
  "name" : "[HOSTNAME]",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "t2dS98wlQtWc-fUcgYD6_Q",
  "version" : {
    "number" : "9.2.0-SNAPSHOT",
    "build_flavor" : "default",
    "build_type" : "tar",
    "build_hash" : "25d88452371273dd27356c98598287b669a03eae",
    "build_date" : "2025-11-05T09:34:25.361309315Z",
    "build_snapshot" : true,
    "lucene_version" : "10.3.1",
    "minimum_wire_compatibility_version" : "8.19.0",
    "minimum_index_compatibility_version" : "8.0.0"
  },
  "tagline" : "You Know, for Search"
}
```

## 12. Elasticsearch Docker Image

The docker image of Elasticsearch is formed during the build process.

### 12.1 Initial Setup

* Check if the image is formed using the `docker images` command. The output should have the following repository name and tag:
  ```bash
  REPOSITORY                                            TAG                   
  docker.elastic.co/elasticsearch/elasticsearch         9.2.0-SNAPSHOT
  ```
* temporarily increase the vm.max_map_count kernel parameter to 262144

  ```bash
  sudo sysctl -w vm.max_map_count=262144
  ```

### 12.2 Start a Container

```bash
docker run -d --name es_cont -p 9200:9200 docker.elastic.co/elasticsearch/elasticsearch:9.1.3-SNAPSHOT
```

### 12.3 Environment Setup

* Copy the CA certificate to your host machine from the container
  ```bash
  docker cp es_cont:/usr/share/elasticsearch/config/certs/http_ca.crt .
  ```
* Extract the password from the container
  ```bash
  docker exec -it es_cont bash -c 'echo "y" | elasticsearch-reset-password -u elastic 2>&1'

  # [PASSWORD] can be found in the output of the above command
  export ELASTIC_PASSWORD=[PASSWORD]
  ```

### 12.4 Verify Elasticsearch Server

Use `curl --cacert http_ca.crt -u elastic:$ELASTIC_PASSWORD https://localhost:9200` while running Elasticsearch. The output should be similar to this:

```json
{
  "name" : "8be2daf1836e",
  "cluster_name" : "docker-cluster",
  "cluster_uuid" : "uEQDr2zuQ4K4zXaN6Gv4lQ",
  "version" : {
    "number" : "9.2.0-SNAPSHOT",
    "build_flavor" : "default",
    "build_type" : "docker",
    "build_hash" : "25d88452371273dd27356c98598287b669a03eae",
    "build_date" : "2025-11-05T09:34:25.361309315Z",
    "build_snapshot" : true,
    "lucene_version" : "10.3.1",
    "minimum_wire_compatibility_version" : "8.19.0",
    "minimum_index_compatibility_version" : "8.0.0"
  },
  "tagline" : "You Know, for Search"
}
```

## 13. Cleanup

```bash
cd $SOURCE_ROOT
rm -rf $SOURCE_ROOT/temurin.tar.gz
rm -rf $SOURCE_ROOT/v1.5.5.tar.gz
rm -rf $SOURCE_ROOT/jansi
rm -rf $SOURCE_ROOT/jansi-jar
```

_**Notes:**_

* _The password for the elastic user can be found in the output of the `elasticsearch &` command above._
* _On RHEL 9 with OpenJDK 21, it might be necessary to add the command line options `--tls-max 1.1 --ciphers DEFAULT@SECLEVEL=0` to the curl command above._

## References:
- <https://www.elastic.co/products/elasticsearch>
