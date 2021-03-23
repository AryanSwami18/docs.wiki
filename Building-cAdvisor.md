# Building cAdvisor

Below versions of cAdvisor are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu (18.04, 20.04) has `0.27.1`

The instructions provided below specify the steps to build cAdvisor version 0.37.0 on Linux on IBM Z for the following distributions:
* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
* SLES (12 SP5, 15 SP2)
* Ubuntu (18.04, 20.04, 20.10)

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._     
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _It is recommended to use cadvisor >= 0.23.9 on Kernel version >= 4.4 for SLES & Ubuntu, Kernel version >= 3.10.0-366 for RHEL in order to avoid inconsistent fs usage data from device thin pool.  Click [here](https://github.com/google/cadvisor/issues/1409) for details._

### Step 1: Build using script

If you want to build cAdvisor using manual steps, go to STEP 2.

Use the following commands to build cAdvisor using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/cAdvisor). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/cAdvisor/0.37.0/build_cadvisor.sh

# Build cAdvisor
bash build_cadvisor.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 8. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.
	 
### Step 2: Install the dependencies

	export SOURCE_ROOT=/<source_root>/
	
  * RHEL (7.8, 7.9) 
    ```sh
    sudo yum install -y wget curl git gcc patch make
    ```
    
  * RHEL (8.1, 8.2, 8.3) 
    ```sh
    sudo yum install -y curl git patch make
    ```

  * SLES (12 SP5, 15 SP2)
    ```sh
    sudo zypper install -y curl git wget tar gcc patch make
    ```
    
  * Ubuntu (18.04, 20.04, 20.10)
    ```sh
    sudo apt-get update
    sudo apt-get install -y wget curl git patch make
    
    ```

  * Install Go v1.16.x 
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)

### Step 3: Export GO path
```sh
export GOPATH=$SOURCE_ROOT
export PATH=$PATH:$GOPATH/bin
```

### Step 4: Checkout the source code from github
```sh
mkdir -p $GOPATH/src/github.com/google
cd $GOPATH/src/github.com/google
git clone https://github.com/google/cadvisor.git
cd "${GOPATH}/src/github.com/google/cadvisor/
git checkout v0.37.0
```

### Step 5: Apply patches
  ```
  cd "${GOPATH}/src/github.com/google/cadvisor/cmd"
  export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/cAdvisor/0.37.0/patch"
  curl -o "go_mod.patch" $PATCH_URL/go_mod.patch
  curl -o "go_sum.patch" $PATCH_URL/go_sum.patch
  patch --ignore-whitespace go.mod < go_mod.patch
  patch --ignore-whitespace go.sum < go_sum.patch
  ```
	
### Step 6: Build cAdvisor
```sh
cd "${GOPATH}/src/github.com/google/cadvisor/"
sed -i "s|-short -race|-short|" Makefile
make build
sudo cp ${GOPATH}/src/github.com/google/cadvisor/cadvisor /usr/bin/
```
  _**Note:**_ 
To remove race flag in make file used sed command 

### Step 7: Run unit tests (Optional)  
```sh
make test
```
     
### Step 8: Run cAdvisor
```sh
sudo cadvisor
```
	
### Step 9: Access cAdvisor web user interface from browser
```sh
http://<host-ip>:<http-port>/
```
  _**Note:**_ 
  Default port number for cAdvisor is `8080`

#### References:
* https://github.com/google/cadvisor
