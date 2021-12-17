# Building Cruise Control

**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

The instructions provided below specify the steps to build [Cruise Control](https://github.com/linkedin/cruise-control) 2.5.70 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.2, 8.4)
* SLES (12 SP5, 15 SP2, 15 SP3)
* Ubuntu (18.04, 20.04, 21.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install Cruise Control

### Step 1: Build using script

If you want to build Cruise Control using manual steps, go to STEP 2.

Use the following commands to build Cruise Control using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/CruiseControl). Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CruiseControl/2.5.70/build_cruise_control.sh

# Build Cruise Control
bash build_cruise_control.sh
```

If the build completes successfully, go to STEP 5 for test execution. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install Dependencies

```shell
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.8, 7.9, 8.2, 8.4)

  * With OpenJDK 11:
    ```shell
    sudo yum install -y wget tar git curl gzip java-11-openjdk java-11-openjdk-devel
    ```

  * With AdoptOpenJDK 11:
    ```shell
    sudo yum install -y wget tar git curl gzip
    ```
    * Download and Install AdoptOpenJDK 11 (with OpenJ9 Large Heap or HotSpot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11)


* SLES (12 SP5, 15 SP2, 15 SP3)

  * With OpenJDK 11:
    ```shell
    sudo zypper install -y wget tar git curl gzip java-11-openjdk java-11-openjdk-devel
    ```

  * With AdoptOpenJDK 11:
    ```shell
    sudo zypper install -y wget tar git curl gzip
    ```
    * Download and Install AdoptOpenJDK 11 (with OpenJ9 Large Heap or HotSpot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11)

* Ubuntu (18.04, 20.04, 21.04)

  * With OpenJDK 11:
    ```shell
    sudo apt-get update
    sudo apt-get install -y wget tar git curl gzip openjdk-11-jdk
    ```

  * With AdoptOpenJDK 11:
    ```shell
    sudo apt-get update
    sudo apt-get install -y wget tar git curl gzip
    ```
    * Download and Install AdoptOpenJDK 11 (with OpenJ9 Large Heap or HotSpot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11)

_**Note:**_ _If you are building Apache Kafka from source, it is recommended to choose the same JDK variant for building Cruise Control._

### Step 3: Set environment variables
```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

### Step 4: Download and build Cruise Control
```bash
cd $SOURCE_ROOT
git clone https://github.com/linkedin/cruise-control.git
cd cruise-control
git checkout 2.5.70
curl -sSL https://github.com/linkedin/cruise-control/commit/917b78a193546cce59e56e3c83b9893aa125b116 | git apply
./gradlew jar
```

### Step 5: Testing (Optional)
```bash
cd $SOURCE_ROOT/cruise-control
./gradlew test
```

### Step 6: Verification

Follow official quickstart guide given [here](https://github.com/linkedin/cruise-control#quick-start) to verify the installation. The Cruise Control server requires connection to one or more Apache Kafka servers, instructions for building Apache Kafka 2.8.0 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Kafka/22c065973ab007118562c43ccd4dfd803720acdd)

_**Notes:**_
* _The default capacity configuration file (`config/capacityJBOD.json`) assumes that at least two Kafka brokers should be present, so you might need to modify the Kafka server configuration accordingly. Please check the [wiki page](https://github.com/linkedin/cruise-control/wiki/Configurations) for more configuration options._

* _You might encounter an error `ERROR Got exception in Cruise Control metrics reporter (com.linkedin.kafka.cruisecontrol.metricsreporter.CruiseControlMetricsReporter)
java.lang.IllegalStateException: Java Virtual Machine recent CPU usage is not available.` when running Cruise Control metrics reporter, this error could be safely ignored and will be eliminated with the patch applied in Step 4._

## References:
- https://github.com/linkedin/cruise-control
- https://github.com/linkedin/cruise-control/wiki
