# Building Grafana

Below versions of Grafana are available in respective distributions at the time of creation of these build instructions:

* RHEL 8.1 has `6.2.2`
* RHEL 8.2 has `6.3.6`
* RHEL 8.3 has `6.7.4`

The instructions provided below specify the steps to build [Grafana](https://grafana.com/) 7.4.1 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
* SLES (12 SP5, 15 SP2)
* Ubuntu (18.04, 20.04, 20.10)

## _**General Note:**_

* _When following the steps below please use a standard permission user unless otherwise specified_
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install Grafana

### Step 1: Build using script

   If you want to build Grafana using manual steps, go to STEP 2.

   Use the following commands to build Grafana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Grafana). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Grafana/7.4.1/build_grafana.sh

   # Build Grafana
   bash build_grafana.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```  

* Ubuntu (18.04, 20.04, 20.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y python build-essential gcc tar wget git make unzip patch
  ```

* RHEL (7.8, 7.9)

  ```bash
  sudo yum install -y make gcc tar wget git unzip scl-utils patch xz devtoolset-7 devtoolset-7-libatomic-devel.s390x
  scl enable devtoolset-7 bash
  ``` 

* RHEL (8.1, 8.2, 8.3)

  ```bash
  sudo yum install -y make gcc gcc-c++ tar wget git unzip scl-utils patch xz which python2
  ``` 

* SLES (12 SP5, 15 SP1, 15 SP2)

  ```bash
  sudo zypper install -y make gcc gcc-c++ wget tar git unzip xz gzip curl patch python which
  ```

* Make link to gcc (RHEL and SLES only)

   ```bash
  sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
  ```

* Install Latest GO version 

  - Instructions for building GO can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)

  
* Install Nodejs  

  ```bash
  cd $SOURCE_ROOT
  wget https://nodejs.org/dist/v14.15.1/node-v14.15.1-linux-s390x.tar.xz
  chmod ugo+r node-v14.15.1-linux-s390x.tar.xz
  sudo tar -C /usr/local -xf node-v14.15.1-linux-s390x.tar.xz
  export PATH=$PATH:/usr/local/node-v14.15.1-linux-s390x/bin
  node -v
  ```  

### Step 3: Build Grafana backend  

```bash
export GOPATH=$SOURCE_ROOT
mkdir -p $GOPATH/src/github.com/grafana
cd $GOPATH/src/github.com/grafana
git clone https://github.com/grafana/grafana.git
cd grafana
git checkout v7.4.1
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
  wget -O datasource.test.ts.patch https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Grafana/7.4.1/patch/datasource.test.ts.patch
  patch --ignore-whitespace public/app/plugins/datasource/cloudwatch/specs/datasource.test.ts < datasource.test.ts.patch
  ```

* Install `yarn` & `node-sass` as needed

  ```bash
  # For Ubuntu & RHEL 7.x
  sudo env PATH=$PATH npm install -g yarn

  # For SLES & RHEL 8.x
  sudo chmod ugo+w -R /usr/local/node-v14.15.1-linux-s390x
  env PATH=$PATH npm install -g yarn node-sass
  ```

* Build Grafana frontend

  ```bash
  cd $GOPATH/src/github.com/grafana/grafana
  make deps-js
  mkdir plugins-bundled/external
  make build-js
  ```

_**Note:**_

* In case of an error `An unexpected error occurred: "EACCES: permission denied, scandir '/home/<user_name>/.config/yarn/link'".` Run below commands (only for Ubuntu).

  ```bash
   sudo chown -R $(whoami):$(whoami) ~/.npm
   sudo chown -R $(whoami):$(whoami) ~/.config
  ```

* In case of an error `Error: setuid user id does not exist` when installing `yarn` on SLES 15 SP1.
   Open `/path/to/uid-number.js` and replace `uidSupport = process.getuid && process.setuid` with `uidSupport = false`

### Step 5: Start Grafana server

* Start Grafana server
  ```bash
  grafana-server --homepath=<path_to_installed_home_dir_of_grafana>
  ```

_**Note:**_

* After starting Grafana server, you can view the Grafana console at `http://<HOST_IP>:<PORT>/`.

* Custom configuration file is located at `$GOPATH/src/github.com/grafana/grafana/conf/defaults.ini` & custom configuration file path can be overridden using the --config parameter.

* Plugin `grafana-image-renderer` is not supported on s390x as it uses headless chromium browser which is not supported on s390x. Refer to issue [here](https://bugs.chromium.org/p/chromium/issues/detail?id=1153026) for further info.

### Step 6: Testing (Optional)

#### Test backend

```bash
cd $GOPATH/src/github.com/grafana/grafana
make test-go
```

_**Note:**_

* The test failure `"pkg/tsdb/influxdb/flux"` is observed on s390x due to the little endian specific testdata.  Refer to issue [here](https://github.com/grafana/grafana-plugin-sdk-go/issues/212) for further info.

#### Test frontend

```shell
yarn run test:ci -u
```

Frontend tests should all pass

_**Note:**_

* The following error may occur: `"Error: ENOSPC: System limit for number of file watchers reached"`. If it does, you'll need to increase the number of max user watches for inotify. Append or change to a new max in the /etc/sysctl.conf file.

```bash
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p

# This will check if the value has been changed.
cat /proc/sys/fs/inotify/max_user_watches
```

## Reference

<https://grafana.com/docs/grafana/latest/administration/configuration/>

<http://grafana.org>
