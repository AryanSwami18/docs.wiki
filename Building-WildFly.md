# Building WildFly

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

WildFly binaries are available and can be downloaded from [here](https://wildfly.org/downloads/). To use these binaries, different Java flavors can be installed on mentioned distributions.

## Step 1: Install Java

* RHEL (7.6, 7.7,7.8, 8.1, 8.2)
  * With IBM SDK
    * For RHEL 7.x

    ```bash
    sudo yum install -y java-1.8.0-ibm-devel java-1.8.0-ibm
    ```

    * For RHEL 8.x
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).

  * With OpenJDK

    ```bash
    sudo yum install -y java-1.8.0-openjdk-devel
    ```

  * With AdoptOpenJDK 8 or 11
    * Download and install AdoptOpenJDK 8 or 11 (Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=openj9).
  
* Ubuntu (16.04, 18.04, 20.04)
  * With IBM SDK
    * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).

  * With OpenJDK

    ```bash
    sudo apt-get update
    sudo apt-get install -y openjdk-8-jdk
    sudo apt-get install -y openjdk-11-jdk  (Ubuntu 20.04 Only)
    ```

  * With AdoptOpenJDK 8 or 11
    * For Ubuntu 16.04 and 18.04
     * Download and install AdoptOpenJDK 8 or 11 (Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=openj9).

    * For Ubuntu 20.04 only
     * Download and install AdoptOpenJDK 11 (Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=openj9).

 Note: AdoptOpenJDK 8 version `jdk8u252-b09` and AdoptOpenJDK 11 version `jdk-11.0.7+10` were used when verifying these instructions.

 Note: In case you run into errors such as `libffi.so.6: cannot open shared object file` on ubuntu 16.04 for AdoptOpenJDK 8, Install `libffi6` package via

```bash
sudo apt-get update
sudo apt-get install -y libffi6
```

## Step 2: Set Environment Variables

```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

## Step 3: Run the server

To start the server, extract binary tar to /<source_root>/ and follow steps given below

```bash
export SOURCE_ROOT=/<source_root>/
```

* Standalone Mode

```bash
sh $SOURCE_ROOT/<wildfly-<version_binary_folder>bin/standalone.sh -b 0.0.0.0 -bmanagement 0.0.0.0
```

* Domain Mode

```bash
sh $SOURCE_ROOT/<wildfly-<version>_binary_folder>bin/domain.sh -b 0.0.0.0 -bmanagement 0.0.0.0
```

Note: If the server fails to start on with the error `WFLYCTL0113: '' is an invalid value for parameter instance-id. Values must have a minimum length of 1 characters`, make sure the `hostname` command is installed and the environ variable is set via ```export HOSTNAME=`hostname` ```

Open `http://<ip_address>:8080/` in your browser to access Web UI.

## References:

<https://wildfly.org>

