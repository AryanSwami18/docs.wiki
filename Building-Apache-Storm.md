# Apache Storm

#### _General Notes:_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Storm binaries are available and can be downloaded from [here](https://storm.apache.org/downloads.html).

_**Note:** Apache Storm (v2.5.0) was verified at the time of creation of these instructions_

## Step 1: Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.8, 7.9)
  ```bash
  sudo yum install -y curl which procps tar wget python3 gcc gcc-c++ bzip2 make
  ```
  RocksDB require a newer libstdc++ than the one available on RHEL 7.x so a newer version of GCC needs to be built:
  ```
  cd $SOURCE_ROOT
  ver=10.2.0
  wget https://ftp.gnu.org/gnu/gcc/gcc-${ver}/gcc-${ver}.tar.gz
  tar xzf gcc-${ver}.tar.gz
  cd gcc-${ver}
  ./contrib/download_prerequisites
  mkdir build-gcc
  cd build-gcc
  ../configure --enable-languages=c,c++ --disable-multilib
  make -j$(nproc)
  sudo make install
  sudo ldconfig /usr/local/lib64 /usr/local/lib
  ```

* RHEL (8.6, 8.8)
  ```bash
  sudo yum install -y curl which procps tar wget python3.11
  ```

* RHEL (9.0, 9.2)
  ```bash
  sudo yum install -y curl which procps tar wget python3
  ```

* SLES 12 SP5

  ```
  sudo zypper install -y curl which tar wget
  ```
  Install [Python 3.11.x](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.x).

* SLES (15 SP4, 15 SP5)
  ```
  sudo zypper install -y curl which tar wget python311
  sudo ln -sf /usr/bin/python3.11 /usr/bin/python3
  ```

* Ubuntu (20.04, 22.04, 23.04)
  ```bash
  sudo apt update
  sudo apt-get install -y curl tar wget python3 gnupg2
  ```

##  Step 2: Install Java

* RHEL (7.8, 7.9, 8.6, 8.8, 9.0, 9.2)

   * With Eclipse Temurin
      * Download and install Eclipse Temurin JDK (Java 11 or 17) from [here](https://adoptium.net/temurin/releases/).

   * With OpenJDK11
      ```
      sudo yum install -y java-11-openjdk-devel
      ```

   * With OpenJDK17 (RHEL 8.6, 8.8, 9.0, 9.2)
      ```
      sudo yum install -y java-17-openjdk-devel
      ```

* SLES (12 SP5, 15 SP4, 15 SP5)

   * With Eclipse Temurin
      * Download and install Eclipse Temurin JDK (Java 11 or 17) from [here](https://adoptium.net/temurin/releases/).

   * With OpenJDK11
      ```
      sudo zypper install -y java-11-openjdk-devel
      ```

   * With OpenJDK17 (SLES 15 SP4, 15 SP5)
      ```
      sudo zypper install -y java-17-openjdk-devel
      ```

* Ubuntu (20.04, 22.04, 23.04)

   * With Eclipse Temurin
      * Download and install Eclipse Temurin JDK (Java 11 or 17) from [here](https://adoptium.net/temurin/releases/).

   * With OpenJDK11
      ```
      sudo apt-get update
      sudo apt-get install -y openjdk-11-jdk
      ```

   * With OpenJDK17
      ```
      sudo apt-get update
      sudo apt-get install -y openjdk-17-jdk
      ```

## Step 3: Set environment variables
```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

## Step 4: Setting up a Storm cluster

*   Run Apache Zookeeper

    Apache ZooKeeper binaries are available and can be downloaded from [here](https://zookeeper.apache.org/releases.html).

    To start the server, extract binary tar to $SOURCE_ROOT and follow steps given below.

	```bash
	cd $SOURCE_ROOT/<apache_zookeeper_binary_folder>/
	mv conf/zoo_sample.cfg conf/zoo.cfg

	bin/zkServer.sh start
	bin/zkCli.sh
	```
	_**Note:**_
	* _If encountering error message 'Starting zookeeper ... FAILED TO START', please check whether 'ps' command is enabled in bash._
	* _User can rename existing sample config file or create their own zoo.cfg._


*  Run Apache Storm

   Extract binary tar to $SOURCE_ROOT and follow steps given below.
   ```bash
   cd $SOURCE_ROOT/<apache_storm_folder>/
   mkdir data
   ```
   *   Append below lines to  ` $SOURCE_ROOT/<apache_storm_folder>/conf/storm.yaml`.
		```diff
		 @@ -105,3 +105,13 @@
		 #        class: "org.apache.storm.metrics2.filters.RegexFilter"
		 #        expression: ".*my_component.*emitted.*"

		+storm.zookeeper.servers:
		+ - "localhost"
		+storm.local.dir: "$SOURCE_ROOT/<apache_storm_folder>/data"
		+ui.port: <port_no>
		+nimbus.seeds: ["localhost"]
		+supervisor.slots.ports:
		+ - 6700
		+ - 6701
		+ - 6702
		+ - 6703
		```
		_**Note:**_
		_The port is configured by ui.port. Please provide <port_no> of your choice. It is set to 8080 by default._
	
   *   Run the Storm daemons.
	   ```bash
		cd $SOURCE_ROOT/<apache_storm_folder>/
		nohup bin/storm nimbus &
		nohup bin/storm supervisor &
		nohup bin/storm ui &
		```
		_**Note:**_
		_The UI can be accessed by navigating your web browser to http://<ip_address>:{ui port}._
	
## References:
- http://storm.apache.org/releases/current/index.html
- https://github.com/apache/storm/blob/v2.5.0/DEVELOPER.md