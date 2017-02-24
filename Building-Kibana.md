<!---PACKAGE:Kibana--->
<!---DISTRO:RHEL 7.x:5.x--->
<!---DISTRO:SLES 12.x:5.x--->
<!---DISTRO:Ubuntu 16.x:5.x--->

[Kibana](https://www.elastic.co/downloads/kibana) is an open source([Apache Licensed](https://github.com/elastic/kibana/blob/master/LICENSE.md)) analytics and visualization platform designed to work with Elasticsearch. It can easily perform advanced data analysis and visualize the data in a variety of charts, tables, and maps by searching, viewing, and interacting with data stored in Elasticsearch indices.

The instructions provided below specify the steps to build Kibana (5.2.0) on Linux on the IBM z Systems for 
* RHEL (7.1,7.2,7.3)
* SLES (12, 12 SP1,12 SP2) 
* Ubuntu (16.04,16.10)

### Dependencies:
   - IBM SDK for Node.js 
   - [Elasticsearch](https://github.com/linux-on-ibm-z/docs/wiki/Building-Elasticsearch) (5.2 or later)
   - Java 


### Building Kibana

1. Use the following commands to obtain dependencies

    For RHEL (7.1,7.2,7.3)
	
	* With IBM JDK
	
		```shell
		sudo yum install -y wget tar java-1.8.0-ibm-devel java-1.8.0-ibm
		```
	* With Open JDK

		```shell
		sudo yum install -y wget tar java-1.8.0-openjdk.s390x  java-1.8.0-openjdk-devel.s390x
		```	
	
    For SLES 12

       * With IBM JDK

		```shell
		sudo zypper install -y wget tar java-1_7_1-ibm-devel java-1_7_1-ibm
		```
		
	* With Open JDK
    
		```shell
		sudo zypper install -y wget tar java-1_7_0-openjdk-demo java-1_7_0-openjdk-devel

		```

    For SLES (12 SP1,12 SP2)

       * With IBM JDK

		```shell
		sudo zypper install -y wget tar java-1_8_0-ibm java-1_8_0-ibm-devel
		```
		
	* With Open JDK
    
		```shell
		sudo zypper install -y wget tar java-1_8_0-openjdk java-1_8_0-openjdk-devel

		```

    For Ubuntu (16.04,16.10)

	* With Open JDK
		
		```shell
		sudo apt-get update
		sudo apt-get install -y wget tar openjdk-8-jdk
		```
		
	* With IBM JDK 

		```shell
		sudo apt-get update
		sudo apt-get install -y wget tar 
		```
 	 
	 Install IBM Java 8
	 Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link			

2. If IBM SDK for Node.js is already installed, go to step 4; otherwise go to http://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/nodejs/, and `Download Version 6.9.1`, follow the instruction to download IBM SDK for Node.js 64-bit version and move to Linux system.

3. On Linux, install `Node.js`

        $ chmod +x ibm-6.9.1.0-node-v6.9.1-linux-s390x.bin
        $ ./ibm-6.9.1.0-node-v6.9.1-linux-s390x.bin

     Follow screen instruction to install `Node.js` to a folder (for example, `IBM_NODE_HOME`).

4. Get Kibana release package and extract

        $ wget https://artifacts.elastic.co/downloads/kibana/kibana-5.2.0-linux-x86_64.tar.gz
        $ tar xvf kibana-5.2.0-linux-x86_64.tar.gz
  
5. Replace `Node.js` in the package with the installed IBM SDK for Node.js.

        $ cd kibana-5.2.0-linux-x86_64
        $ mv node node_old         # rename the node
        $ ln -s <IBM_NODE_HOME>/ibm/node  node

   This creates a new folder `node` that links to installed IBM `Node.js`


5. Now Kibana is ready to execute, make sure an Elasticsearch instance is running, and update the Kibana configuration file `config/kibana.yml`  to set `elasticsearch.url` to the Elasticsearch host.

        $ bin/kibana     # start Kibana
    Open your browser and go to http://yourhost.com:5601 to make sure Kibana works.


# References
  * [Kibana](https://www.elastic.co/downloads/kibana)
