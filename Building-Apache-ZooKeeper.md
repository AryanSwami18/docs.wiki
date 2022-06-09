# Building Apache ZooKeeper 

Below versions of Apache ZooKeeper are available in respective distributions at the time of creation of these instructions:

* Ubuntu 18.04 has `3.4.10`
* Ubuntu (20.04, 21.10, 22.04) has `3.4.13`

## _General Notes:_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

Apache ZooKeeper binaries are available and can be downloaded from [here](https://zookeeper.apache.org/releases.html). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:** Apache ZooKeeper(v3.7.0) was verified at the time of creation of these instructions_

## 1. Install Java

* RHEL (7.8, 7.9, 8.4, 8.5, 8.6)

  ```bash
  sudo yum install -y java-11-openjdk
  ```
  
* SLES (12 SP5, 15 SP3)

  ```bash
  sudo zypper install -y java-11-openjdk-devel
  ```

* Ubuntu (18.04, 20.04, 21.10, 22.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y openjdk-11-jre
  ```

## 2. Set Environment Variables

```bash
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
```

## 3. Start server

To start the server, extract binary tar to `/<source_root>/` and follow steps given below.

```bash
cd /<source_root>/<apache_zookeeper_binary_folder>/
mv conf/zoo_sample.cfg conf/zoo.cfg

bin/zkServer.sh start
bin/zkCli.sh
```
_**Note:**_ 
* _If encountering error message 'Starting zookeeper ... FAILED TO START', please check whether 'ps' command is enabled in bash._
* _User can rename existing sample config file or create their own zoo.cfg._

### References:

- <https://zookeeper.apache.org/>
