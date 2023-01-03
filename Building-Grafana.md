# Building Grafana

Below versions of Grafana are available in respective distributions at the time of creation of these build instructions:

* RHEL (8.4, 8.6, 8.7, 9.0, 9.1) have `7.5.15`
* SLES 15 SP3 has `7.3.1`
* SLES 15 SP4 has `8.5.13`

The instructions provided below specify the steps to build [Grafana](https://grafana.com/) 9.3.2 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
* SLES (12 SP5, 15 SP3, 15 SP4)
* Ubuntu (18.04, 20.04, 22.04, 22.10)

## _**General Note:**_

* _When following the steps below please use a standard permission user unless otherwise specified_
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install Grafana

### Step 1: Build using script

   If you want to build Grafana using manual steps, go to STEP 2.

   Use the following commands to build Grafana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Grafana). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Grafana/9.3.2/build_grafana.sh

   # Build Grafana
   bash build_grafana.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Grafana/9.3.2/patch"
```
* RHEL (7.8, 7.9)

  ```bash
  sudo subscription-manager repos --enable=rhel-7-server-for-system-z-rhscl-rpms
  sudo yum install -y make devtoolset-7-gcc-c++ tar wget git patch xz curl python3
  source /opt/rh/devtoolset-7/enable
  ```

* RHEL (8.4, 8.6, 8.7, 9.0, 9.1)

  ```bash
  sudo yum install -y make gcc gcc-c++ tar wget git git-core patch xz curl python3
  ```

* SLES (12 SP5)

  ```bash
  sudo zypper install -y make gcc7 gcc7-c++ wget tar git xz gzip curl patch python36
  sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-7 40
  sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 40
  sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 40
  sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-7 40
  sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.6 40
  ```

* SLES (15 SP3, 15 SP4)

  ```bash
  sudo zypper install -y make gcc gcc-c++ wget tar git xz gzip curl patch python3
  ```
  
* Ubuntu (18.04, 20.04, 22.04, 22.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y gcc g++ tar wget git make xz-utils patch curl python3
  ```

* Install GO v1.19.3

  ```bash
  wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Go/1.18.4/build_go.sh
  bash build_go.sh -y -v 1.19.3
  go version
  ```

* Install Nodejs

  ```bash
  cd $SOURCE_ROOT
  wget https://nodejs.org/dist/v16.14.0/node-v16.14.0-linux-s390x.tar.xz
  chmod ugo+r node-v16.14.0-linux-s390x.tar.xz
  sudo tar -C /usr/local -xf node-v16.14.0-linux-s390x.tar.xz
  export PATH=$PATH:/usr/local/node-v16.14.0-linux-s390x/bin
  node -v
  ```
  
* Install Yarn
  ```bash
  cd $SOURCE_ROOT
  sudo chmod ugo+w -R /usr/local/node-v16.14.0-linux-s390x
  npm install -g yarn
  yarn set version canary
  ```


### Step 3: Build Grafana

* Download Grafana

  ```bash
  export GOPATH=$SOURCE_ROOT
  cd $GOPATH
  git clone https://github.com/grafana/grafana.git
  cd grafana
  git checkout v9.3.2
  wget -O yarnrc.patch $PATCH_URL/yarnrc.patch
  git apply yarnrc.patch
  ```

* Build Grafana Frontend

  ```bash
  cd $GOPATH/grafana
  yarn install
  mkdir plugins-bundled/external
  export NODE_OPTIONS="--max-old-space-size=8192"
  make build-js
  ```
  
* Build Grafana Backend

  ```bash
  cd $GOPATH/grafana
  make gen-go
  make deps-go
  make build-go
  ```

* Copy grafana binary to `/usr/bin` 

  ```bash
  sudo cp $GOPATH/grafana/bin/linux-s390x/grafana-server /usr/bin/
  sudo cp $GOPATH/grafana/bin/linux-s390x/grafana-cli /usr/bin/
  ```


### Step 5: Start Grafana server

* Start Grafana server
  ```bash
  grafana-server --homepath=<path_to_installed_home_dir_of_grafana>  
  ```

_**Note:**_

* After starting Grafana server, you can view the Grafana console at `http://<HOST_IP>:<PORT>/`.

* Custom configuration file is located at `$GOPATH/grafana/conf/defaults.ini` & custom configuration file path can be overridden using the --config parameter.

* Plugin `grafana-image-renderer` is not supported on s390x as it uses headless chromium browser which is not supported on s390x. Refer to issue [here](https://bugs.chromium.org/p/chromium/issues/detail?id=1153026) for further info.

### Step 6: Testing (Optional)
* Run backend tests

  ```bash
  make test-go
  ```

* Run frontend tests

  ```bash
  cd $GOPATH/grafana
  yarn test
  ```
_**Note:**_

* The following error may occur: `"Error: ENOSPC: System limit for number of file watchers reached"`. If it does, you'll need to increase the number of max user watches for inotify. Append or change to a new max in the /etc/sysctl.conf file.

  ```bash
  echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p

  # This will check if the value has been changed.
  cat /proc/sys/fs/inotify/max_user_watches
  ```


## Reference
- <https://grafana.com/docs/grafana/latest/administration/configuration/>
- <http://grafana.org>
