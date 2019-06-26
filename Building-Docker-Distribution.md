# Building Docker Distribution
Below versions of Docker Distribution are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 has `2.3.0`
*    Ubuntu 18.04 has `2.6.2`
*    Ubuntu 19.04 has `2.6.2`
*    Rhel (7.4, 7.5, 7.6) has `2.6.2`

The instructions provided below specify the steps to build Docker Distribution version v2.7.1 on Linux on IBM Z for following distributions:
* RHEL (7.4, 7.5, 7.6, 8.0)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Building and Installing Docker Distribution

#### 1.1) Install dependencies

*	RHEL (7.4, 7.5, 7.6, 8.0)
     
       ```bash
            sudo yum install -y git make wget tar gcc
       ```

*	SLES (12 SP4, 15)
     
       ```bash
            sudo zypper install -y git-core make wget tar gcc
       ```

*	Ubuntu (16.04, 18.04)

       ```bash
            sudo apt-get install -y git make
       ```   

*	Ubuntu (19.04)

       ```bash
            sudo apt-get install -y git make gcc
       ```
	   
*   Install Go

    Follow the [Go Recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) to install Golang.
#### 1.2) Get the source (checkout v2.7.1 release)
*	Create a distribution directory and clone the source code there.
       ```bash
            export SOURCE_ROOT=/<source_root>/
            cd $SOURCE_ROOT
            mkdir -p $SOURCE_ROOT/src/github.com/docker
            cd $SOURCE_ROOT/src/github.com/docker
            git clone https://github.com/docker/distribution.git
            cd $SOURCE_ROOT/src/github.com/docker/distribution
            git checkout v2.7.1
       ```
            
#### 1.3) Set environment variable
*	Set DISTRIBUTION_DIR environment variable. 
       ```bash
            export DISTRIBUTION_DIR=$SOURCE_ROOT/src/github.com/docker/distribution
       ```

*	Set GOPATH environment variable.
       ```bash
            export GOPATH=$SOURCE_ROOT
       ```
            
#### 1.4)  Build the Binaries
*	Run the below command to build the distribution binaries.
       ```bash
			make clean binaries
       ```            
### Step 2: Testing

*	Issue below command for running testcases.

			make test
            
### Step 3: Start the registry 

Docker registry fetches the configuration from cmd/registry/config.yml. 
The filesystem location at which docker registry stores the images is by default set as ```/var/lib/registry``` in config.yml.
*	Copy the config-dev.yml file to config.yml

			cp $DISTRIBUTION_DIR/cmd/registry/config-dev.yml $DISTRIBUTION_DIR/cmd/registry/config.yml

* 	Create directory to store images (if it does not exist)

			sudo mkdir -p /var/lib/registry
			sudo chown <user> /var/lib/registry
			
*	Use the below command to start docker registry

			$DISTRIBUTION_DIR/bin/registry serve $DISTRIBUTION_DIR/cmd/registry/config.yml

##### References:
https://github.com/docker/distribution
