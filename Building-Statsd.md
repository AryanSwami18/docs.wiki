# Building Statsd

The instructions provided below specify the steps to build Statsd version 0.8.0 on Linux on IBM Z for the following distributions:

* RHEL (7.1, 7.2, 7.3, 7.4)
* SLES (12, 12 SP1, 12 SP2 , 12 SP3)
* Ubuntu (16.04, 17.10, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

* RHEL (7.1, 7.2, 7.3, 7.4)

        sudo yum install -y git wget unzip hostname java-1.8.0-openjdk-devel.s390x make gcc-c++

* SLES 12 

        sudo zypper install -y git wget unzip java-1_7_0-openjdk-devel make gcc-c++
		
* SLES (12 SP1, 12 SP2, 12 SP3) 

        sudo zypper install -y git wget unzip java-1_8_0-openjdk-devel make gcc-c++

* Ubuntu (16.04, 17.10, 18.04)

        sudo apt-get install -y git wget unzip hostname  openjdk-8-jdk python g++ make

* Install Nodejs 
   ```bash
   cd /<source_root>/
   wget http://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/nodejs/6.12.2.0/linux/s390x/ibm-6.12.2.0-node-v6.12.2-linux-s390x.bin
   chmod +x ibm-6.12.2.0-node-v6.12.2-linux-s390x.bin
   ./ibm-6.12.2.0-node-v6.12.2-linux-s390x.bin
   export PATH=$PATH:/<source_root>/ibm/node/bin
   ```

#### Step 2: Build and install Statsd

 * Download Statsd source code

        cd /<source_root>/
        git clone https://github.com/etsy/statsd.git
        cd statsd
        git checkout v0.8.0


* Build Statsd

        npm install
        

#### Step 3: Testing (Optional)

* Run test cases
```
 cd /<source_root>/statsd/
./run_tests.sh
```

#### Step 4: Run Statsd daemon

```
 cd /<source_root>/statsd
 node stats.js /path/to/config
```


#### References: 
https://github.com/etsy/statsd

