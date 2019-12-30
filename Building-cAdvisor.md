# Building cAdvisor

Below versions of cAdvisor are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 has `0.20.5`
*    Ubuntu (18.04, 19.10) has `0.27.1`

The instructions provided below specify the steps to build cAdvisor version 0.34.0 on Linux on IBM Z for the following distributions:
* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._     
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _It is recommended to use cadvisor >= 0.23.9 on Kernel version >= 4.4 for SLES & Ubuntu, Kernel version >= 3.10.0-366 for RHEL in order to avoid inconsistent fs usage data from device thin pool.  Click [here](https://github.com/google/cadvisor/issues/1409) for details._

### Step 1: Build using script

If you want to build cAdvisor using manual steps, go to STEP 2.

Use the following commands to build cAdvisor using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/cAdvisor). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/cAdvisor/0.34.0/build_cadvisor.sh

# Build cAdvisor
bash build_cadvisor.sh   [Provide -t option for executing build with tests]
```	
	
If the build completes successfully, go to STEP 9. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.
	 
### Step 2: Install the dependencies

	export SOURCE_ROOT=/<source_root>/
	
  * RHEL (7.5, 7.6, 7.7) 
    ```sh
    sudo yum install -y curl git libseccomp-devel golang gcc
    ```
    
  * RHEL (8.0) 
    ```sh
    sudo yum install -y curl git golang libseccomp.s390x 
    ```

  * SLES (12 SP4, 15 SP1)
    ```sh
    sudo zypper install -y curl git libseccomp-devel wget tar gcc
    ```
	* Install Go 1.10.5
	  ```sh
	  cd $SOURCE_ROOT
	  wget https://dl.google.com/go/go1.10.5.linux-s390x.tar.gz
	  sudo tar -C /usr/local -xzf go1.10.5.linux-s390x.tar.gz
	  export PATH=$PATH:/usr/local/go/bin
	  sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
	  ```
	  _**Note:**_ Make sure to set `GOROOT` environment variable to point to GO Installation directory. 
    
  * Ubuntu (16.04, 18.04)
    ```sh
    sudo apt-get update
    sudo apt-get install -y curl git golang-1.10 libseccomp-dev
    export PATH=/usr/lib/go-1.10/bin/:$PATH
    ```
  * Ubuntu (19.10)
    ```sh
    sudo apt-get update
    sudo apt-get install -y curl git golang-1.12 libseccomp-dev
    export PATH=/usr/lib/go-1.12/bin/:$PATH
    ```

### Step 3: Export GO path
```sh
export GOPATH=$SOURCE_ROOT
export PATH=$PATH:$GOPATH/bin
```

### Step 4: Install godep tool 
```sh
cd $SOURCE_ROOT
go get github.com/tools/godep
```

### Step 5: Checkout the source code from github
```sh
mkdir -p $GOPATH/src/github.com/google
cd $GOPATH/src/github.com/google
git clone https://github.com/google/cadvisor.git
cd cadvisor
git checkout v0.34.0
```

### Step 6: Add below code at the end of the file
* Append changes to the file `$GOPATH/src/github.com/google/cadvisor/vendor/github.com/klauspost/crc32/crc32.go`
  ```
  func updateCastagnoli(crc uint32, p []byte) uint32 {
          // only use slicing-by-8 when input is >= 16 Bytes
          if len(p) >= 16 {
                  return updateSlicingBy8(crc, castagnoliTable8, p)
          }
          return update(crc, castagnoliTable, p)
  }
  
  func updateIEEE(crc uint32, p []byte) uint32 {
          // only use slicing-by-8 when input is >= 16 Bytes
          if len(p) >= 16 {
                  iEEETable8Once.Do(func() {
                          iEEETable8 = makeTable8(IEEE)
                  })
                  return updateSlicingBy8(crc, iEEETable8, p)
          }
          return update(crc, IEEETable, p)
  }
  ```
  _**Note:**_ 
  cAdvisor uses 'klauspost/crc32' over standard crc32 library of golang which is optimized for x64 platform. We add the above code to align it with Go standard library hash/crc32.
	
### Step 7: Build cAdvisor
```sh
cd $GOPATH/src/github.com/google/cadvisor
godep go build .
sudo cp ${GOPATH}/src/github.com/google/cadvisor/cadvisor /usr/bin/
```

### Step 8: Run unit tests (Optional)  
```sh
cd $GOPATH/src/github.com/google/cadvisor 
go test -short `go list ./... | grep -v Microsoft`
```
_**Notes:**_  
* Microsoft related tests will be skipped.  
* Ignore `TestTopology` failure as it is known issue on system Z. 
* The test case `github.com/google/cadvisor/container/common` is failing ( For RHEL 8 only)  due to wrong variable type set in testcase, Its fixed in master [here](https://github.com/google/cadvisor/blob/fd4e2a03856e946db9c862943c0001f6fc3dcbe3/container/common/container_hints_test.go#L30).    
     
### Step 9: Run cAdvisor
```sh
sudo cadvisor
```
	
### Step 10: Access cAdvisor web user interface from browser
```sh
http://<host-ip>:<http-port>/
```
  _**Note:**_ 
  Default port number for cAdvisor is `8080`

#### References:
* https://github.com/google/cadvisor
