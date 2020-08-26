# Building Grafana

Below versions of Grafana are available in respective distributions at the time of creation of these build instructions:

* RHEL 8.1 have `6.2.2`
* RHEL 8.2 have `6.3.6`

The instructions provided below specify the steps to build [Grafana](https://grafana.com/) 7.0.5 on Linux on IBM Z for following distributions:

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES (12 SP5, 15 SP1)
* Ubuntu (18.04, 20.04)

## _**General Note:**_

* _When following the steps below please use a standard permission user unless otherwise specified_
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing Grafana

### Step 1: Build using script

   If you want to build Grafana using manual steps, go to STEP 2.

   Use the following commands to build Grafana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Grafana). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Grafana/7.0.5/build_grafana.sh

   # Build Grafana
   bash build_grafana.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```  

* Ubuntu (18.04, 20.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y python build-essential gcc tar wget git make unzip patch
  ```

* RHEL (7.6, 7.7, 7.8)

  ```bash
  sudo yum install -y make gcc tar wget git unzip scl-utils patch xz
  ``` 

* RHEL (8.1, 8.2)

  ```bash
  sudo yum install -y make gcc gcc-c++ tar wget git unzip scl-utils patch xz which python2
  ``` 

* SLES (12 SP5, 15 SP1)

  ```bash
  sudo zypper install -y make gcc gcc-c++ wget tar git unzip xz gzip curl patch python which
  ```

* Enable Software Collections: (Only for RHEL 7.x)

     Grafana requires GCC >= 7. These are available via the 'software collections' packaging system. You can find out more about software collections [here](https://www.softwarecollections.org/en/.)
     These commands will enable GCC 7. The changes are not persistent and these commands will need to be re-run every time a new terminal session is started.

   ```bash
      sudo yum install -y devtoolset-7 devtoolset-7-libatomic-devel.s390x
      scl enable devtoolset-7 bash
    ```

* Install Go

  Follow the [Go Recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) to install Golang.  

* Install Nodejs

  ```bash
  cd $SOURCE_ROOT
  wget https://nodejs.org/dist/v12.18.2/node-v12.18.2-linux-s390x.tar.xz
  chmod ugo+r node-v12.18.2-linux-s390x.tar.xz
  sudo tar -C /usr/local -xf node-v12.18.2-linux-s390x.tar.xz
  export PATH=$PATH:/usr/local/node-v12.18.2-linux-s390x/bin
  node -v
  ```

### Step 3: Build Grafana backend

```bash
export GOPATH=$SOURCE_ROOT
mkdir -p $GOPATH/src/github.com/grafana
cd $GOPATH/src/github.com/grafana
git clone https://github.com/grafana/grafana.git
cd grafana
git checkout v7.0.5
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
  wget -O datasource.test.ts.patch https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Grafana/7.0.5/patch/datasource.test.ts.patch
  patch --ignore-whitespace public/app/plugins/datasource/cloudwatch/specs/datasource.test.ts < datasource.test.ts.patch
  ```

* Install `yarn` & `node-sass` as needed

  ```bash
  # For Ubuntu & RHEL 7
  sudo env PATH=$PATH npm install -g yarn

  # For SLES & RHEL8
  sudo chmod ugo+w -R /usr/local/node-v12.18.2-linux-s390x
  env PATH=$PATH npm install -g yarn node-sass
  ```

* Build Grafana frontend

  ```bash
  cd $GOPATH/src/github.com/grafana/grafana
  make deps-js
  yarn run jest-ci -u            # Run the command to update the code changes
  make build-js
  ```

* Build `grafana-image-renderer` for image rendering

  ```bash
  cd $GOPATH/src/github.com/grafana
  git clone https://github.com/grafana/grafana-image-renderer.git
  cd grafana-image-renderer
  git checkout v2.0.0
  make deps
  make build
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

* Start a local grafana-image-renderer server

  ```bash
  cd $GOPATH/src/github.com/grafana/grafana-image-renderer
  node build/app.js server --port=8081 &
  ```

* Edit Grafana configuration file (edit file `$GOPATH/src/github.com/grafana/grafana/conf/custom.ini` by default)
  ```
  [rendering]
  server_url = http://localhost:8081/render
  callback_url = http://localhost:3000/
  ```

* Start Grafana server
  ```bash
  grafana-server --homepath=<path_to_installed_home_dir_of_grafana>  
  ```

_**Note:**_

* After starting Grafana server, you can view the Grafana console at `http://<HOST_IP>:<PORT>/`.

* Custom configuration file is located at `$GOPATH/src/github.com/grafana/grafana/conf/defaults.ini` & custom configuration file path can be overridden using the --config parameter.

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

<https://grafana.com/docs/grafana/latest/administration/configuration/>

<https://grafana.com/docs/grafana/latest/administration/image_rendering/>

<http://grafana.org>
