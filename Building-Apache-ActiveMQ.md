# Building Apache ActiveMQ

Below versions of [Apache ActiveMQ](https://activemq.apache.org/) are available in respective distributions at the time of creation of these build instructions:
*   Ubuntu 18.04 has `5.15.8`
*   Ubuntu (20.04, 20.10) have `5.15.11`

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


Apache ActiveMQ binaries are available and can be downloaded from [here](http://archive.apache.org/dist/activemq). To use these binaries, different Java flavors can be installed on mentioned distributions.


#### 1. Install Java

* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
  ```
  sudo yum install -y java-1.8.0-openjdk-devel net-tools wget tar
  ```

* SLES 12 SP5
  ```
  sudo zypper install -y java-1_8_0-openjdk-devel net-tools wget tar gzip
  ```

* SLES 15 SP2
  ```
  sudo zypper install -y java-1_8_0-openjdk-devel wget tar gzip net-tools-deprecated
  ```

* Ubuntu (18.04, 20.04, 20.10)
  ```
  sudo apt-get update
  sudo apt-get install -y openjdk-8-jdk net-tools wget tar
  ```

#### 2. Set JAVA_HOME

* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
  ```bash
  export JAVA_HOME=/usr/lib/jvm/java
  ```

* SLES (12 SP5, 15 SP2)
  ```bash
  export JAVA_HOME=/usr/lib64/jvm/java-openjdk
  ```

* Ubuntu (18.04, 20.04, 20.10)
  ```bash
  export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-s390x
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
    2021-01-26 20:54:43,073 | INFO  | Apache ActiveMQ 5.16.1 (localhost, ID:39235-1611694482911-0:1) is starting | org.apache.activemq.broker.BrokerService | main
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
http://activemq.apache.org/getting-started.html   
http://activemq.apache.org/web-samples.html   
http://activemq.apache.org/examples.html    
