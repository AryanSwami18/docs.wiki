# Building RabbitMQ

Below versions of RabbitMQ is available in respective distributions at the time of creation of these build instructions:

* Ubuntu 18.04 has `3.6.10-1`
* Ubuntu 20.04 has `3.8.2`
* Ubuntu (22.04, 22.10) have `3.9.13-1`
* SLES (15 SP3, 15 SP4) have `3.8.11-3.3.3`

The instructions provided below specify the steps to build [RabbitMQ](https://rabbitmq.com/) version 3.11.4 on Linux on IBM Z for the following distributions:
*	RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
*	SLES (12 SP5, 15 SP3, 15 SP4)
*	Ubuntu (18.04, 20.04, 22.04, 22.10)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and install RabbitMQ

#### 1.1) Build using script

If you want to build RabbitMQ using manual steps, go to STEP 1.2.

Use the following commands to build RabbitMQ using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/RabbitMQ). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/RabbitMQ/3.11.4/build_rabbitmq.sh

# Build RabbitMQ
bash build_rabbitmq.sh

```

If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```  

* RHEL (7.8, 7.9)
  ```
  sudo yum install -y sed glibc-common gcc gcc-c++ gzip findutils zip unzip libxslt xmlto patch subversion ca-certificates xz xz-devel git wget tar make curl java-1.8.0-ibm java-1.8.0-ibm-devel wget tar make perl gcc gcc-c++ openssl openssl-devel ncurses-devel ncurses unixODBC unixODBC-devel hostname
  ```

* Install make 4 or later (For RHEL 7.x)
    ```bash
    cd $SOURCE_ROOT
    wget https://ftp.gnu.org/gnu/make/make-4.2.tar.gz
    tar -xvf make-4.2.tar.gz
    cd make-4.2
    ./configure
    make && sudo make install
    export PATH=/usr/local/bin/:$PATH
    ```

* Build Python 3.10 (For RHEL 7.x)

  Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.x)

* RHEL (8.4, 8.6, 8.7)
  ```
  sudo yum install -y sed  make glibc-common gcc gcc-c++ gzip findutils zip unzip libxslt xmlto patch subversion ca-certificates xz xz-devel git wget tar make curl java-1.8.0-openjdk java-1.8.0-openjdk-devel perl gcc openssl-devel ncurses-devel ncurses unixODBC unixODBC-devel glibc-locale-source glibc-langpack-en python3 rsync hostname diffutils
  sudo alternatives --set python /usr/bin/python3
  ```
* RHEL (9.0, 9.1)
  ```
  sudo yum install -y sed  make glibc-common gcc gcc-c++ gzip findutils zip unzip libxslt xmlto patch subversion ca-certificates xz xz-devel git wget tar make curl java-1.8.0-openjdk java-1.8.0-openjdk-devel perl gcc openssl-devel ncurses-devel ncurses unixODBC unixODBC-devel glibc-locale-source glibc-langpack-en python3 rsync hostname diffutils
  ```
  
* SLES (12 SP5, 15 SP3, 15 SP4)
  ```
  sudo zypper install -y make tar wget gcc gcc-c++ glibc-locale glibc-i18ndata sed curl zip unzip libxslt xmlto patch subversion procps git-core python3-devel python3-xml java-1_8_0-openjdk  java-1_8_0-openjdk-devel wget tar make perl gcc gcc-c++ libopenssl-devel libssh-devel ncurses-devel unixODBC unixODBC-devel xz gzip gawk net-tools
  sudo ln -sf /usr/bin/python3 /usr/bin/python
  ```

* Ubuntu 18.04
  ```
  sudo apt-get update
  sudo apt-get install -y locales openssl wget tar xz-utils make python3 xsltproc rsync git zip sed wget tar make perl openssl gcc g++ libncurses-dev libncurses5-dev unixodbc unixodbc-dev libssl-dev openjdk-8-jdk libwxgtk3.0-dev xsltproc libxml2-utils
  sudo ln -sf /usr/bin/python3 /usr/bin/python
  ```
* Ubuntu (20.04, 22.04, 22.10)
  ```
  sudo apt-get update
  sudo apt-get install -y locales openssl wget tar xz-utils make python3 xsltproc rsync git zip sed wget tar make perl openssl gcc g++ libncurses-dev libncurses5-dev unixodbc unixodbc-dev libssl-dev openjdk-8-jdk xsltproc libxml2-utils
  sudo ln -sf /usr/bin/python3 /usr/bin/python
  ```

* Install Erlang 25.1

  See this article for complete build/install instructions: [Building Erlang on Z](https://github.com/linux-on-ibm-z/docs/wiki/Building-Erlang).


#### 1.3) Set environment variables

  ```bash
  export PATH=$PATH:$ERL_TOP/bin
  sudo localedef -c -f UTF-8 -i en_US en_US.UTF-8
  export LC_ALL=en_US.UTF-8
  ```
_**Note:** `ERL_TOP` is defined when installing Erlang. However, if you install Erlang via script, erl is already in /usr/bin_

#### 1.4) Install Elixir
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/elixir-lang/elixir.git
  cd elixir && git checkout v1.13.4
  make
  sudo env PATH=$PATH make install
  export PATH=/usr/local/bin:$PATH
  elixir --version
  ```

#### 1.5) Download the source and build RabbitMQ Server
  ```bash
  cd $SOURCE_ROOT
  wget https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.11.4/rabbitmq-server-3.11.4.tar.xz
  tar -xf rabbitmq-server-3.11.4.tar.xz
  cd rabbitmq-server-3.11.4
  make
  sudo env PATH=$PATH make install   # For RHEL and SLES
  sudo make install                  # For Ubuntu only
  ```

## Step 2: Start RabbitMQ server(Optional)

#### 2.1) Running RabbitMQ from source(Optional)
  ```bash
  cd $SOURCE_ROOT/rabbitmq-server-3.11.4
  sudo env PATH=$PATH make run-broker
  ```

#### 2.2) Running RabbitMQ from script (Optional)
  * Create directory for RabbitMQ
    ```
    sudo mkdir /etc/rabbitmq
    ```

    _**Note:** RabbitMQ comes with default built-in settings which will be sufficient for running your RabbitMQ server effectively. In case you need to customize the settings for the RabbitMQ server, copy the `rabbitmq.config` file into `/etc/rabbitmq` directory._

  * Enable RabbitMQ management plugin and start RabbitMQ server
    ```bash
    cd $SOURCE_ROOT/rabbitmq-server-3.11.4
    sudo ln -s $PWD/plugins deps/rabbit/plugins
    sudo mkdir -p ${SOURCE_ROOT}/rabbitmq-server-3.11.4/deps/rabbit/
    cp -r escript/ ${SOURCE_ROOT}/rabbitmq-server-3.11.4/deps/rabbit/
    sudo deps/rabbit/scripts/rabbitmq-plugins enable rabbitmq_management
    sudo deps/rabbit/scripts/rabbitmq-server
    ```  

_**Note:**_  
	_RabbitMQ management UI is available at `http://localhost:15672`_  
	_If build fails with `erl: not found` use below command._  
	```  
	sudo deps/rabbit/scripts/rabbitmq-server -detached  
	```  

#### References:
- http://www.rabbitmq.com/
- https://www.rabbitmq.com/which-erlang.html#compatibility-matrix
