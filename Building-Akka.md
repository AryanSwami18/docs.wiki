# Steps for Executing Akka Examples

**Note:** These build instructions are no longer maintained.

The instructions provided below specify the steps to run Akka sample projects on Linux on IBM Z for the following distributions:
* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_

* When following the steps below, please use a standard permission user unless otherwise specified.
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

## 1. Install dependencies

* RHEL (7.5, 7.6, 7.7, 8.0)
  
    ```bash
    sudo yum install git wget tar curl java-1.8.0-openjdk-devel.s390x java-1.8.0-openjdk.s390x
    ```

* SLES (12 SP4, 15 SP1)

    ```bash
    sudo zypper install git wget tar curl java-1_8_0-openjdk-devel java-1_8_0-openjdk
    ```

* Ubuntu (16.04, 18.04, 19.10)

    ```bash
    sudo apt-get update
    sudo apt-get install git wget tar curl openjdk-8-jdk openjdk-8-jdk-headless
    ```

## 2. Install sbt and maven build tool

* For sbt
     
        cd /<source_root>/ 
        wget https://piccolo.link/sbt-1.3.7.tgz
        tar zxvf sbt-1.3.7.tgz
        export PATH=/<source_root>/sbt/bin:$PATH

* For maven

        cd /<source_root>/
        wget wget https://archive.apache.org/dist/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.tar.gz
        tar xzvf apache-maven-3.5.0-bin.tar.gz
        export JAVA_HOME=/<path_to_java_directory>/
        export PATH=/<source_root>/apache-maven-3.5.0/bin:$JAVA_HOME/bin:$PATH
        mvn --version

## 3. Running Akka Sample Projects

* Refer the below link to choose from available samples. Each sample provides README with instructions to run the samples.

    https://github.com/akka/akka-samples

*Note: For any akka-sample involving cassandra db, build jna from source and set LD_LIBRARY_PATH. Refer to https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Cassandra-3.11 for more details*

## References

- Refer the readme of individual sample project in https://github.com/akka/akka-samples
- http://developer.lightbend.com/guides/akka-quickstart-scala/
- http://developer.lightbend.com/guides/akka-quickstart-java/
