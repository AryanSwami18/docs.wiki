# Building Puppet

Below versions of Puppet are available in respective distributions at the time of creation of these build instructions:

* RHEL 6.10 has `3.6.2`
* RHEL 7.5 has `3.6.2`
* RHEL 7.6 has `3.6.2`
* Ubuntu 16.04 has `3.8.5`
* Ubuntu 18.04 has `5.4.0`

The instructions provided below specify the steps to build Puppet 6.5.0 on Linux on IBM Z for the following distributions
* RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15, 15 SP1)
* Ubuntu (16.04, 18.04)

**_Note:_** *on RHEL 6.10 only puppet agent is supported*

_**General Notes:**_  
 * _When following the steps below please use a standard permission user unless otherwise specified._

 * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build puppet using manual steps, go to STEP 2.

Use the following commands to build puppet using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Puppet). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Puppet/6.5.0/build_puppet.sh

# Build Puppet
bash build_puppet.sh -s [server/agent]
```
If the build completes successfully for master installation, go to STEP 2.12 and for agent installation, go to step 3.7. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

## Step 2: Puppetserver build

#### 2.1) Install following dependencies  
```
export SOURCE_ROOT=/<source_root>/
```
  * RHEL (7.5, 7.6, 7.7)
	```
    sudo yum install -y gcc-c++ readline-devel tar openssl unzip libyaml-devel PackageKit-cron openssl-devel make git wget sqlite-devel glibc-common hostname zip ant
	```
  * RHEL 8.0
	```
    sudo yum update -y
	sudo yum install -y  gcc-c++ readline-devel tar openssl unzip libyaml PackageKit-cron openssl-devel make git wget sqlite-devel glibc-common hostname procps-ng diffutils glibc-langpack-en zip  ant
    ```
                  
	
  * SLES (12 SP4, 15, 15 SP1)
    ```
    sudo zypper install -y gcc-c++ readline-devel tar openssl unzip libopenssl-devel make git wget sqlite-devel glibc-locale cron net-tools curl  zip  ant gawk gzip
	```

     * Build Openssl 1.0.2k
       ```bash
       cd $SOURCE_ROOT
       wget https://www.openssl.org/source/old/1.0.2/openssl-1.0.2k.tar.gz
       tar zxf openssl-1.0.2k.tar.gz
       cd openssl-1.0.2k
       ./config --prefix=/usr --openssldir=/etc/ssl --libdir=lib shared zlib-dynamic
       make
       sudo make install
       ```

     * Install openJDK8 (only for 12 SP4)
       ```
       sudo zypper install -y java-1_8_0-openjdk-devel
       export JAVA_HOME=/usr/lib64/jvm/java-1.8.0-openjdk-1.8.0
       export PATH=$JAVA_HOME/bin:$PATH
       ```
  * Ubuntu (16.04)
    ````
    sudo apt-get update
    sudo apt-get install -y wget zip unzip  tar git g++  make  ant rake  libreadline6 libreadline6-dev  openssl  libyaml-dev libssl-dev libsqlite3-dev libc6-dev cron locales ruby ruby-dev ant zip
	````
  
  * Ubuntu (18.04)
    ```
    sudo apt-get update
	sudo apt-get install -y g++ libreadline7 libreadline-dev tar make git wget libsqlite3-dev libc6-dev cron locales unzip libyaml-dev zlibc zlib1g-dev zlib1g libxml2-dev libgdbm-dev openssl1.0 libssl1.0-dev ant zip

* Set Environment Variables (except sles 12 sp4)
    ```bash
       cd $SOURCE_ROOT
       wget https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u222-b10/OpenJDK8U-jdk_s390x_linux_hotspot_8u222b10.tar.gz
       tar zxf OpenJDK8U-jdk_s390x_linux_hotspot_8u222b10.tar.gz
       export JAVA_HOME=$SOURCE_ROOT/jdk8u222-b10
       export PATH=$JAVA_HOME/bin:$PATH
       sudo ln -s /usr/lib64/libffi.so.7 /usr/lib64/libffi.so.6     # sles 15 and sles 15 sp1 only 
    ```
#### 2.2) Download and install Ruby
  * RHEL (7.5, 7.6, 7.7, 8.0)
    ````bash
    cd $SOURCE_ROOT
    wget http://cache.ruby-lang.org/pub/ruby/2.4/ruby-2.4.5.tar.gz
    tar -xvf ruby-2.4.5.tar.gz
    cd ruby-2.4.5
    ./configure && make && sudo -E make install
    ````

  * SLES (12 SP4, 15, 15 SP1)
    ````bash
    cd $SOURCE_ROOT
    wget http://cache.ruby-lang.org/pub/ruby/2.4/ruby-2.4.5.tar.gz
    tar -xvf ruby-2.4.5.tar.gz
    cd ruby-2.4.5
    ./configure LDFLAGS='-L/$SOURCE_ROOT/openssl-1.0.2k' --with-openssl-include=/$SOURCE_ROOT/openssl-1.0.2k/include --with-openssl-dir=/usr/
    make && sudo -E make install
    ````
	
  * Ubuntu 18.04
    ````bash
    cd $SOURCE_ROOT
    wget http://cache.ruby-lang.org/pub/ruby/2.4/ruby-2.4.1.tar.gz
    tar -xvf ruby-2.4.1.tar.gz
    cd ruby-2.4.1
    ./configure && make && sudo -E make install
    ````

#### 2.3) Install bundler

 * RHEL (7.5, 7.6, 7.7, 8.0), SLES (12 SP4, 15, 15 SP1) and Ubuntu 18.04
    ````
    cd $SOURCE_ROOT
    sudo /usr/local/bin/gem install bundler rake-compiler	
    ````

 * Ubuntu (16.04)
    ````
    cd $SOURCE_ROOT
    sudo /usr/bin/gem install bundler rake-compiler	
    ````

#### 2.4)  Build jffi

	cd $SOURCE_ROOT
	wget https://github.com/jnr/jffi/archive/jffi-1.2.18.tar.gz
	tar -xzvf jffi-1.2.18.tar.gz
	cd jffi-jffi-1.2.18
	ant jar

#### 2.5) Download and install `lein`

    cd $SOURCE_ROOT
    wget https://raw.githubusercontent.com/technomancy/leiningen/stable/bin/lein
    chmod +x lein && sudo  mv lein /usr/bin/

#### 2.6) Build `puppetserver`
**_Note:_** *It gets runtime crash when using OpenJDK-8 with puppetserver, but OpenJDK-11 works well*

 * Download and use openJDK-11
    ````
    cd $SOURCE_ROOT
    wget https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.3%2B7/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.3_7.tar.gz
    tar xvf OpenJDK11U-jdk_s390x_linux_hotspot_11.0.3_7.tar.gz
    export JAVA_HOME=$SOURCE_ROOT/jdk-11.0.3+7
    export PATH=$JAVA_HOME/bin:$PATH
    ````

 * Build `puppetserver`
    ````
    cd $SOURCE_ROOT
    git clone --recursive git://github.com/puppetlabs/puppetserver
    cd puppetserver
    git checkout 6.5.0
    cd ruby/puppet/
    git checkout 8cae8a17dbac08d2db0238d5bce2f1e4d1898d65
    cd ../..
    ./dev-setup
    ````
* Update `jruby` jars for  `puppetserver`

    ```bash
    cd $SOURCE_ROOT
    cp $SOURCE_ROOT/jffi-jffi-1.2.18/build/native.jar  ~/.m2/repository/com/github/jnr/jffi/1.2.17/jffi-1.2.17-native.jar
    unzip ~/.m2/repository/org/jruby/jruby-stdlib/9.2.0.0/jruby-stdlib-9.2.0.0.jar
    cp META-INF/jruby.home/lib/ruby/stdlib/ffi/platform/powerpc-aix/*.rb META-INF/jruby.home/lib/ruby/stdlib/ffi/platform/s390x-linux/
    zip -r std.jar META-INF
    cp std.jar ~/.m2/repository/org/jruby/jruby-stdlib/9.2.0.0/jruby-stdlib-9.2.0.0.jar
    ```
* Start `puppetserver`

    ```bash
    cd $SOURCE_ROOT/puppetserver
    lein run -c dev/puppetserver.conf
    ```
#### 2.7) Test `puppetserver`

````
    cd $SOURCE_ROOT/puppetserver
    lein test
    rake spec
````
**_Note:_** _There may be a few failures, which are also observed on x86_64 platform._

#### 2.8) Define config home directory $confdir
**_Note:_** *The defualt puppet configration directory is  `~/.puppetlabs/etc/puppet`. It is defined in $SOURCE_ROOT/puppetserver/dev/puppetserver.conf*

````bash
    export confdir=~/.puppetlabs/etc/puppet
    echo $confdir
````
If such directory does not exist, create one.
````bash	
    mkdir -p $confdir
````

#### 2.9) Create necessary directories and files in $confdir
````bash
    mkdir $confdir/modules
    mkdir $confdir/manifests
    cd $confdir
    touch puppet.conf
    wget https://raw.githubusercontent.com/puppetlabs/puppet/master/conf/auth.conf
    mkdir -p $confdir/opt/puppetlabs/puppet
    mkdir -p $confdir/var/log/puppetlabs
````
#### 2.10) Install Puppet
* RHEL (7.5, 7.6, 7.7, 8.0), SLES (12 SP4, 15, 15 SP1) and Ubuntu 18.04
````
    cd /<source_root>/
    sudo /usr/local/bin/gem install puppet -v 6.5.0
````

* Ubuntu (16.04)
````bash
    cd /<source_root>/
    sudo /usr/bin/gem install puppet -v 6.5.0
````


#### 2.11) Create "puppet" user and group
````bash
    sudo useradd -d /home/puppet -m -s /bin/bash puppet
    sudo /usr/local/bin/puppet resource group puppet ensure=present
````
**_Note:_** Set a user specified password for puppet user .Running **sudo passwd puppet** will prompt for new password
    
#### 2.12) Add the following parameters to $confdir/puppet.conf (assuming hostname of the server machine is server.myhost.com)
**_Note:_** *Hostname can found by running the command `hostname -f`* 
````bash
    [main]
          logdir = $confdir/var/log/puppetlabs
          basemodulepath = $confdir/modules
          server = server.myhost.com
          user  = puppet
          group = puppet
          pluginsync = false
    [master]
          certname = server.myhost.com
          autosign = true
````


#### 2.13) The Puppetserver runs on TCP port 8140. This port needs to be open on your server firewall (and any intervening firewalls and network devices), and your agent must be able to route and connect to the server. To do this, you need to have an appropriate firewall rule on your server, such as the following rule for the Netfilter firewall
````
    sudo iptables -A INPUT -p tcp -m state --state NEW --dport 8140 -j ACCEPT 
````

## Step 3: Puppet Agent Installation
#### 3.1) Install following dependencies
  
  * RHEL (6.10, 7.5, 7.6, 7.7)
    ````
    sudo yum install -y gcc-c++ readline-devel tar openssl unzip libyaml-devel PackageKit-cron openssl-devel make git wget sqlite-devel glibc-common hostname 
	````
  * RHEL 8.0
	```
    sudo yum update -y
	sudo yum install -y gcc-c++ readline-devel tar openssl unzip libyaml PackageKit-cron openssl-devel make git wget sqlite-devel glibc-common hostname procps-ng diffutils glibc-langpack-en
    ```
	
  * SLES (12 SP4, 15, 15 SP1)  
    ````
    sudo zypper install -y gawk gzip gcc-c++ readline-devel tar openssl unzip libopenssl-devel make git wget sqlite-devel glibc-locale cron net-tools curl
     ````
     * Build Openssl 1.0.2k
       ```bash
       cd $SOURCE_ROOT
       wget https://www.openssl.org/source/old/1.0.2/openssl-1.0.2k.tar.gz
       tar zxf openssl-1.0.2k.tar.gz
       cd openssl-1.0.2k
       ./config --prefix=/usr --openssldir=/etc/ssl --libdir=lib shared zlib-dynamic
       make
       sudo make install
       ```
	
  * Ubuntu (16.04)  
    ````
	sudo apt-get update
	sudo apt-get install -y g++ libreadline6 libreadline6-dev tar openssl unzip libyaml-dev libssl-dev make git wget libsqlite3-dev libc6-dev cron locales ruby ruby-dev
	````
  
  * Ubuntu (18.04)
    ````
    sudo apt-get update
	sudo apt-get install -y g++ libreadline7 libreadline-dev tar make git wget libsqlite3-dev libc6-dev cron locales unzip libyaml-dev zlibc zlib1g-dev zlib1g libxml2-dev libgdbm-dev openssl1.0 libssl1.0-dev
	````	

#### 3.2) Download and install Ruby
  * RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
    ````bash
    cd $SOURCE_ROOT
    wget http://cache.ruby-lang.org/pub/ruby/2.4/ruby-2.4.5.tar.gz
    tar -xvf ruby-2.4.5.tar.gz
    cd ruby-2.4.5
    ./configure && make && sudo -E make install
    ````

  * SLES (12 SP4, 15, 15 SP1)
    ````bash
    cd $SOURCE_ROOT
    wget http://cache.ruby-lang.org/pub/ruby/2.4/ruby-2.4.5.tar.gz
    tar -xvf ruby-2.4.5.tar.gz
    cd ruby-2.4.5
    ./configure LDFLAGS='-L/<source_root>/openssl-1.0.2k' --with-openssl-include=/<source_root>/openssl-1.0.2k/include --with-openssl-dir=/usr/
    make && sudo -E make install
    ````
	
  * Ubuntu 18.04
    ````bash
    cd $SOURCE_ROOT
    wget http://cache.ruby-lang.org/pub/ruby/2.4/ruby-2.4.1.tar.gz
    tar -xvf ruby-2.4.1.tar.gz
    cd ruby-2.4.1
    ./configure && make && sudo -E make install
    ````

#### 3.3) Install bundler
 * RHEL (6.10, 7.5, 7.6, 7.7, 8.0), SLES (12 SP4, 15, 15 SP1) and Ubuntu (18.04, 19.04)
    ````
    cd $SOURCE_ROOT
    sudo /usr/local/bin/gem install bundler rake-compiler	
    ````
	
 * Ubuntu (16.04)
    ````
    cd $SOURCE_ROOT
    sudo /usr/bin/gem install bundler rake-compiler	
    ````

#### 3.4) Install Puppet
* RHEL (6.10, 7.5, 7.6, 7.7, 8.0), SLES (12 SP4, 15, 15 SP1) and Ubuntu 18.04
````
    cd $SOURCE_ROOT
    sudo /usr/local/bin/gem install puppet -v 6.5.0
````

* Ubuntu (16.04)
````
    cd $SOURCE_ROOT
    sudo /usr/bin/gem install puppet -v 6.5.0
````

#### 3.5) Locate the  $confdir  by command    
**_Note:_** *Please make sure the directory `/usr/local/lib` has sufficent read and execute permissions to run the above command. Incase it doesn't, run `sudo chmod 755 /usr/local/lib` to give the necessary permissions. Make sure that `/usr/local/bin` is available in PATH environment variable.* 
````
    confdir=`puppet agent --configprint confdir`
    echo $confdir
````
The output gives the directory. If such directory does not exist, create one. 
````	
    mkdir -p $confdir
````

#### 3.6) Create necessary directories and files in  $confdir
````bash
    cd $confdir
    mkdir -p $confdir/opt/puppetlabs/puppet
    mkdir -p $confdir/var/log/puppetlabs
    touch puppet.conf
````

#### 3.7) Add the following parameters to $confdir/puppet.conf (assuming hostname of the server machine is server.myhost.com and hostname of the agent machine is agent.myhost.com)
**_Note:_** *Hostname can found by running the command `hostname -f`* 
````bash
    [main]
          logdir =  $confdir/var/log/puppetlabs
          basemodulepath = /etc/puppetlabs/puppet/modules
          server = server.myhost.com
          user  = puppet
          group = puppet
          pluginsync = false
     [agent]
          certname = agent.myhost.com
          report = true
          pluginsync = false
````

#### 3.8) Add an entry in /etc/hosts file with ipaddress and hostname of master node
````
     sudo vi /etc/hosts
     <master ipaddress> <server hostname>
````

## Step 4: Connecting the Master and Agent for the first time

#### 4.1) Run the puppetserver application
````
    cd $SOURCE_ROOT/puppetserver
    rm -rf ~/.puppetlabs/etc/puppet/ssl
    lein run -c dev/puppetserver.conf
````
Remove the previous `ssl` is an optional step.

#### 4.2) On the agent application (assuming the hostname of the agent is agent.myhost.com)
````
    sudo rm -rf /etc/puppetlabs/puppet/ssl
    puppet agent [--confdir /etc/puppetlabs/puppet ] -t --debug  [ --server server.myhost.com ]
````

## Step 5: Testing  
For testing, run the tests from the source code on Master machine. 
 
#### 5.1) Switch user to puppet, clone Puppet git repository in /home/puppet and execute "bundle install" to install the required gems    
````bash
    su puppet
    cd /home/puppet
    git clone git://github.com/puppetlabs/puppet
    cd puppet
    git checkout 6.5.0
    bundle install --path .bundle/gems/
````

#### 5.2) Running the test cases  
Few testcases need to be executed as root user and others as puppet user.  
	
###### 5.2.1) Execute testcases as root user:  
  
_* Unit testcases, except ssl, face, indirector, network related testcases, should be executed as root user._  
_* The integration testcases for provider and type should be executed as root user._   
_* **_Note:_** Run the  below commands as root user.You can switch to root user by running **exit**, if you are currently switched to puppet user._    

* Create a shell script   
    For example,` rootuser_tests.sh `
````bash
	cd /home/puppet/puppet  
	touch rootuser_tests.sh  
	chmod +x rootuser_tests.sh  
````

* Add the following content to the shell script         
````bash
	#!/bin/bash
	set -e
		
	echo "Running Unit testcases as root user"
	declare -a unittests1
	unittests1=$(ls spec/unit|egrep -v "ssl|face|indirector|network")
	unittest_list1=($unittests1)
	for i in "${unittest_list1[@]}"
	do
	  bundle exec rspec "spec/unit/$i"
	done
		
	echo "Running Integration testcases as root user"
	declare -a integration1
	integration1=$(ls spec/integration|egrep "provider|type")
	integration_list1=($integration1)
	for j in "${integration_list1[@]}"
	do
	  bundle exec rspec --exclude-pattern ./spec/integration/provider/service/systemd_spec.rb "spec/integration/$j"
	done
````

* Run the shell script
 
    * Ubuntu (16.04, 18.04)
    ```
    locale-gen "en_US.UTF-8"
	export LC_ALL="en_US.UTF8"
	./rootuser_tests.sh
    ```
    * RHEL (6.10, 7.5, 7.6, 7.7, 8.0) and SLES (12 SP4, 15, 15 SP1)
    ```
    export LC_ALL="en_US.UTF8"
	./rootuser_tests.sh
    ```

###### 5.2.2) Execute testcases as puppet user  
	
_* ssl, face, indirector, network related  unit testcases should be executed as puppet user._  
_* The integration testcases except provider and type related testcases should be executed as puppet user._   

    
* Create a shell script  
    For example `puppetuser_tests.sh` 
````bash
	cd /home/puppet/puppet
	touch puppetuser_tests.sh
	chmod +x puppetuser_tests.sh
````

* Add the following content to the script  
````bash
	#!/bin/bash
	set -e
		
	echo "Running Unit testcases as puppet user"
	declare -a unittests2
	unittests2=$(ls spec/unit|egrep "ssl|face|indirector|network")
	unittest_list2=($unittests2)
	for i in "${unittest_list2[@]}"
	do
		bundle exec rspec "spec/unit/$i"
	done
		
	echo "Running Integration testcases as puppet user"
	declare -a integration2
	integration2=$(ls spec/integration|egrep -v "data_binding_spec.rb|provider|type")
	integration_list2=($integration2)
	for j in "${integration_list2[@]}"
	do
	  bundle exec rspec "spec/integration/$j"
	done
````

* Switch user to puppet  
````
	su puppet
````
	
* Run the shell script  
````
	./puppetuser_tests.sh
````

 **_Note:_** There may be a few failures, which are also observed on x86_64 platform.
  
## References:

- [https://puppetlabs.com/](https://puppetlabs.com/)
- [Run Puppet Server from source](https://github.com/puppetlabs/puppetserver/blob/master/documentation/dev_running_from_source.markdown)
