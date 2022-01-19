# Building Cruise Control

_**ATTENTION!!! This package uses Log4j. Please see details [here](https://logging.apache.org/log4j/2.x/security.html), for the updates on security vulnerabilities.**_

The instructions provided below specify the steps to build [Cruise Control](https://github.com/linkedin/cruise-control) 2.5.80 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* SLES (12 SP5, 15 SP3)
* Ubuntu (18.04, 20.04, 21.04, 21.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install Cruise Control

### Step 1: Build using script

If you want to build Cruise Control using manual steps, go to STEP 2.

Use the following commands to build Cruise Control using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/CruiseControl). Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CruiseControl/2.5.80/build_cruise_control.sh

# Build Cruise Control
bash build_cruise_control.sh [Provide -j (Temurin11|Semeru11|OpenJDK11) option for building with specific java ]
```

If the build completes successfully, go to STEP 6 for test execution. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install Dependencies

```shell
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
  ```shell
  sudo yum install -y wget tar git curl gzip procps-ng
  ```

* SLES (12 SP5, 15 SP3)
  ```shell
  sudo zypper install -y wget tar git curl gzip gawk
  ```

* Ubuntu (18.04, 20.04, 21.04, 21.10)
  ```shell
  sudo apt-get update
  sudo apt-get install -y wget tar git curl gzip
  ```

_**Note:**_ _If you are building Apache Kafka from source, it is recommended to choose the same JDK variant for building Cruise Control._

### Step 3: Install Java

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9).
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
  * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

* With OpenJDK 11
  * RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
    ```bash
    sudo yum install -y java-11-openjdk java-11-openjdk-devel
    ```
  * SLES (12 SP5, 15 SP3)
    ```bash
    sudo zypper install -y java-11-openjdk java-11-openjdk-devel
    ```
  * Ubuntu (18.04, 20.04, 21.04, 21.10)
    ```bash
    sudo apt-get install -y openjdk-11-jdk
    ```

_**Note:**_ _At the time of creation of these build instructions, Cruise Control was verified with Semeru and Temurin runtime version 11.0.13.8 (build 11.0.13+8). If you are building Apache Kafka from source, it is recommended to choose the same JDK variant for building Cruise Control._

### Step 4: Set environment variables
```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

### Step 5: Download and build Cruise Control
```bash
cd $SOURCE_ROOT
git clone https://github.com/linkedin/cruise-control.git
cd cruise-control
git checkout 2.5.80
sed -i 's/io.github.classgraph:classgraph:4.8.117/io.github.classgraph:classgraph:4.8.115/g' ./build.gradle #IBM Semeru Runtime only
./gradlew jar
```

### Step 6: Testing (Optional)
```bash
cd $SOURCE_ROOT/cruise-control
./gradlew test
```

### Step 7: Verification

Follow official quickstart guide given [here](https://github.com/linkedin/cruise-control#quick-start) to verify the installation. The Cruise Control server requires connection to one or more Apache Kafka servers, instructions for building Apache Kafka 3.0.0 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Kafka/698543449974c5a433a7802f3abdb12bfb72caa6)

_**Notes:**_
* _The default capacity configuration file (`config/capacityJBOD.json`) assumes that at least two Kafka brokers should be present, so you might need to modify the Kafka server configuration accordingly. Please check the [wiki page](https://github.com/linkedin/cruise-control/wiki/Configurations) for more configuration options._

## References:
- https://github.com/linkedin/cruise-control
- https://github.com/linkedin/cruise-control/wiki
