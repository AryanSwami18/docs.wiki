# Building Apache ActiveMQ

**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

Below versions of [Apache ActiveMQ](https://activemq.apache.org/) are available in respective distributions at the time of creation of these build instructions:
*   Ubuntu 18.04 has `5.15.8`
*   Ubuntu 20.04 has `5.15.11`
*   Ubuntu 21.04 has `5.16.1`

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


Apache ActiveMQ binaries are available and can be downloaded from [here](http://archive.apache.org/dist/activemq). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:** Apache ActiveMQ(v5.16.3) was verified at the time of creation of these instructions_

#### 1. Install Java

* RHEL (7.8, 7.9, 8.2, 8.4)
  * With IBM SDK
    ```bash
    sudo yum install -y java-1.8.0-ibm-devel net-tools wget tar
    ```

  * With OpenJDK
    ```bash
    sudo yum install -y java-11-openjdk-devel net-tools wget tar
    ```

  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    ```bash
    sudo yum install -y net-tools wget tar
    ```

    Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads), unzip binary and update `JAVA_HOME` and `PATH` accordingly.

* SLES 12 SP5
  * With IBM SDK
    ```bash
    sudo zypper install --auto-agree-with-licenses -y java-1_8_0-ibm-devel net-tools wget tar gzip
    ```

  * With OpenJDK
    ```bash
    sudo zypper install -y java-11-openjdk-devel net-tools wget tar gzip
    ```

  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    ```bash
    sudo zypper install -y net-tools wget tar gzip
    ```

    Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads), unzip binary and update `JAVA_HOME` and `PATH` accordingly.

* SLES (15 SP2, 15 SP3)
  * With IBM SDK
    ```bash
    sudo zypper install --auto-agree-with-licenses -y java-1_8_0-ibm-devel net-tools-deprecated wget tar gzip
    ```

  * With OpenJDK
    ```bash
    sudo zypper install -y java-11-openjdk-devel net-tools-deprecated wget tar gzip
    ```

  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    ```bash
    sudo zypper install -y net-tools-deprecated wget tar gzip
    ```

    Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads), unzip binary and update `JAVA_HOME` and `PATH` accordingly.

* Ubuntu (18.04, 20.04, 21.04)
  * With IBM SDK
    ```bash
    sudo apt-get update
    sudo apt-get install -y net-tools wget tar
    ```

     Download [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) SDK and follow the instructions as per given in the link. Update `JAVA_HOME` and `PATH` accordingly.

  * With OpenJDK
    ```bash
    sudo apt-get update
    sudo apt-get install -y openjdk-11-jdk net-tools wget tar
    ```

  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    ```bash
    sudo apt-get update
    sudo apt-get install -y net-tools wget tar
    ```

    Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads), unzip binary and update `JAVA_HOME` and `PATH` accordingly.

#### 2. Set JAVA_HOME

* Set environment variables only for OpenJDK:
  ```bash
  export JAVA_HOME=/usr/lib/jvm/java-11-openjdk               # Only for RHEL
  export JAVA_HOME=/usr/lib64/jvm/java-11-openjdk             # Only for SLES
  export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-s390x         # Only for Ubuntu
  ```

* Set environment variables only for IBM SDK:
  ```bash
  export JAVA_HOME=/usr/lib/jvm/java-1.8.0-ibm                # Only for RHEL
  export JAVA_HOME=/usr/lib64/jvm/java-1.8.0-ibm              # Only for SLES
  export JAVA_HOME=/<Path to IBM SDK>/                        # Only for Ubuntu
  ```

* Set environment variables only for IBM Semeru Runtime:
  ```bash
  export JAVA_HOME=/<Path to JDK>/
  ```

#### 3. Start ActiveMQ

To start the process, extract binary tarball to /<source_root>/ and follow steps given below
```bash
export SOURCE_ROOT=/<source_root>/
export PATH=$JAVA_HOME/bin:$PATH
cd $SOURCE_ROOT/<apache-activemq_binary_folder>/bin
./activemq console  # Run ActiveMQ as a foreground process or
./activemq start  # Run ActiveMQ as a daemon process
```

#### 4. Test the Installation
* Using the administrative interface
    ```
    Open the administrative interface
    URL: http://<HOST_NAME>:8161/admin
    Login: admin
    Password: admin
    ```
    * Navigate to "Queues"
    * Add a queue name and click create
    * Send test message by clicking on "Send to"

    _**Note:** If the administrative interface is not accessible when the activemq process is up, you can have the following change and restart the activemq process_
    ```shell
    sed -i "s/127.0.0.1/0.0.0.0/" $SOURCE_ROOT/<apache-activemq_binary_folder>/conf/jetty.xml
    cd $SOURCE_ROOT/<apache-activemq_binary_folder>/bin
    ./activemq stop
    ./activemq console # Run ActiveMQ as a foreground process or
    ./activemq start # Run ActiveMQ as a daemon process
    ```

* Logfile and console output
  * If ActiveMQ is up and running without problems, the Unix command shell will display information similar to the following log line:
  (see stdout output or ` $SOURCE_ROOT/apache-activemq_binary_folder/data/activemq.log`)
    ```
    2021-10-11 01:48:20,863 | INFO  | Apache ActiveMQ 5.16.3 (localhost, ID:ecos0036-37471-1634622498490-0:1) started | org.apache.activemq.broker.BrokerService | main
    ```
* Listen port
    * ActiveMQ's default port is 61616. From another window, run netstat command and search for port 61616.
    ```
    netstat -nl | grep 61616
    ```

* Get more ActiveMQ status
    ```
    ./activemq bstat
    ```

* Stopping ActiveMQ
    ```
    ./activemq stop
    ```

## References:
* http://activemq.apache.org/getting-started.html
* http://activemq.apache.org/web-samples.html
* http://activemq.apache.org/examples.html
