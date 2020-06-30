# Building Heketi

Below versions of Heketi are available in respective distributions at the time of creation of these build instructions:

The instructions provided below specify the steps to build [Heketi](https://github.com/heketi/heketi) version 9.0.0 on Linux on IBM Z for following distributions:

*   RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*   SLES (12 SP5, 15 SP1)
*   Ubuntu (16.04, 18.04, 20.04)

_**General Notes:**_ 	 
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

#### 1. Build using script

   If you want to build Heketi using manual steps, go to STEP 2.

   Use the following commands to build Heketi using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Heketi). Please make sure you have wget installed.
    
   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Heketi/9.0.0/build_heketi.sh

   # Build Heketi
   bash build_heketi.sh   [Provide -t option for executing build with tests]
   ```	
If the build completes successfully, go to STEP 7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### 2. Install the build dependencies

```sh
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.6, 7.7, 7.8)
    ```shell 
    sudo yum install -y git golang make tar wget patch python-docutils gcc gcc-c++ make wget tar bzip2-devel zlib-devel xz xz-devel readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel openssl-devel libdb-devel gdb bzip2
    ```
	*   **Install Python 2.7.16:** 
	```shell
	cd $SOURCE_ROOT
	wget https://www.python.org/ftp/python/2.7.16/Python-2.7.16.tar.xz
	tar -xvf Python-2.7.16.tar.xz
	cd Python-2.7.16
	./configure --prefix=/usr/local --exec-prefix=/usr/local
	make
	sudo make install
	export PATH=/usr/local/bin:$PATH
	```
   
	*   **Install Mercurial**
	```shell
	cd $SOURCE_ROOT
	wget https://www.mercurial-scm.org/release/mercurial-5.1.tar.gz
	tar xvzf mercurial-5.1.tar.gz
	cd $SOURCE_ROOT/mercurial-5.1
	make build
	sudo make install
	```
	_**Note:**_ Make sure that python headers are added in `/usr/include/python2.7/` folder.

*   RHEL (8.1, 8.2)
    ```shell
    sudo yum install -y git golang make tar wget patch python2 mercurial
    sudo ln -s /usr/bin/python2 /usr/bin/python
    ```
	
*   SLES (12 SP5)
    ```shell
    sudo zypper install -y gcc git gzip make python python-devel python-setuptools tar wget patch
    sudo easy_install pip
    sudo pip install mercurial
    ```

*   SLES (15 SP1)
    ```shell
    sudo zypper install -y git gzip make mercurial python tar wget patch
    ```

*   Ubuntu (16.04, 18.04)
    ```shell
    sudo apt-get update
    sudo apt-get install -y git golang-1.10 make mercurial tar wget
    export PATH=/usr/lib/go-1.10/bin:$PATH
    ```

* Ubuntu (20.04)
    ```shell
    sudo apt-get update
    sudo apt-get install -y git golang-1.14 make mercurial tar wget
    export PATH=/usr/lib/go-1.14/bin:$PATH
    ```

*   Install Go (For SLES only)

    Instructions to install Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).

#### 3. Set up GO environment

```shell
export GOPATH=$SOURCE_ROOT
export PATH=$GOPATH/bin:$PATH
mkdir $GOPATH/bin
```

#### 4.  Install glide

```shell
cd $GOPATH/bin
wget https://github.com/Masterminds/glide/releases/download/v0.13.1/glide-v0.13.1-linux-s390x.tar.gz
tar -xzf glide-v0.13.1-linux-s390x.tar.gz linux-s390x/glide --strip=1
glide --version
```

#### 5. Build Heketi

```shell
mkdir -p $GOPATH/src/github.com/heketi
cd $GOPATH/src/github.com/heketi
git clone -b v9.0.0 https://github.com/heketi/heketi.git
cd heketi
```

Create patch `glide.lock.diff` with following content:
```diff
@@ -3,6 +3,7 @@
 imports:
 - name: bitbucket.org/ww/goautoneg
   version: 75cd24fc2f2c2a2088577d12123ddee5f54e0675
+  vcs: hg
 - name: github.com/asaskevich/govalidator
   version: 852d82c746b23d9b357b210ea470d99f4e023b72
 - name: github.com/auth0/go-jwt-middleware
```

Apply patch and build heketi using commands
```
patch --ignore-whitespace glide.lock < glide.lock.diff
make
sudo make install
```

#### 6. Basic test cases (optional)

```shell
cd $GOPATH/src/github.com/heketi/heketi
make test
```
_**Note:**_
*   The `./tests/300-db-import-export.sh` test fails for RHEL (8.1, 8.2) on s390x and x86 as well.


#### 7. Starting Heketi service

```shell
cd $GOPATH/src/github.com/heketi/heketi
wget https://raw.githubusercontent.com/heketi/heketi/v8.0.0/etc/heketi.json
sudo heketi --config heketi.json
```
_**Note:**_
*   Create `/var/lib/heketi/` directory if not already present or change `"db" to ---> "db": "heketi.db"` in `heketi.json`.
*   The `heketi.json` config file has information required to run the Heketi server. Check [document](https://github.com/heketi/heketi/blob/master/docs/admin/server.md) for more information.
*   In case of error `heketi: command not found` use command as `sudo env PATH=$PATH heketi --config=$GOPATH/src/github.com/heketi/heketi/heketi.json`.

Next, go to the url `http://<HEKETI_SERVER_IP>:8080/hello`, and the following webpage should display:
```
Hello from Heketi
```
You have successfully started the heketi server and you can use the heketi api to access the service.  

_**Note:**_ To communicate with the Heketi service, you will need to either use a client library or directly communicate with the REST endpoints. Here heketi-cli is used. Check [document](https://github.com/heketi/heketi/blob/master/docs/api/api.md#overview) for more information.

Use the `heketi-cli` to create the cluster:
```shell
export HEKETI_CLI_SERVER=http://localhost:8080
cd $GOPATH/src/github.com/heketi/heketi/client/cli/go/
./heketi-cli cluster create mycluster
```

The output should be similar as follows with a unique Cluster ID:
```
[negroni] 2019-05-02T16:16:28Z | 201 | 	 6.525157ms | localhost:8080 | POST /clusters
Cluster id: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
You have successfully created the cluster.

### References:
[https://github.com/heketi/heketi](https://github.com/heketi/heketi)  
[https://github.com/heketi/heketi/blob/master/docs/api/api.md#overview](https://github.com/heketi/heketi/blob/master/docs/api/api.md#overview)  
[https://github.com/heketi/heketi/blob/master/docs/contributing.md](https://github.com/heketi/heketi/blob/master/docs/contributing.md)
