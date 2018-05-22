The instructions provided below specify the steps to install Kibana 6.2.4 on Linux on IBM Z for following distributions:

* RHEL (6.9, 7.3, 7.4, 7.5)
* SLES (11 SP4, 12 SP2, 12 SP3)
* Ubuntu (16.04, 18.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Dependencies:
   - Node.js 
   - Elasticsearch (6.2.4 or later). Refer [this](https://github.com/linux-on-ibm-z/docs/wiki/Building-Elasticsearch) for Elasticsearch 


## Building Kibana

#### 1. Use the following commands to obtain dependencies

* RHEL 6.9
  ```sh
  sudo yum install wget tar make flex zip unzip git vim gcc gcc-c++ libstdc++-* binutils-devel bzip2 which automake autoconf libtool zlib  pkgconfig zlib-devel curl bison glibc* python-setuptools python-setuptools-devel python-devel swig numpy libcurl-devel scipy make awk
  ```

* RHEL (7.3, 7.4, 7.5)
  ```sh
  sudo yum install wget tar
  ```

* SLES 11 SP4
  ```sh
  sudo zypper install awk wget tar
  ```

* SLES (12 SP2, 12 SP3)	
  ```sh
  sudo zypper install wget tar   
  ```

* Ubuntu (16.04, 18.04)
  ```sh
  sudo apt-get update
  sudo apt-get install wget tar   
  ```
  
#### 2. Build GCC 7.3.0 (RHEL 6.9 only)
```bash
cd /<source_root>/
wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-7.3.0/gcc-7.3.0.tar.gz
tar -xvzf gcc-7.3.0.tar.gz
cd gcc-7.3.0
./contrib/download_prerequisites
cd /<source_root>/
mkdir gccbuild
cd gccbuild/ 
../gcc-7.3.0/configure --prefix="/opt/gcc" --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap --disable-multilib
make && sudo make install
export PATH=/opt/gcc/bin:$PATH  
cd /opt/gcc/lib64
sudo cp /opt/gcc/lib64/libstdc++.so.6 /usr/lib64/libstdc++.so.6
```

#### 3. Install Node.js (RHEL 6.9 and SLES 11 SP4 only)

Download Node.js Version `6.6.0` from [here](https://nodejs.org/dist/v6.6.0/), follow the instruction to download Node.js and run the following commands.
```bash
cd /<source_root>/
wget https://nodejs.org/dist/v6.6.0/node-v6.6.0-linux-s390x.tar.gz 
tar xvf node-v6.6.0-linux-s390x.tar.gz
mv node-v6.6.0-linux-s390x nodejs
```

#### 4. Install Node.js (RHEL 7.3, 7.4, 7.5, Ubuntu 16.04, 18.04 and SLES 12 SP2, 12 SP3)

Download Node.js Version `6.12.2` from [here](https://nodejs.org/dist/v8.9.4/), follow the instruction to download Node.js and run the following commands.

```bash
cd /<source_root>/
wget https://nodejs.org/dist/v8.9.4/node-v8.9.4-linux-s390x.tar.gz
tar xvf node-v8.9.4-linux-s390x.tar.gz
mv node-v8.9.4-linux-s390x nodejs
```

#### 5. Get Kibana release package and extract
```bash
cd /<source_root>/
wget https://artifacts.elastic.co/downloads/kibana/kibana-6.2.4-linux-x86_64.tar.gz
tar xvf kibana-6.2.4-linux-x86_64.tar.gz
```

#### 6. Replace Node.js in the package with the installed IBM SDK for Node.js.
```bash
cd /<source_root>/kibana-6.2.4-linux-x86_64
mv node node_old         # rename the node
ln -s /<source_root>/nodejs node
```

This creates a new folder `node` that links to installed node.js.

#### 7. Start Kibana
Now Kibana is ready to execute, make sure an Elasticsearch instance is running, and update the Kibana configuration file `config/kibana.yml`  to set `elasticsearch.url` to the Elasticsearch host.
```bash
cd /<source_root>/kibana-6.2.4-linux-x86_64
bin/kibana     # start Kibana
```

Open your browser and go to http://localhost:5601 to make sure Kibana works.

## References
[Kibana](https://www.elastic.co/downloads/kibana)