# Apache Storm

**Note:** This package uses Log4j. Please see details [here](https://logging.apache.org/log4j/2.x/security.html), for the updates on security vulnerabilities.

#### _General Notes:_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Storm binaries are available and can be downloaded from [here](https://storm.apache.org/downloads.html).

_**Note:** Apache Storm(v2.4.0) was verified at the time of creation of these instructions_

## Step 1: Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```
* RHEL (7.8, 7.9)
  ```
  sudo yum install -y curl java-1.8.0-openjdk-devel which procps tar wget python 
  ```
   
* RHEL (8.2, 8.4, 8.5)
  ```bash
  sudo yum install -y java-1.8.0-openjdk-devel curl which procps tar wget python3 
  sudo ln /usr/bin/python3 /usr/bin/python
  ```

* SLES (12 SP5, 15 SP3)
  ```
  sudo zypper install -y curl which tar wget python
  ```

* Ubuntu (18.04, 20.04, 21.10)
  ```bash
  sudo apt update
  sudo apt-get install -y curl tar wget python gnupg2
  sudo ln -sf /usr/bin/python2 /usr/bin/python  # For Ubuntu (20.04, 21.10) only
  ```
## Step 2: Set environment variables
```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

## Step 3: Download Rocksdb v6.27.3 jar for s390x
```bash
cd $SOURCE_ROOT/
wget https://repo1.maven.org/maven2/org/rocksdb/rocksdbjni/6.27.3/rocksdbjni-6.27.3.jar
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
	
   *   Replace Rocksdbjni Jar for s390x.
	   ```bash
		cd $SOURCE_ROOT
		mv  $SOURCE_ROOT/rocksdbjni-6.27.3.jar  $SOURCE_ROOT/<apache_storm_folder>/lib/rocksdbjni-5.18.4.jar
		```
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
- https://github.com/apache/storm/blob/v2.4.0/DEVELOPER.md