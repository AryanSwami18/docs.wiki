<!---PACKAGE:Docker Distribution--->
<!---DISTRO:SLES 12:2.6--->
<!---DISTRO:RHEL 7.1:2.6--->
<!---DISTRO:Ubuntu 16.x:2.6--->

# Building Docker Distribution
Below versions of Docker Distribution are available in respective distributions at the time of this recipe creation:

*    Ubuntu 16.04 has `2.3.0`
*    Ubuntu 16.10 has `2.4.1`

The instructions provided below specify the steps to build Docker Distribution version v2.6.0 on IBM z Systems for following distributions:
* RHEL (7.1, 7.2, 7.3)
* SLES (12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10)

_**General Notes:**_  
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### Step 1: Building and Installing Docker Distribution

#### 1.1) Install dependencies

*	SLES (12, 12 SP1, 12 SP2)
     
       ```bash
            sudo zypper install -y git-core make wget tar gcc
       ```

*	RHEL (7.1, 7.2, 7.3)
        
       ```bash
            sudo yum install -y git make wget tar gcc
       ```

*	Ubuntu (16.04, 16.10)

       ```bash
            sudo apt-get install -y git make golang
       ```   

*	For RHEL (7.1, 7.2, 7.3) and  SLES(12, 12 SP1, 12 SP2): To install Go, please refer to the [Go](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7) recipe.

#### 1.2) Get the source (checkout v2.6.0 release)
*	Create a distribution directory and clone the source code there.
			
			mkdir -p /<source_root>/src/github.com/docker
			cd /<source_root>/src/github.com/docker
			git clone https://github.com/docker/distribution.git
			cd /<source_root>/src/github.com/docker/distribution
			git checkout v2.6.0
            
#### 1.3) Set environment variable
*	Set DISTRIBUTION_DIR environment variable. 

			export DISTRIBUTION_DIR=/<source_root>/src/github.com/docker/distribution

*	Set GOPATH environment variable.

			export GOPATH=/<source_root>/
            
#### 1.4)  Build the Binaries
*	Run the below command to build the distribution binaries.

			make PREFIX=/<source_root>/ clean binaries
            
### Step 2: Testing

*	Issue below command for running testcases.

            make PREFIX=/<source_root>/ test
            
### Step 3: Start the registry 

Docker registry fetches the configuration from cmd/registry/config.yml. 
The filesystem location at which docker registry stores the images is by default set as ```/var/lib/registry``` in config.yml.
*	Copy the config-dev.yml file to config.yml

			cp $DISTRIBUTION_DIR/cmd/registry/config-dev.yml $DISTRIBUTION_DIR/cmd/registry/config.yml

* 	Create directory to store images (if it does not exist)

			sudo mkdir -p /var/lib/registry
			sudo chown <user> /var/lib/registry
			
*	Use the below command to start docker registry

			/<source_root>/bin/registry serve $DISTRIBUTION_DIR/cmd/registry/config.yml



##### References:
https://github.com/docker/distribution
