# Steps for Executing Akka Examples

The instructions provided below specify the steps to run Akka sample projects on Linux on IBM Z for the following distributions:
* RHEL (7.1, 7.2, 7.3)
* SLES (12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10, 17.04)

_**General Notes:**_

* When following the steps below, please use a standard permission user unless otherwise specified.
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it.

## 1. Install dependencies

* RHEL (7.1, 7.2, 7.3)
  
    ```bash
    sudo yum install git wget tar curl java-1.8.0-openjdk-devel.s390x java-1.8.0-openjdk.s390x
    ```

* SLES (12 SP1, 12 SP2)

    ```bash
    sudo zypper install git wget tar curl java-1_8_0-openjdk-devel java-1_8_0-openjdk
    ```

* Ubuntu (16.04, 16.10, 17.04)

    ```bash
    sudo apt-get update
    sudo apt-get install git wget tar curl openjdk-8-jdk openjdk-8-jdk-headless
    ```

## 2. Install sbt and maven build tool

* For sbt
     
        cd /<source_root>/ 
        wget http://11a36.http.tor01.cdn.softlayer.net/sbt/0.13.16/sbt-0.13.16.tgz
        tar zxvf sbt-0.13.16.tgz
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

## References

- Refer the readme of individual sample project in https://github.com/akka/akka-samples for more information
- http://developer.lightbend.com/guides/akka-quickstart-scala/
- http://developer.lightbend.com/guides/akka-quickstart-java/
