# Building Marathon


**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

The instructions provided below specify the steps to build [Marathon](https://mesosphere.github.io/marathon) version 1.8.222 on Linux on IBM Z for the following distributions:
*	RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
*	SLES (12 SP5, 15 SP2)
*	Ubuntu (18.04, 20.04)


_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


### Step 1: Install Apache Mesos
Apache Mesos is a pre-requisite for using Marathon.

If you want to build and install Apache Mesos using manual steps, please refer to the build instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Mesos). Otherwise, use the following commands to use the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheMesos/). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheMesos/1.11.0/build_mesos.sh

# Build mesos
bash build_mesos.sh   [Provide `-j openjdk` option for executing build using OpenJDK]
```
* _Note:_ The script installs mesos in the `/usr/share/` directory. Marathon is verified using Mesos v1.11.0 at the time of creation of these build instructions.

### Step 2: Build using script

If you want to build Marathon using manual steps, go to STEP 3.

Use the following commands to build Marathon using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Marathon). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Marathon/1.8.222/build_marathon.sh

# Build marathon
bash build_marathon.sh   [Provide -o option for executing build using OpenJDK]
```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 3 to follow manual build steps.


### Step 3: Build Marathon
Marathon can be built from source or can be installed using pre-built package

```bash
  export SOURCE_ROOT=/<source_root>/
  ```

#### 3.1) Build from source

* Install dependencies

	* RHEL (7.8, 7.9)

		* With IBM-SDK
		```bash
		sudo yum install git tar wget java-1.8.0-ibm-devel patch which
		```

		* With OpenJDK
		```bash
		sudo yum install git tar wget java-1.8.0-openjdk-devel patch which
		```

	* RHEL (8.1, 8.2, 8.3)

		* With OpenJDK
		```bash
		sudo yum install git tar wget java-1.8.0-openjdk-devel patch which
		```

	* SLES (12 SP5, 15 SP2)

		* With IBM-SDK
		```bash
		sudo zypper install git wget tar java-1_8_0-ibm-devel patch which
		```

		* With OpenJDK
		```bash
		sudo zypper install git wget tar java-1_8_0-openjdk-devel patch which
		```

	* Ubuntu (18.04, 20.04)

		* With IBM-SDK
		```bash
		sudo apt-get install git tar wget patch
		```
		To install IBM Java 8, download IBM Java 8 SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.

		* With OpenJDK
		```bash
		sudo apt-get install git tar wget openjdk-8-jdk patch
		```

* Set environment variables
```bash
export JAVA_HOME=<path to java>
export JAVA_TOOL_OPTIONS='-Xmx2048M'
export PATH=$JAVA_HOME/bin:$PATH
```

* Install sbt
```bash
cd $SOURCE_ROOT
wget https://github.com/sbt/sbt/releases/download/v1.2.7/sbt-1.2.7.tgz
tar -zxvf sbt-1.2.7.tgz
export PATH=$PWD/sbt/bin:$PATH
```

* Download source code and build
```bash
cd $SOURCE_ROOT
git clone https://github.com/mesosphere/marathon.git
cd marathon
git checkout v1.8.222
sbt stage
```
Launcher script and libs will be available at `$SOURCE_ROOT/marathon/target/universal/stage`.
_**NOTE:** If build fails with error `Cannot allocate memory` or `Failed to allocate default memory space` set the below sbt parameter and build again._
   ```bash
   export SBT_OPTS="-Xmx2g"
   ```

* Package Marathon into a tarball (optional)

```bash
sbt universal:packageZipTarball
```
The packaged Marathon tarball will be available at `$SOURCE_ROOT/marathon/target/universal/marathon-1.8.222.tgz`.


#### 3.2) Install from [pre-built](https://downloads.mesosphere.io/marathon/builds/1.8.222-86475ddac/marathon-1.8.222-86475ddac.tgz) package

* Install dependencies.
	* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
	```bash
	sudo yum install tar wget
	```

	* SLES (12 SP5, 15 SP2)
	```bash
	sudo zypper install wget tar
	```

	* Ubuntu (18.04, 20.04)
	```bash
    sudo apt-get install tar wget
    ```

* Get pre-built package
```bash
cd $SOURCE_ROOT
wget https://downloads.mesosphere.io/marathon/builds/1.8.222-86475ddac/marathon-1.8.222-86475ddac.tgz
mkdir marathon/
tar xzf marathon-1.8.222-86475ddac.tgz -C marathon/ --strip-components=1
rm marathon-1.8.222-86475ddac.tgz
```

## Step 4: Start Marathon

#### 4.1) Start the Zookeeper service
```bash
cd /<path to mesos>/build/3rdparty/zookeeper-3.4.8   # /usr/share/mesos/ in case of using script
cp conf/zoo_sample.cfg conf/zoo.cfg
sudo env PATH=$PATH ./bin/zkServer.sh start
```

#### 4.2) Start Apache Mesos
```bash
export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib
mesos-local --ip=<ip_address>
```

#### 4.3) Start Marathon master

```bash
export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib
cd $SOURCE_ROOT/marathon
```

* If you built and installed using the script or manually:
```bash
sbt 'run --master <ip_address>:5050 --zk zk://<ip_address>:2181/marathon'
```

* If you installed using the pre-built package:
```bash
./bin/marathon --master <ip_address>:5050 --zk zk://<ip_address>:2181/marathon
```

#### 4.4) Access Web UI

* Access UI  ```http://<ip_address>:8080``` in your browser.

### References:
For more information on how to run Marathon in production and configuration options, see the [Marathon docs](https://mesosphere.github.io/marathon/docs/).

