# Building Cruise Control
The instructions provided below specify the steps to build [Cruise Control](https://github.com/linkedin/cruise-control) 2.5.146 on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.4, 9.6, 10.0)
* SLES 15 (SP6, SP7)
* Ubuntu (22.04, 24.04, 25.04, 25.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install Cruise Control

#### 1. Build using script

If you want to build Cruise Control using manual steps, go to STEP 2.

Use the following commands to build Cruise Control using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/CruiseControl). Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CruiseControl/2.5.146/build_cruise_control.sh

# Build Cruise Control
bash build_cruise_control.sh [Provide -j (Temurin17|Semeru17|OpenJDK17) option for building with specific java, Provide -t option for executing build with tests ]
```

If the build completes successfully, go to STEP 6 for test execution. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### 2. Install Dependencies

```shell
export SOURCE_ROOT=/<source_root>/
```

* RHEL (8.10)
  ```shell
  sudo yum install -y wget tar git curl gzip procps-ng
  ```

* RHEL (9.4, 9.6, 10.0)
  ```shell
  sudo yum install -y --allowerasing wget tar git curl gzip procps-ng
  ```

* SLES 15 (SP6, SP7)
  ```shell
  sudo zypper install -y wget tar git-core curl gzip gawk
  ```

* Ubuntu (22.04, 24.04, 25.04, 25.10)
  ```shell
  sudo apt-get update
  sudo apt-get install -y wget tar git curl gzip
  ```

_**Note:**_ _If you are building Apache Kafka from source, it is recommended to choose the same JDK variant for building Cruise Control._

#### 3. Install Java

* With IBM Semeru Runtime
    * Download and install IBM Semeru Runtime (Java 17) on all above mentioned distribution (except ub25.x) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With Eclipse Adoptium Temurin Runtime
  * Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/temurin/releases?version=17&os=any&arch=any).

* With OpenJDK 17
  * RHEL (8.10, 9.4, 9.6)
    ```bash
    sudo yum install -y java-17-openjdk java-17-openjdk-devel
    ```
  * SLES 15 (SP6, SP7)
    ```bash
    sudo zypper install -y java-17-openjdk java-17-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04, 25.04, 25.10)
    ```bash
    sudo apt-get install -y openjdk-17-jdk
    ```

_**Note:**_ _At the time of creation of these build instructions, Cruise Control was verified with Semeru and Temurin runtime version 17.0.17.0.10-1 (build 17.0.17+10)._

#### 4. Set environment variables
```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

#### 5. Download and build Cruise Control
```bash
cd $SOURCE_ROOT
git clone -b 2.5.146 https://github.com/linkedin/cruise-control.git
cd cruise-control
./gradlew jar
```

#### 6. Testing (Optional)
Building kafka image needed to run tests
* Docker packages for RHEL, SLES and Ubuntu can be installed by following the instructions [here](https://docs.docker.com/engine/install/#server).

```bash
cd $SOURCE_ROOT/cruise-control
wget https://raw.githubusercontent.com/linux-on-ibm-z/dockerfile-examples/b30616065fd8c88d38fad8e74680f743b54ce761/ApacheKafka/Dockerfile #on all distros except RHEL10 and Ubuntu25.10
sed -i 's/3\.9\.0/3\.9\.1/g' Dockerfile #on all distros except RHEL 10 and Ubuntu 25.10
docker build -t apache/kafka:3.9.1 . #on all distros except RHEL 10 and Ubuntu 25.10
./gradlew test --continue
```

_**Notes:**_
* Since docker is not available on RHEL 10 and Ubuntu 25.10, some tests will fail due to missing Apache Kafka docker image. 
* _When using the distribution's openjdk-17 packages on RHEL 9.x, 10.x and SLES 15.x, the following tests will fail if the DEFAULT system wide crypto-policy mode is in effect:_
  ```
  com.linkedin.kafka.cruisecontrol.metricsreporter.CruiseControlMetricsReporterSslTest > testUpdatingMetricsTopicConfig
  com.linkedin.kafka.cruisecontrol.metricsreporter.CruiseControlMetricsReporterSslTest > testReportingMetrics
  com.linkedin.kafka.cruisecontrol.metricsreporter.CruiseControlMetricsReporterSslTest > testGetKafkaBootstrapServersConfigure
  ```
  _The tests will pass if the LEGACY crypto-policy mode is in effect or if the crypto-policy package is not installed. The same tests also fail on x86_64 RHEL 9.x , 10.x and SLES 15.x._

#### 7. Verification

Follow official quickstart guide given [here](https://github.com/linkedin/cruise-control/tree/2.5.146#quick-start) to verify the installation. The Cruise Control server requires connection to one or more Apache Kafka servers, Apache Kafka can be downloaded from [here](https://kafka.apache.org/downloads)

_**Notes:**_
* _The default capacity configuration file (`config/capacityJBOD.json`) assumes that at least two Kafka brokers should be present, so you might need to modify the Kafka server configuration accordingly. Please check the [wiki page](https://github.com/linkedin/cruise-control/wiki/Configurations) for more configuration options._

## References:
- https://github.com/linkedin/cruise-control
- https://github.com/linkedin/cruise-control/wiki
