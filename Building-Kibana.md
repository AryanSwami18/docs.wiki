The instructions provided below specify the steps to install Kibana 6.4.2 on Linux on IBM Z for following distributions:

* RHEL (7.3, 7.4, 7.5)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Dependencies:
   - Node.js 
   - Elasticsearch (6.4.2 or later). Refer [this](https://github.com/linux-on-ibm-z/docs/wiki/Building-Elasticsearch) for Elasticsearch 

#### 1. Build using script

If you want to build Kibana using manual steps, go to STEP 2.

Use the following commands to build Kibana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Kibana). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/build_kibana.sh

# Build Kibana
bash build_kibana.sh   [Provide -t option for executing build with tests]

```	
	
If the build completes successfully, go to STEP 7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.


#### 2. Use the following commands to obtain dependencies

* RHEL (7.3, 7.4, 7.5)
  ```sh
  sudo yum install wget tar
  ```

* SLES (12 SP3, 15)	
  ```sh
  sudo zypper install wget tar   
  ```

* Ubuntu (16.04, 18.04)
  ```sh
  sudo apt-get update
  sudo apt-get install wget tar   
  ```

#### 3. Install Node.js 

Download Node.js Version `8.11.4` from [here](https://nodejs.org/dist/v8.11.4/), follow the instruction to download Node.js and run the following commands.

```bash
cd /<source_root>/
wget https://nodejs.org/dist/v8.11.4/node-v8.11.4-linux-s390x.tar.gz
tar xvf node-v8.11.4-linux-s390x.tar.gz
mv node-v8.11.4-linux-s390x nodejs
```

#### 4. Get Kibana release package and extract
```bash
cd /<source_root>/
wget https://artifacts.elastic.co/downloads/kibana/kibana-6.4.2-linux-x86_64.tar.gz
tar xvf kibana-6.4.2-linux-x86_64.tar.gz
```

#### 5. Replace Node.js in the package with the installed Node.js.
```bash
cd /<source_root>/kibana-6.4.2-linux-x86_64
mv node node_old         # rename the node
ln -s /<source_root>/nodejs node
```

This creates a new folder `node` that links to installed node.js.

#### 6. Add kibana to /usr/bin
```
sudo ln -sf <source_root>/kibana-6.4.2-linux-x86_64/bin/kibana /usr/bin/
```

#### 7. Start Kibana
Now Kibana is ready to execute, make sure an Elasticsearch instance is running, and update the Kibana configuration file `config/kibana.yml`  to set `elasticsearch.url` to the Elasticsearch host.
```bash
kibana  & (Run in background)
```

Open your browser and go to http://localhost:5601 to make sure Kibana works.

## References
[Kibana](https://www.elastic.co/downloads/kibana)