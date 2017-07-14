# Building cAdvisor

Below versions of cAdvisor are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 and 16.10 have `0.20.5`

The instructions provided below specify the steps to build cAdvisor version 0.26.1 on IBM z Systems for following distributions:
* RHEL (7.1, 7.2, 7.3)
* SLES (12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10, 17.04)

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._     
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._
* _It is recommended to use cadvisor >= 0.23.9 on Kernel version >= 4.4 for SLES & Ubuntu, Kernel version >= 3.10.0-366 for RHEL in order to avoid inconsistent fs usage data from device thin pool.  Click [here](https://github.com/google/cadvisor/issues/1409) for details._


### Building and Installing cAdvisor

1. Install following dependency

  * RHEL (7.1, 7.2, 7.3) 
    ```
    sudo yum install -y git libseccomp-devel wget tar
    ```

  *	SLES (12, 12 SP1, 12 SP2)
    ```
    sudo zypper install -y git libseccomp-devel wget tar
    ```
 
  * Install Go 1.8.3 for RHEL and SLES:
    ```
    cd /<source_root>/
    wget https://storage.googleapis.com/golang/go1.8.3.linux-s390x.tar.gz
    sudo tar -xzf go1.8.3.linux-s390x.tar.gz
    export PATH=$PATH:/<source_root>/go/bin
	export GOROOT=/<source_root>/go/
    export CC=gcc
    ```    
    
  * Ubuntu (16.04, 16.10, 17.04)
    ```
    sudo apt-get update
    sudo apt-get install -y git golang libseccomp-dev
    ```
	
2. Export go path
 
    ```
    export GOPATH=/<source_root>/ 
    export PATH=$PATH:$GOPATH/bin
    ```
3. Install godep tool 
    ```
    cd /<source_root>/
    go get github.com/tools/godep
    ```

4. Create directory 
    ```
    mkdir -p $GOPATH/src/github.com/google
    ```

5. Change the work directory
    ```
    cd $GOPATH/src/github.com/google
    ```

6. Checkout the code from repository
    ```
    git clone https://github.com/google/cadvisor.git
    cd cadvisor
    git checkout v0.26.1
    ```

7. Change the work directory
    ```  
    cd $GOPATH/src/github.com/google/cadvisor
    ```
8. Modify `$GOPATH/src/github.com/google/cadvisor/vendor/github.com/klauspost/crc32/crc32.go` to add the following code to end of the file
 
    ```diff
    @@ -180,3 +180,21 @@
     // ChecksumIEEE returns the CRC-32 checksum of data
     // using the IEEE polynomial.
     func ChecksumIEEE(data []byte) uint32 { return updateIEEE(0, data) }
    +func updateCastagnoli(crc uint32, p []byte) uint32 {
    +               // only use slicing-by-8 when input is >= 16 Bytes
    +               if len(p) >= 16 {
    +                               return updateSlicingBy8(crc, castagnoliTable8, p)
    +               }
    +               return update(crc, castagnoliTable, p)
    +}
    +
    +func updateIEEE(crc uint32, p []byte) uint32 {
    +               // only use slicing-by-8 when input is >= 16 Bytes
    +               if len(p) >= 16 {
    +                               iEEETable8Once.Do(func() {
    +                                               iEEETable8 = makeTable8(IEEE)
    +                               })
    +                               return updateSlicingBy8(crc, iEEETable8, p)
    +               }
    +               return update(crc, IEEETable, p)
    +}
    ```
	
	_**Note:**_ 
    cAdvisor uses 'klauspost/crc32' over standard crc32 library of golang which is optimized for x64 platform. We add the above code to align it with Go standard library hash/crc32.
	
9. Build cAdvisor
    ```
    godep go build .
    ```

10. (Optional) Run unit tests  

    ```
    cd $GOPATH/src/github.com/google/cadvisor 
    go test -short `go list ./... | grep -v Microsoft`

    ```

    _**Notes:**_  
     * Microsoft related tests will be skipped.  
     * Ignore `TestTopology` failure as it is known issue on system Z.    
     


11. Run cAdvisor
    ```
    sudo ./cadvisor
    ```
	
12. Access cAdvisor web user interface from browser
    ```
    http://<host-ip>:<http-port>/
    ```

_**Note:**_ 
  Default port number for cAdvisor is `8080`

	
#### References:
* https://github.com/google/cadvisor

