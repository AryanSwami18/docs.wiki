The instructions provided below specify the steps to install [Kibana](https://www.elastic.co/products/kibana) 7.0.1 on Linux on IBM Z for following distributions:

* RHEL (7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Dependencies:
   - Node.js
   - Elasticsearch (7.0.1 or later). Refer [this](https://github.com/linux-on-ibm-z/docs/wiki/Building-Elasticsearch) for Elasticsearch

#### 1. Build using script

If you want to build Kibana using manual steps, go to STEP 2.

Use the following commands to build Kibana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Kibana). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/7.0.1/build_kibana.sh

# Build Kibana
bash build_kibana.sh   

```

If the build completes successfully, go to STEP 7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.


#### 2. Use the following commands to obtain dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```  

* RHEL (7.4, 7.5, 7.6)
  ```sh
  sudo yum install wget tar make flex gcc gcc-c++ binutils-devel bzip2
  ```
  * Build GCC 8.3.0
     ```bash     
     cd $SOURCE_ROOT
     wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-8.3.0/gcc-8.3.0.tar.gz
	 tar -xvzf gcc-8.3.0.tar.gz
	 cd gcc-8.3.0/
	 ./contrib/download_prerequisites
	 cd "${CURDIR}"
	 mkdir -p gcc_build
	 cd gcc_build/
	 ../gcc-8.3.0/configure --prefix="/opt/gcc" --enable-checking=release --enable-languages=c,c++ --disable-multilib
	 make
	 sudo make install
	 export PATH=/opt/gcc/bin:$PATH
	 export LD_LIBRARY_PATH='/opt/gcc/lib64'
	 sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
     export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/8.3.0/include
     export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/8.3.0/include
     sudo ln -sf /opt/gcc/lib64/libstdc++.so.6 /lib64/libstdc++.so.6
     gcc --version
     ```

* SLES (12 SP4, 15)
  ```sh
  sudo zypper install wget tar   
  ```

* Ubuntu (16.04, 18.04)
  ```sh
  sudo apt-get update
  sudo apt-get install wget tar   
  ```

#### 3. Install Node.js

Download Node.js Version `10.15.2` from [here](https://nodejs.org/dist/v10.15.2/), follow the instruction to download Node.js and run the following commands.

```bash
cd $SOURCE_ROOT
wget https://nodejs.org/dist/v10.15.2/node-v10.15.2-linux-s390x.tar.gz
tar xvf node-v10.15.2-linux-s390x.tar.gz
mv node-v10.15.2-linux-s390x nodejs
```

#### 4. Get Kibana release package and extract
```bash
cd $SOURCE_ROOT
wget https://artifacts.elastic.co/downloads/kibana/kibana-7.0.1-linux-x86_64.tar.gz
tar xvf kibana-7.0.1-linux-x86_64.tar.gz
```

#### 5. Replace Node.js in the package with the installed Node.js.
```bash
cd $SOURCE_ROOT/kibana-7.0.1-linux-x86_64
mv node node_old         # rename the node
ln -s $SOURCE_ROOT/nodejs node
```

This creates a new folder `node` that links to installed node.js.

#### 6. Add kibana to /usr/bin
```
sudo ln -sf $SOURCE_ROOT/kibana-7.0.1-linux-x86_64/bin/kibana /usr/bin/
```

#### 7. Start Kibana
Now Kibana is ready to execute, make sure an Elasticsearch instance is running, and update the Kibana configuration file `config/kibana.yml`  to set `elasticsearch.url` to the Elasticsearch host.
```bash
kibana
```

Open your browser and go to http://localhost:5601 to make sure Kibana works.

## References
[Kibana](https://www.elastic.co/downloads/kibana)
