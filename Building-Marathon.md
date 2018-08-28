# Building Marathon

[Marathon](https://mesosphere.github.io/marathon) is a container orchestration platform for Mesos and DC/OS.

The instructions provided below specify the steps to build Marathon version 1.6.352 on Linux on IBM Z for the following distributions:
*	RHEL (7.3, 7.4, 7.5)
*	SLES (12 SP2, 12 SP3)
*	Ubuntu (16.04, 18.04)


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

#### 1.1) Install package:
* RHEL (7.3, 7.4, 7.5)

  * With IBM-SDK
    ```bash
    sudo yum install git tar wget patch which
	```

    * To install IBM Java 8, download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.

  * With OpenJDK
    ```bash
    sudo yum install git tar wget java-1.8.0-openjdk-devel patch which
    ```

* SLES (12 SP2, 12 SP3)

  * With IBM-SDK
    ```bash
    sudo zypper install git wget tar patch which
	```

    * To install IBM Java 8, download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.

  * With OpenJDK
    ```bash
    sudo zypper install git wget tar java-1_8_0-openjdk-devel patch which
	```

* Ubuntu (16.04, 18.04)

  * With IBM-SDK
    ```bash
    sudo apt-get install git tar wget patch
    ```

    * To install IBM Java 8, download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.

  * With OpenJDK
    ```bash
    sudo apt-get install git tar wget openjdk-8-jdk patch
    ```

#### 1.2) Set environment variables:
```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

#### 1.3) Install sbt using the following steps
```bash
cd /<source_root>/
wget https://github.com/sbt/sbt/releases/download/v1.1.1/sbt-1.1.1.tgz
tar -zxvf sbt-1.1.1.tgz
export PATH=$PWD/sbt/bin:$PATH
```

#### 1.4) Install Apache Mesos

Apache Mesos v1.5.0 installation instructions can be found from [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Mesos).  Be sure to use the latest IBM Java 8 from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/).

## Step 2: Build Marathon

#### 2.1)  Download source code and build
```bash
cd /<source_root>/
git clone https://github.com/mesosphere/marathon.git
cd marathon
git checkout v1.6.352
sed -i -e 's/1.1.0/1.1.1/g' project/build.properties # Due to https://github.com/sbt/sbt/issues/3894
sed -i -e 's/2.12.4/2.12.6/g' build.sbt # for OpenJDK only
sbt stage
```
Launcher script and libs will be available at `/<source_root>/marathon/target/universal/stage`.
_**NOTE:** If build fails with error `Cannot allocate memory` or `Failed to allocate default memory space` set the below sbt parameter and build again._
```bash
export SBT_OPTS="-Xmx2g"
```

Alternatively, you can use the **binaries for Marathon** available [here](https://github.com/mesosphere/marathon/releases/download/v1.6.352/marathon-1.6.352-044939181.tgz). Please note that we have not fully verified this binary.     
Starting of Marathon server as mentioned in Step 3 below is the only verification performed on the binary.  


#### 2.2) Package Marathon into a tarball (optional)

```bash
sbt universal:packageZipTarball
```
The packaged Marathon tarball will be available at `/<source_root>/marathon/target/universal/marathon-1.6.352.tgz`.  


## Step 3: Start Marathon
#### 3.1) Start Zookeeper service using following commands
```bash
cd /<source_root>/mesos/build/3rdparty/zookeeper-3.4.8
cp conf/zoo_sample.cfg conf/zoo.cfg
sudo env PATH=$PATH ./bin/zkServer.sh start
```

#### 3.2) Start Marathon master

```bash
export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib
mesos-local
cd /<source_root>/marathon
sbt 'run --master localhost:5050 --zk zk://localhost:2181/marathon'
```

#### 3.3) Open ```http://<ip_address>:8080``` in your browser to access Web UI.

### References
For more information on how to run Marathon in production and configuration options, see the [Marathon docs](https://mesosphere.github.io/marathon/docs/).
