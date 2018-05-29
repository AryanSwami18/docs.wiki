# Building Marathon
The instructions provided below specify the steps to build  [Marathon](https://github.com/mesosphere/marathon) version 1.5.6 on Linux on IBM Z for the following distributions:
*	RHEL (7.3, 7.4)
*	SLES (12 SP2, 12 SP3)
*	Ubuntu (16.04)


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

#### 1.1) Install package:
* RHEL (7.3, 7.4)

  * With IBM-SDK
    ```bash
    sudo yum install git tar wget java-1.8.0-ibm-devel.s390x patch which
	```

  * With OpenJDK
    ```bash
    sudo yum install git tar wget java-1.8.0-openjdk-devel patch which
    ```

* SLES (12 SP2, 12 SP3)

  * With IBM-SDK
    ```bash
    sudo zypper install git wget tar java-1_8_0-ibm java-1_8_0-ibm-devel  patch which
	```

  * With OpenJDK
    ```bash
    sudo zypper install git wget tar java-1_8_0-openjdk-devel patch which
	```

* Ubuntu (16.04)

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
wget https://dl.bintray.com/sbt/native-packages/sbt/0.13.11/sbt-0.13.11.tgz
tar -zxvf sbt-0.13.11.tgz
export PATH=/<source_root>/sbt/bin:$PATH
```

Note: [Reference for sbt installation](http://www.scala-sbt.org/0.13/tutorial/Setup.html)

#### 1.4) Install Apache Mesos

Apache Mesos v1.5.0 installation instructions can be found from [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Mesos).

## Step 2: Build Marathon

#### 2.1)  Download source code and build
```bash
cd /<source_root>/
git clone https://github.com/mesosphere/marathon.git
cd marathon
git checkout v1.5.6
sbt stage
```
Launcher script and libs will be available at `/<source_root>/marathon/target/universal/stage`.

_**NOTE:** If build fails with error `Cannot allocate memory` or `Failed to allocate default memory space` set the below sbt parameter and build again._
```bash
export SBT_OPTS="-Xmx2g"
```
#### 2.2) Package Marathon into a tarball (optional)

```bash
sbt universal:packageZipTarball
```
The packaged Marathon tarball will be available at `/<source_root>/marathon/target/universal/marathon-1.5.6.tgz`.

## Step 3: Start Marathon
#### 3.1) Start Zookeeper service using following commands
```bash
cd /<source_root>/mesos/build/3rdparty/zookeeper-3.4.8
cp conf/zoo_sample.cfg conf/zoo.cfg
sudo env PATH=$PATH ./bin/zkServer.sh start
```

#### 3.2) Start Marathon master  
_**Note:** Make sure `/usr/local/bin` is available in `PATH` environment variable._  

```bash
export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib
mesos-local
cd /<source_root>/marathon
sbt 'run --master localhost:5050 --zk zk://localhost:2181/marathon'
```

#### 3.3) Open ```http://<ip_address>:8080``` in your browser to access Web UI.

### References
For more information on how to run Marathon in production and configuration options, see the [Marathon docs](https://mesosphere.github.io/marathon/docs/).
