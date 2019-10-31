# Building Marathon

[Marathon](https://mesosphere.github.io/marathon) is a container orchestration platform for Mesos and DC/OS.

The instructions provided below specify the steps to build Marathon version 1.7.50 on Linux on IBM Z for the following distributions:
*	RHEL (7.5, 7.6)
*	SLES (12 SP4, 15)
*	Ubuntu (16.04, 18.04, 19.04)


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1) Build using script

If you want to build marathon using manual steps, go to STEP 2.

Use the following commands to build mesos, which is pre-requisite for building marathon, using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheMesos) and then to build marathon using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Marathon). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheMesos/1.8.1/build_mesos.sh

# Build mesos
bash build_mesos.sh   [Provide -o option for executing build using OpenJDK]

wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Marathon/1.7.50/build_marathon.sh

# Build marathon
bash build_marathon.sh   [Provide -o option for executing build using OpenJDK]   
```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## Step 2: Install dependencies

#### 2.1) Install package:
* RHEL (7.5, 7.6)

  * With IBM-SDK
    ```bash
    sudo yum install git tar wget java-1.8.0-ibm-devel patch which 
	```
	
  * With OpenJDK
    ```bash
    sudo yum install git tar wget java-1.8.0-openjdk-devel patch which
    ```

* SLES (12 SP4, 15)

  * With IBM-SDK
    ```bash
    sudo zypper install git wget tar java-1_8_0-ibm-devel patch which 
    ```

  * With OpenJDK
    ```bash
    sudo zypper install git wget tar java-1_8_0-openjdk-devel patch which
    ```

* Ubuntu (16.04, 18.04, 19.04)

  * With IBM-SDK
    ```bash
    sudo apt-get install git tar wget patch
    ```
    * To install IBM Java 8, download IBM Java 8 SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.

  * With OpenJDK
    ```bash
    sudo apt-get install git tar wget openjdk-8-jdk patch
    ```

#### 2.2) Set environment variables:
```bash
export JAVA_HOME=<path to java>
export JAVA_TOOL_OPTIONS='-Xmx2048M'
export PATH=$JAVA_HOME/bin:$PATH
```

#### 2.3) Install sbt using the following steps
```bash
cd /<source_root>/
wget https://github.com/sbt/sbt/releases/download/v1.1.1/sbt-1.1.1.tgz
tar -zxvf sbt-1.1.1.tgz
export PATH=$PWD/sbt/bin:$PATH
```

#### 2.4) Install Apache Mesos

Apache Mesos v1.8.0 installation instructions can be found from [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Mesos). 

## Step 3: Build Marathon

#### 3.1)  Download source code and build
```bash
cd /<source_root>/
git clone https://github.com/mesosphere/marathon.git
cd marathon
git checkout v1.7.50
sed -i -e 's/1.1.0/1.1.1/g' project/build.properties		# Due to https://github.com/sbt/sbt/issues/3894
sed -i -e 's/2.12.4/2.12.6/g' build.sbt				# Only for OpenJDK
sbt stage
```
Launcher script and libs will be available at `/<source_root>/marathon/target/universal/stage`.

_**NOTE:** If build fails with error `Cannot allocate memory` or `Failed to allocate default memory space` set the below sbt parameter and build again._
```bash
export SBT_OPTS="-Xmx2g"
```

#### 3.2) Package Marathon into a tarball (optional)

```bash
sbt universal:packageZipTarball
```
The packaged Marathon tarball will be available at `/<source_root>/marathon/target/universal/marathon-1.7.50.tgz`.  


## Step 4: Start Marathon
#### 4.1) Start Zookeeper service using following commands
```bash
cd /<source_root>/mesos/build/3rdparty/zookeeper-3.4.8
cp conf/zoo_sample.cfg conf/zoo.cfg
sudo env PATH=$PATH ./bin/zkServer.sh start
```

#### 4.2) Start Marathon master

```bash
export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib
mesos-local
cd /<source_root>/marathon
sbt 'run --master <ip_address>:5050 --zk zk://<ip_address>:2181/marathon'
```

#### 4.3) Open ```http://<ip_address>:8080``` in your browser to access Web UI.

### References
For more information on how to run Marathon in production and configuration options, see the [Marathon docs](https://mesosphere.github.io/marathon/docs/).
