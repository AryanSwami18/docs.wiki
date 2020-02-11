# Building Grafana

The instructions provided below specify the steps to build [Grafana](https://grafana.com/) 6.5.2 on Linux on IBM Z for following distributions:

* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

## _**General Note:**_

* _When following the steps below please use a standard permission user unless otherwise specified_
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing Grafana

### Step 1: Build using script

   If you want to build Grafana using manual steps, go to STEP 2.

   Use the following commands to build Grafana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Grafana). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Grafana/6.5.2/build_grafana.sh

   # Build Grafana
   bash build_grafana.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```  

* Ubuntu (16.04, 18.04, 19.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y python build-essential gcc tar wget git make unzip
  ```

* RHEL (7.5, 7.6, 7.7, 8.0)

  ```bash
  sudo yum install -y make gcc tar wget git unzip
  ```

* SLES (12 SP4, 15 SP1)

  ```bash
  sudo zypper install -y make gcc wget tar git unzip xz gzip curl
  ```

* Install GCC (For RHEL 7.x only)

  ```bash
  sudo yum install -y wget tar make flex gcc gcc-c++ binutils-devel bzip2
  cd $SOURCE_ROOT
  wget https://ftpmirror.gnu.org/gcc/gcc-5.4.0/gcc-5.4.0.tar.gz
  tar -xf gcc-5.4.0.tar.gz && cd gcc-5.4.0/
  ./contrib/download_prerequisites && cd ..
  mkdir gccbuild && cd gccbuild
  ../gcc-5.4.0/configure --prefix=/opt/gcc-5.4.0 --enable-checking=release --enable-languages=c,c++   --disable-multilib
  make && sudo make install
  export PATH=/opt/gcc-5.4.0/bin:$PATH
  export LD_LIBRARY_PATH=/opt/gcc-5.4.0/lib64/
  gcc --version
  ```

* Install Go

  Follow the [Go Recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) to install Golang.  

* Install Nodejs

  ```bash
  cd $SOURCE_ROOT
  wget https://nodejs.org/dist/v10.16.3/node-v10.16.3-linux-s390x.tar.xz
  chmod ugo+r node-v10.16.3-linux-s390x.tar.xz
  sudo tar -C /usr/local -xf node-v10.16.3-linux-s390x.tar.xz
  export PATH=$PATH:/usr/local/node-v10.16.3-linux-s390x/bin
  node -v
  ```

### Step 3: Build Grafana backend

```bash
export GOPATH=$SOURCE_ROOT
mkdir -p $GOPATH/src/github.com/grafana
cd $GOPATH/src/github.com/grafana
git clone https://github.com/grafana/grafana.git
cd grafana
git checkout v6.5.2
make deps-go
make build-go
```

Then the binary `grafana-server` and `grafana-cli` will be created in folder `$GOPATH/src/github.com/grafana/grafana/bin/linux-s390x`

Add grafana to /usr/bin

```bash
sudo cp $GOPATH/src/github.com/grafana/grafana/bin/linux-s390x/grafana-server /usr/bin/
sudo cp $GOPATH/src/github.com/grafana/grafana/bin/linux-s390x/grafana-cli /usr/bin/
```

### Step 4: Build Grafana frontend assets

* Apply test case patch:

  ```bash
  cd $GOPATH/src/github.com/grafana/grafana
  wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Grafana/6.5.2/patch/util.test.ts.patch
  git apply util.test.ts.patch
  rm util.test.ts.patch
  ```

* Install `PhantomJS`
  * Ubuntu  

    ```bash
    sudo apt-get install -y phantomjs
    export QT_QPA_PLATFORM=offscreen
    ```

  * RHEL and SLES  

    Follow the [PhantomJS recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-PhantomJS). Make sure `PhantomJS` is available in `PATH` environment variable.

* Install `yarn` & Build Grafana frontend

  ```bash
  sudo env PATH=$PATH npm install -g yarn # For Ubuntu & SLES
  sudo env PATH=$PATH LD_LIBRARY_PATH=$LD_LIBRARY_PATH npm install -g yarn # For RHEL
  cd $GOPATH/src/github.com/grafana/grafana
  make deps-js
  make build-js
  ```

_**Note:**_

* In case of an error `An unexpected error occurred: "EACCES: permission denied, scandir '/home/<user_name>/.config/yarn/link'".` Run below commands (only for Ubuntu).

  ```bash
  sudo chown -R $USER:$GROUP ~/.npm
  sudo chown -R $USER:$GROUP ~/.config
  ```

* In case of an error `Error: setuid user id does not exist` when installing `yarn` on SLES 15 SP1.
   Open `/path/to/uid-number.js` and replace `uidSupport = process.getuid && process.setuid` with `uidSupport = false`

### Step 5: Start Grafana server

```bash
grafana-server --homepath=<path_to_installed_home_dir_of_grafana>  
```

_**Note:**_

* After starting Grafana server, you can view the Grafana console at `http://<HOST_IP>:<PORT>/`.

* Custom configuration file is located at `$GOPATH/src/github.com/grafana/grafana/conf/custom.ini` & custom configuration file path can be overridden using the --config parameter.

### Step 6: Testing (Optional)

#### Test backend

```bash
cd $GOPATH/src/github.com/grafana/grafana
make test-go
```

Backend tests should all pass

#### Test frontend

```shell
make test-js
```

Frontend tests should all pass

## Reference

<http://grafana.org>
