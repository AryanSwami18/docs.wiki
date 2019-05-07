# Building Heketi

Below versions of Heketi are available in respective distributions at the time of creation of these build instructions:

The instructions provided below specify the steps to build [Heketi](https://github.com/heketi/heketi) version 8.0.0 on Linux on IBM Z for following distributions:

*   RHEL (7.4, 7.5, 7.6)
*   SLES (12 SP4, 15)
*   Ubuntu (16.04, 18.04, 19.04)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


1. Build using script

   If you want to build Heketi using manual steps, go to STEP 2.

   Use the following commands to build Heketi using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Heketi). Please make sure you have wget installed.
    
   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Heketi/build_heketi.sh

   # Build Heketi
   bash build_heketi.sh   [Provide -t option for executing build with tests]
   ```	
	
If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.


2. Install the build dependencies

    * RHEL (7.4, 7.5, 7.6)
    ```shell
        sudo yum install git wget gcc make tar which mercurial
    ```  

    * SLES 12 SP4
    ```shell
        sudo zypper install git wget gcc make tar which python python-setuptools python-devel
        sudo easy_install pip
        sudo pip install mercurial	
    ```  
	
    * SLES 15
    ```shell
        sudo zypper install git wget gcc make tar which python mercurial
    ``` 

    * Ubuntu (16.04, 18.04, 19.04)
    ```shell
        sudo apt-get update
        sudo apt-get install git golang-1.10 wget python mercurial
        export PATH=/usr/lib/go-1.10/bin:$PATH
    ```

    * Install Go 1.10.5 (RHEL/SLES)
	```shell
	sudo yum install wget tar gcc        (for RHEL)
	sudo zypper install wget tar gcc	 (for SLES)
	cd /<source_root>/
	wget https://dl.google.com/go/go1.10.5.linux-s390x.tar.gz
	chmod ugo+r go1.10.5.linux-s390x.tar.gz
	sudo tar -C /usr/local -xzf go1.10.5.linux-s390x.tar.gz
	export PATH=$PATH:/usr/local/go/bin
	cd /usr/bin
	sudo ln gcc s390x-linux-gnu-gcc
	```

3. Set GOPATH and Install glide

    ```shell
    export GOPATH=/<source_root>/
    export PATH=$GOPATH/bin:$PATH
    mkdir $GOPATH/bin
	cd $GOPATH
	wget https://github.com/Masterminds/glide/releases/download/v0.13.1/glide-v0.13.1-linux-s390x.tar.gz
	tar -xzf glide-v0.13.1-linux-s390x.tar.gz
	export PATH=$GOPATH/linux-s390x:$PATH
	glide --version

	```

4. Build Heketi

    ```shell
    git clone https://github.com/heketi/heketi.git $GOPATH/src/github.com/heketi/heketi
    cd $GOPATH/src/github.com/heketi/heketi
    git checkout v8.0.0
    make
    ```
    * Add heketi to /usr/bin
	```
    sudo cp "$GOPATH/src/github.com/heketi/heketi/heketi" /usr/bin/
    ```
5. Basic test cases (optional)

   ```shell
    cd $GOPATH/src/github.com/heketi/heketi
    make test
   ```

6. Starting Heketi service


    ```shell
    cd $GOPATH/src/github.com/heketi/heketi
    sudo ./heketi --config=./etc/heketi.json
    ```

    _**Note:**_
	* Create `/var/lib/heketi/` directory if not already present.
	* The `heketi.json` config file has information required to run the Heketi server. Check [document](https://github.com/heketi/heketi/blob/master/docs/admin/server.md) for more information.

    This will bring up Heketi listening on port 8080.

    Next, Go to url `http://<HEKETI_SERVER_IP>:8080/hello`, Following should be displayed

    ```
    Hello from Heketi
    ```
    You have successfully started heketi server and you can use the heketi api to access the service.

    _**Note:** To communicate with the Heketi service, you will need to either use a client library or directly communicate with the REST endpoints. Here heketi-cli is used. Check [document](https://github.com/heketi/heketi/blob/master/docs/api/api.md#overview) for more information_

    Use the `heketi-cli` to create the cluster

    ```shell
    export HEKETI_CLI_SERVER=http://localhost:8080
    cd $GOPATH/src/github.com/heketi/heketi/client/cli/go/
    ./heketi-cli cluster create mycluster
    ```

    should create cluster and should display the unique id as follow:

    ```
    Cluster id: xxxx
    ```

    You have successfully created the cluster.

### References:
https://github.com/heketi/heketi

https://github.com/heketi/heketi/blob/master/docs/api/api.md#overview

https://github.com/heketi/heketi/blob/master/docs/contributing.md
