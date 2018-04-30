# Building RabbitMQ

Below versions of RabbitMQ is available in respective distributions at the time of creation of these build instructions:

* Ubuntu 16.04 has `3.5.7-1`
* Ubuntu (17.10, 18.04) have `3.6.10-1`

The instructions provided below specify the steps to build RabbitMQ version 3.7.4 on Linux on IBM Z for the following distributions:
*	RHEL (6.9, 7.3, 7.4, 7.5)  
*	SLES (11 SP4, 12 SP2, 12 SP3)  
*	Ubuntu (16.04, 17.10, 18.04) 

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and installing RabbitMQ
#### 1.1) Install dependencies

* RHEL (6.9, 7.3, 7.4, 7.5)
  ```sh
  sudo yum install -y c gzip findutils zip unzip libxslt xmlto patch subversion ca-certificates ant ant-junit  xz xz-devel git wget tar make curl
  ```

* SLES 11 SP4
  ```sh
  sudo zypper install -y zip unzip libxslt xmlto patch subversion procps ant ant-junit python-devel python-xml  git-core xz wget-openssl1 tar make gcc gcc-c++
  ```

* SLES (12 SP2, 12 SP3)
  ```sh
  sudo zypper install -y curl zip unzip libxslt xmlto patch subversion procps ant ant-junit git-core  
  ```
  
* Ubuntu (16.04)
  ```sh
  sudo apt-get update
  sudo apt-get install ant openjdk-8-jdk openssl wget tar xz-utils make python xsltproc rsync git zip
  ```
* Ubuntu (17.10, 18.04)
  ```sh
  sudo apt-get update
  sudo apt-get install ant openjdk-8-jdk erlang openssl wget tar xz-utils make python xsltproc rsync git zip
  ``` 
  
 _**Note:** Check the installed version of `sed`. If the `sed` version is below `4.2.2`, use the following steps to build and install `sed 4.2.2` from source:_
  ```sh
  cd /<source_root>/
  wget http://ftp.gnu.org/gnu/sed/sed-4.2.2.tar.gz
  tar -xvzf sed-4.2.2.tar.gz
  cd /<source_root>/sed-4.2.2
  ./configure
  make
  sudo make install
  sudo cp /usr/local/bin/sed /usr/bin/sed
  ```
* Install make 4 or later
  
    Follow below steps if your system has `make` version lower than 4.0
    ```sh
    cd /<source_root>/ 
    wget http://infinity.kmeacollege.ac.in/gnu/make/make-4.1.tar.gz
    tar -xvf make-4.1.tar.gz
    cd make-4.1
    ./configure 
    make && sudo make install
    export PATH=/usr/local/bin/:$PATH
    ``` 
* Install Erlang (for Ubuntu 16.04, RHEL and SLES distributions only)
	
  See this article for complete build/install instructions: [Building Erlang on Z](https://github.com/linux-on-ibm-z/docs/wiki/Building-Erlang).

#### 1.2) Set environment variables (for RHEL and SLES distributions only)

  ```sh
  export JAVA_HOME=/usr/lib/jvm/java   ### only for RHEL distributions
  export JAVA_HOME=/usr/lib64/jvm/java ### only for SLES distributions
  export ANT_HOME=/usr/share/ant
  export PATH=$PATH:$ERL_TOP/bin:/usr/lib/erlang/lib/erl_interface-3.10/bin/:$JAVA_HOME/bin:$ANT_HOME
  ```
_**Note:** `ERL_TOP` is defined when installing Erlang._

#### 1.3) Install Elixir
  ```sh
  cd /<source_root>/
  git clone git://github.com/elixir-lang/elixir
  cd elixir && git checkout v1.6.1
  make
  sudo make install
  elixir --version
  ```
#### 1.4) Install Hex
  ```sh
  cd /<source_root>/
  git clone git://github.com/hexpm/hex.git
  cd hex &&  git checkout v0.17.3
  mix install
  mix hex.info
  ```
#### 1.5) Download the source and build RabbitMQ Server
  ```sh
  cd /<source_root>/
  wget https://dl.bintray.com/rabbitmq/all/rabbitmq-server/3.7.4/rabbitmq-server-3.7.4.tar.xz
  tar -xf rabbitmq-server-3.7.4.tar.xz
  cd rabbitmq-server-3.7.4 
  sudo cp <source_root>/hex/_build/dev/lib/hex/ebin/*  deps/.mix/archives/hex-0.17.3/hex-0.17.3/ebin/
  make 
  sudo make install
  ```
  
## Step 2: Testing(Optional)

#### 2.1) Test the RabbitMQ server
  ```sh
  cd /<source_root>/rabbitmq-server-3.7.4
  sudo make tests
  ```
  _**Note:** Instructions to run full server tests, integration tests and unit tests can be found [here](https://github.com/rabbitmq/rabbitmq-public-umbrella/tree/v3.7.x#running-tests)._

## Step 3: Start RabbitMQ server(Optional)

#### 3.1) Running RabbitMQ from source(Optional)
  ```sh
  cd /<source_root>/rabbitmq-server-3.7.4
  sudo make run-broker 
  ```
  _**Note:** RabbitMQ management UI is available at `http://localhost:15672`._

#### 3.2) Running RabbitMQ from script(Optional)
  * Create directory for RabbitMQ
    ```sh
    sudo mkdir /etc/rabbitmq
    ```

  _**Note:** RabbitMQ comes with default built-in settings which will be sufficient for running your RabbitMQ server effectively. In case you need to customize the settings for the RabbitMQ server, copy the `rabbitmq.config` file in `/etc/rabbitmq` directory._

  * Enable RabbitMQ management plugin and start RabbitMQ server
    ```sh
    cd /<source_root>/rabbitmq-server-3.7.4
    sudo ln -s $PWD/plugins deps/rabbit/plugins
    sudo deps/rabbit/scripts/rabbitmq-plugins enable rabbitmq_management
    sudo deps/rabbit/scripts/rabbitmq-server 
    ```

#### References:
http://www.rabbitmq.com/

