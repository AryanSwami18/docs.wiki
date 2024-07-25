# Building SonarQube

The instructions provided below specify the steps to run [SonarQube](https://docs.sonarsource.com/sonarqube/latest/) 10.6.0 on Linux on IBM Z for the following distributions:

* RHEL (8.8, 8.9, 8.10, 9.2, 9.3, 9.4)
* SLES (12 SP5, 15 SP5)
* Ubuntu (20.04, 22.04, 24.04)

_**General Notes:**_  
*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


### Step 1: Build and Install SonarQube


#### 1.1) Build using script

   If you want to build SonarQube using manual steps, go to STEP 1.2.

   Use the following commands to build sonarqube using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/SonarQube). Please make sure you have wget installed.

   ```
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/SonarQube/10.6.0/build_sonarqube.sh

   # Build sonarqube
   bash build_sonarqube.sh  [Provide -t option for executing build with tests, -j option to use Java from (Temurin_17, OpenJDK). If no -j specified, Temurin_17 will be installed]
   ```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
*  RHEL (8.8, 8.9, 8.10, 9.2, 9.3, 9.4)

	*  With OpenJDK :
        ```
        sudo yum install -y wget git unzip tar which net-tools curl gzip patch make gcc gcc-c++ java-17-openjdk-devel --allowerasing
        ```

	*  With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot):
        ```
        sudo yum install -y wget git unzip tar which net-tools curl gzip patch make gcc gcc-c++ --allowerasing
        ```
          *  Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/temurin/releases/?variant=openjdk17&jvmVariant=hotspot&os=linux&arch=s390x&package=jdk).
	
*  SLES (12 SP5, 15 SP5)

	*  With OpenJDK(For 15 SP5 only):
        ```
        sudo zypper install -y git wget unzip tar which gzip xz net-tools curl patch make gcc gcc-c++ java-17-openjdk-devel
        ```

	*  With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot):
        ```
        sudo zypper install -y git wget unzip tar which gzip xz net-tools curl patch make gcc gcc-c++
        sudo zypper install -y libnghttp2-devel         # SLES 12 SP5 only
        ```
	    *  Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/temurin/releases/?variant=openjdk17&jvmVariant=hotspot&os=linux&arch=s390x&package=jdk).
    
*  Ubuntu (20.04, 22.04, 24.04)

	*  With OpenJDK:
        ```
        sudo apt-get update
        sudo apt-get install -y wget git unzip tar net-tools xz-utils curl gzip patch locales make gcc g++ openjdk-17-jdk
        sudo locale-gen en_US.UTF-8
        ```

 	*  With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot):
        ```
        sudo apt-get update
        sudo apt-get install -y wget git unzip tar net-tools xz-utils curl gzip patch locales make gcc g++
        sudo locale-gen en_US.UTF-8
        ```
	    *  Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/temurin/releases/?variant=openjdk17&jvmVariant=hotspot&os=linux&arch=s390x&package=jdk).
    

_**Note:**_
* _Environment variable JAVA_HOME and PATH needs to be updated for the installed Java version._
* _At the time of creating these build instructions, SonarQube was verified with: Eclipse Adoptium Temurin Runtime (`build jdk-17.0.11+9`)._

### Step 2: Build Elasticsearch
SonarQube needs Elasticsearch and the package includes it. However, it does not work properly on s390x therefore we need to build it from source and replace the provided package. Please check [this](https://github.com/linux-on-ibm-z/docs/wiki/Building-Elasticsearch) link for more details of building Elasticsearch.

```bash
cd $SOURCE_ROOT
PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/SonarQube/10.6.0/patch/elasticsearch.diff
export LANG="en_US.UTF-8"
export ES_JAVA_HOME=$JAVA_HOME

git clone https://github.com/elastic/elasticsearch
cd elasticsearch
git checkout v8.13.4

wget $PATCH_URL
git apply elasticsearch.diff

latest_tag="$(git describe --tags `git rev-list --tags --max-count=1`)"
latest_tag="${latest_tag:1}"-SNAPSHOT
sed -i 's|${project.version}|'"${latest_tag}"'|g' $SOURCE_ROOT/elasticsearch/x-pack/plugin/ml/build.gradle

mkdir -p $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-rpm/
mkdir -p $SOURCE_ROOT/elasticsearch/distribution/packages/s390x-deb/
mkdir -p $SOURCE_ROOT/elasticsearch/distribution/archives/linux-s390x-tar/
mkdir -p $SOURCE_ROOT/elasticsearch/distribution/docker/ubi-docker-s390x-export/
mkdir -p $SOURCE_ROOT/elasticsearch/distribution/docker/cloud-docker-s390x-export/
mkdir -p $SOURCE_ROOT/elasticsearch/distribution/docker/cloud-ess-docker-s390x-export/
mkdir -p $SOURCE_ROOT/elasticsearch/distribution/docker/docker-s390x-export/
mkdir -p $SOURCE_ROOT/elasticsearch/distribution/docker/ironbank-docker-s390x-export/
./gradlew :distribution:archives:linux-s390x-tar:assemble --max-workers=`nproc`  --parallel

# save the artifact link to an env variable.
export elasticsearch=`pwd`/distribution/archives/linux-s390x-tar/build/distributions/elasticsearch-8.13.4-SNAPSHOT-linux-s390x.tar.gz

# make sure the file exists:
ls -l $elasticsearch
```

### Step 3: Download and extract SonarQube and sonar-scanner-cli
```bash
cd $SOURCE_ROOT
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.6.0.92116.zip
unzip -q sonarqube-10.6.0.92116.zip
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-6.1.0.4477-linux-x64.zip
unzip -q sonar-scanner-cli-6.1.0.4477-linux-x64.zip
```

### Step 4: Replace elasticsearch in SonarQube package
```bash
rm $SOURCE_ROOT/sonarqube-10.6.0.92116/bin/elasticsearch
rm -rfd $SOURCE_ROOT/sonarqube-10.6.0.92116/elasticsearch/*
tar -xzf $elasticsearch -C $SOURCE_ROOT/sonarqube-10.6.0.92116/elasticsearch --strip-components 1
cp $SOURCE_ROOT/sonarqube-10.6.0.92116/elasticsearch/bin/elasticsearch $SOURCE_ROOT/sonarqube-10.6.0.92116/bin/
```

### Step 5: Run SonarQube
```bash
sudo groupadd sonarqube      # If group is not already created
sudo usermod -aG sonarqube $(whoami)
sudo chown $(whoami):sonarqube -R $SOURCE_ROOT/sonarqube-10.6.0.92116
export PATH=$PATH:$SOURCE_ROOT/sonarqube-10.6.0.92116/bin/linux-x86-64
export SONAR_JAVA_PATH=$JAVA_HOME/bin/java
sonar.sh start
echo 'use `sonar.sh stop` to stop sonarqube'
```
_**Note:**_ SonarQube cannot be run as root on Unix-based systems, so create a dedicated user account to use for SonarQube if necessary which has standard permission rights, hence we have changed the owner in the above step. Click [here](https://docs.sonarqube.org/latest/setup/install-server/) to know more about configuration.

### Step 6: Run Testcases which cover Java, JavaScript, Python, PHP and more (Optional)

Modify `$SOURCE_ROOT/sonar-scanner-6.1.0.4477-linux-x64/bin/sonar-scanner` to use system JVM.
```bash
sed -i 's/use_embedded_jre=true/use_embedded_jre=false/g' $SOURCE_ROOT/sonar-scanner-6.1.0.4477-linux-x64/bin/sonar-scanner
```

Modify SonarScanner CLI settings:
```bash
echo 'sonar.host.url=http://localhost:9000' >> "$SOURCE_ROOT"/sonar-scanner-6.1.0.4477-linux-x64/conf/sonar-scanner.properties
echo 'sonar.scanner.skipJreProvisioning=true' >> "$SOURCE_ROOT"/sonar-scanner-6.1.0.4477-linux-x64/conf/sonar-scanner.properties
```

Clone sample test cases
```bash
cd $SOURCE_ROOT/
git clone https://github.com/SonarSource/sonar-scanning-examples.git
```

Scanner for java using gradle only needs sonarqube, The default username and password for sonarqube is `admin` and `admin`:
```
cd $SOURCE_ROOT/sonar-scanning-examples/sonar-scanner-gradle/gradle-basic
./gradlew -Dsonar.host.url=http://localhost:9000 -Dsonar.login=<username> -Dsonar.password=<password> sonar

cd $SOURCE_ROOT/sonar-scanning-examples/sonar-scanner-gradle/gradle-multimodule
./gradlew -Dsonar.host.url=http://localhost:9000 -Dsonar.login=<username> -Dsonar.password=<password> sonar

cd $SOURCE_ROOT/sonar-scanning-examples/sonar-scanner-gradle/gradle-multimodule-coverage
./gradlew clean build codeCoverageReport -Dsonar.host.url=http://localhost:9000 -Dsonar.login=<username> -Dsonar.password=<password> sonar
```

For other languages, you can follow the following. For instance, for python, you can do:
```bash
cd $SOURCE_ROOT/sonar-scanning-examples/sonar-scanner/src/python
$SOURCE_ROOT/sonar-scanner-6.1.0.4477-linux-x64/bin/sonar-scanner -Dsonar.projectKey=myproject -Dsonar.sources=. -Dsonar.login=<username> -Dsonar.password=<password>
```

Once the scanner completes, its analysis results will be posted to SonarQube server for viewing. Results can be accessed by pointing a supported browser to `http://<HOST_IP>:9000/`.

_**Note:**_
* _You can run scanner for JavaScript, PHP in the same way as above. Just make sure you are in the appropriate base directory of the project you are testing._
* _`nodejs` is required to run scanner for JavaScript. Download latest stable Node.js from [here](https://nodejs.org/en/download/current/). (Requires latest nodejs version which is not compatible with  SLES 12-SP5. Reference: https://github.com/nodejs/node/issues/43246. At the time of creating these build instructions, nodejs v22.2.0 was verified)_
* _In case of errors encountered similar to `Unsupported architecture: s390x`  while scanning the repo, Follow below steps :<br>
After starting the server, navigate to the UI, then to Administration > General Settings > Languages. From the list, choose Kubernetes and disable the option for **Activate Kubernetes analysis**.<br>
Alternative, if you want for specific scan, can add `-Dsonar.kubernetes.activate=false` flag to the command.<br>
Reference: https://community.sonarsource.com/t/gradle-sonar-arm64-support/107629_

## References:
- https://docs.sonarsource.com/sonarqube/latest/
- https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner/
- https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner-for-gradle/
- https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/languages/javascript-typescript-css/
- https://github.com/linux-on-ibm-z/docs/wiki/Building-Elasticsearch
