# Building Statsd

The instructions provided below specify the steps to build Statsd version 0.9.0 on Linux on IBM Z for the following distributions:

* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* Ubuntu (18.04, 20.04, 21.04, 21.10)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Build using script

If you want to build Statsd using manual steps, go to STEP 2.

Use the following commands to build Statsd using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Statsd). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Statsd/0.9.0/build_statsd.sh

# Build Statsd
bash build_statsd.sh    [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### Step 2: Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
  
* RHEL (7.8, 7.9)
  ```bash
   sudo yum install -y git wget tar unzip hostname make gcc-c++
  ```
  
* RHEL (8.2, 8.4, 8.5)
  ```bash
   sudo yum install -y git wget tar unzip hostname make gcc-c++ xz gzip python2 nmap procps
  ```
  
* Ubuntu (18.04, 20.04, 21.04, 21.10)
  ```bash
   sudo apt-get update
   sudo apt-get install -y git wget tar unzip hostname python g++ make
  ```
  
* Install GCC  (For RHEL 7.8 and 7.9)
  ```bash
  sudo yum install -y wget tar make flex gcc gcc-c++ binutils-devel bzip2
  cd $SOURCE_ROOT
  wget https://ftp.gnu.org/gnu/gcc/gcc-5.4.0/gcc-5.4.0.tar.gz
  tar -xf gcc-5.4.0.tar.gz && cd gcc-5.4.0/
  ./contrib/download_prerequisites && cd ..
  mkdir gccbuild && cd gccbuild
  ../gcc-5.4.0/configure --prefix=/opt/gcc-5.4.0 --enable-checking=release --enable-languages=c,c++ --disable-multilib
  make && sudo make install
  export PATH=/opt/gcc-5.4.0/bin:$PATH
  export LD_LIBRARY_PATH=/opt/gcc-5.4.0/lib64/
  gcc --version
  ```

* Install Nodejs  
  ```bash
  cd $SOURCE_ROOT
  wget https://nodejs.org/dist/v12.18.3/node-v12.18.3-linux-s390x.tar.xz
  chmod ugo+r node-v12.18.3-linux-s390x.tar.xz
  sudo tar -C /usr/local -xf node-v12.18.3-linux-s390x.tar.xz
  export PATH=$PATH:/usr/local/node-v12.18.3-linux-s390x/bin
  node -v
  ```
  
#### Step 3: Install Statsd 

* Download Statsd source code
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/etsy/statsd.git
  cd statsd
  git checkout v0.9.0
  ```

* Install required npm dependencies
  ```bash
  sudo alternatives --set python /usr/bin/python2 (For RHEL 8.2, RHEL 8.4 and RHEL 8.5 only)
  npm install
  ```		
_**Note:**_ User can run `npm audit fix` command to automatically install compatible updates to vulnerable dependencies.

#### Step 4: Testing (Optional)

* Run test cases
  ```bash
  cd $SOURCE_ROOT/statsd/
  ./run_tests.js
  ```

#### Step 5: Run Statsd daemon
  ```bash
     cd $SOURCE_ROOT/statsd
     node stats.js /path/to/config
  ```
  
#### Step 6: Usage
  ```bash
     The basic line protocol expects metrics to be sent in the format:
     <metricname>:<value>|<type>
     e.g. echo "foo:1|c" | nc -u -w2 127.0.0.1 8125
  ```
	
  
#### References: 
* https://github.com/etsy/statsd
