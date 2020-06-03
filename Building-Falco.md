# Building Falco

The DRAFT instructions provided below specify the steps to build Falco version 0.22.1 on Linux on IBM Z for following distributions:

*    Ubuntu (16.04, 18.04, 20.04)
*    RHEL (7.6, 7.7, 7.8, 8.1)

_**General Notes:**_
* _When following the steps below please use standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Build using script

If you want to build Falco using manual steps, go to step 2.

Use the following commands to build Falco using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Falco). Please make sure you have wget installed.
    
```
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Falco/0.22.1/build_falco.sh

# Run bash build_falco.sh -h to see all available options
bash build_falco.sh   
```	
In case of error, check logs for more details or go to Step 2 to follow manual build steps.

## Step 2: Install dependencies
  ```
  export SOURCE_ROOT=/<source_root>/
  ```

  * Ubuntu (16.04)
    ```sh
    sudo apt-get update
    
    sudo apt-get install -y git cmake autoconf automake build-essential curl wget rpm pkg-config patch sudo kmod libssl-dev \
         libyaml-dev libncurses-dev libc-ares-dev libcurl4-openssl-dev libelf-dev elfutils libtool linux-headers-$(uname -r)
    ```
    
  * Ubuntu (18.04, 20.04)
    ``` sh
    sudo apt-get update
    
    sudo apt get install -y git cmake autoconf automake build-essential curl wget rpm pkg-config patch sudo kmod libssl-dev \
        libyaml-dev libncurses-dev libc-ares-dev libprotobuf-dev protobuf-compiler libjq-dev libyaml-cpp-dev libgrpc++-dev \
        protobuf-compiler-grpc libcurl4-openssl-dev libelf-dev linux-headers-$(uname -r)
    ```

  * RHEL (7.6, 7.7, 7.8)
    ```sh
    sudo yum install -y gcc gcc-c++ git make autoconf automake pkg-config patch curl wget rpm-build libcurl-devel \
        zlib-devel libyaml-devel c-ares-devel ncurses-devel libtool glibc-static libstdc++-static elfutils-libelf-devel kernel-devel-$(uname -r)
    ```
    
  * RHEL (8.1)
    ```sh
    sudo yum install -y gcc gcc-c++ git cmake make autoconf automake pkg-config patch curl wget rpm-build libcurl-devel \
        zlib-devel libyaml-devel c-ares-devel ncurses-devel libtool glibc-static libstdc++-static elfutils-libelf-devel kernel-devel-$(uname -r)
    ```

  * Install cmake v3.7.2 (Only for RHEL 7.x)
    ```sh
    cd $SOURCE_ROOT
    wget https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz
    tar xzf cmake-3.7.2.tar.gz
    cd cmake-3.7.2
    ./configure --prefix=/usr/
    ./bootstrap --system-curl --parallel=16
    make -j16
    sudo make install
    export PATH=/usr/local/bin:$PATH
    cmake --version
    ```
    
## Step 3: Download, configure and build Falco

#### 3.1)  Download Falco
     
     cd $SOURCE_ROOT
     git clone https://github.com/falcosecurity/falco.git
     cd falco
     git checkout 0.22.1
     

#### 3.2) Download and apply the required patches
      
      curl -SLO https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Falco/0.22.1/patch/lauxlib.h.patch
      curl -SLO https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Falco/0.22.1/patch/falco.patch
      git apply falco.patch
      
        
#### 3.3) Build Falco
      
      mkdir -p $SOURCE_ROOT/falco/build/release 
      cd $SOURCE_ROOT/falco/build/release
      cmake ../../                                                    # ( Ubuntu 16.04 and RHEL)
      cmake -DUSE_BUNDLED_OPENSSL=On -DUSE_BUNDLED_DEPS=On ../../     # ( ubuntu 18.04 and Ubuntu 20.04)
      make
      make package # in case, deb and rpm pkg are required
      sudo make install
      

#### 3.4) Insert kernel module
    
* Unload any existing module using
    ```sh
    sudo rmmod falco_probe
    ```

* Insert locally built version
    ```sh
    cd $SOURCE_ROOT/falco/build/release 
    sudo insmod driver/falco-probe.ko
    ```

## Step 4: Testing (optional)
    
    cd $SOURCE_ROOT/falco/build/release 
    make tests
    

## Step 5: Validate falco installation (optional)

* Start falco process
    
    ```sh
    sudo falco
    ```
    _**Note:** Run `sudo falco --help` to see available options to run falco. By default, falco logs events to standard error._

* Execute the event_generator program
    
    ```sh
    cd $SOURCE_ROOT/falco/docker/event-generator
    g++ --std=c++0x event_generator.cpp -o event_generator
    sudo ./event_generator -o -a write_binary_dir
    ```
    _**Note:** Use `./event_generator --help` to see all available options._
    
* Output similar to following will be seen
   ```
   Wed May  6 08:44:39 2020: Falco initialized with configuration file /home/ecos/falco/falco.yaml
   Wed May  6 08:44:39 2020: Loading rules from file /etc/falco/falco_rules.yaml:
   Wed May  6 08:44:39 2020: Loading rules from file /etc/falco/falco_rules.local.yaml:
   Wed May  6 08:44:39 2020: Loading rules from file /etc/falco/k8s_audit_rules.yaml:
   Wed May  6 08:44:39 2020: Starting internal webserver, listening on port 8765
   08:45:51.996037636: Error File below a known binary directory opened for writing (user=root command=event_generator -o -a  write_binary_dir file=/bin/created-by-event-generator-sh parent=sudo pcmdline=sudo ./event_generator -o -a write_binary_dir gparent=bash    container_id=host image=<NA>)
   ```

## Reference:
https://falco.org/docs/ - Official falco documentation

https://falco.org/docs/event-sources/sample-events/ - Further information on using event_generator
