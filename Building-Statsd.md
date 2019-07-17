# Building Statsd

The instructions provided below specify the steps to build Statsd version 0.8.3 on Linux on IBM Z for the following distributions:

* RHEL (7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
  
* RHEL (7.4, 7.5, 7.6)
  ```bash
   sudo yum install -y git wget tar unzip hostname make gcc-c++
  ```
		
* SLES (12 SP4, 15) 
  ```bash
   sudo zypper install -y git wget tar unzip python make gcc-c++
  ```
  
* Ubuntu (16.04, 18.04, 19.04)
  ```bash
   sudo apt-get update
   sudo apt-get install -y git wget tar unzip hostname python g++ make
  ```
  
* Install Nodejs  
  ```bash
  cd $SOURCE_ROOT
  wget https://nodejs.org/dist/v10.15.3/node-v10.15.3-linux-s390x.tar.xz
  chmod ugo+r node-v10.15.3-linux-s390x.tar.xz
  sudo tar -C /usr/local -xf node-v10.15.3-linux-s390x.tar.xz
  export PATH=$PATH:/usr/local/node-v10.15.3-linux-s390x/bin
  node -v
  ```
   
* Install GCC  (For RHEL only)
  ```bash
  sudo yum install -y wget tar make flex gcc gcc-c++ binutils-devel bzip2
  cd $SOURCE_ROOT
  wget https://ftpmirror.gnu.org/gcc/gcc-5.4.0/gcc-5.4.0.tar.gz
  tar -xf gcc-5.4.0.tar.gz && cd gcc-5.4.0/
  ./contrib/download_prerequisites && cd ..
  mkdir gccbuild && cd gccbuild
  ../gcc-5.4.0/configure --prefix=/opt/gcc-5.4.0 --enable-checking=release --enable-languages=c,c++ --disable-multilib
  make && sudo make install
  export PATH=/opt/gcc-5.4.0/bin:$PATH
  export LD_LIBRARY_PATH=/opt/gcc-5.4.0/lib64/
  gcc --version
  ```

#### Step 2: Install Statsd 

* Download Statsd source code
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/etsy/statsd.git
  cd statsd
  git checkout v0.8.3
  ```

* Install required npm dependencies
  ```bash
  npm install
  ```		
_**Note:**_ User can run `npm audit fix` command to automatically install compatible updates to vulnerable dependencies.

#### Step 3: Testing (Optional)

* Run test cases
  ```bash
  cd $SOURCE_ROOT/statsd/
  ./run_tests.js
  ```

#### Step 4: Run Statsd daemon
  ```bash
     cd $SOURCE_ROOT/statsd
     node stats.js /path/to/config
  ```
  
#### Step 5: Usage
  ```bash
     The basic line protocol expects metrics to be sent in the format:
     <metricname>:<value>|<type>
     e.g. echo "foo:1|c" | nc -u -w0 127.0.0.1 8125
  ```
	
  
#### References: 
https://github.com/etsy/statsd
