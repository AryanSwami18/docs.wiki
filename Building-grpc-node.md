# Building grpc-node
These instructions will not be maintained. Binaries for grpc-node v1.24.3 and above are available through npm repository. More info [here](https://www.npmjs.com/package/grpc).    

The DRAFT instructions provided below specify the steps to build [grpc-node](https://grpc.io/) v1.24.2 on Linux on IBM Z for following distributions:
* RHEL (7.5, 7.6, 7.7)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

### _General Notes:_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Build using script

   If you want to build grpc-node using manual steps, go to STEP 2.

   Use the following commands to build grpc-node using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/grpc-node). Please make sure you have wget installed.

   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/grpc-node/1.24.2/build_grpc-node.sh

   # Build grpc-node
   bash build_grpc-node.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies

    export SOURCE_ROOT=/<source_root>/

- Install dependency packages

    * RHEL (7.5, 7.6, 7.7)

         ```shell
         sudo yum install -y gcc-c++ git make wget curl python
         ```

    * SLES (12.4, 15.1)

         ```shell
         sudo zypper install gcc-c++ git-core make wget curl python tar xz gawk gzip
         ```

    * Ubuntu (16.04, 18.04, 19.10)

         ```shell
         sudo apt-get update
         sudo apt-get install -y gcc g++ git make wget python curl
         ```

- Install node

     ```shell
     cd $SOURCE_ROOT
     wget https://nodejs.org/dist/v13.3.0/node-v13.3.0-linux-s390x.tar.xz
     chmod ugo+r node-v13.3.0-linux-s390x.tar.xz
     sudo tar -C /usr/local -xf node-v13.3.0-linux-s390x.tar.xz
     export PATH=$PATH:/usr/local/node-v13.3.0-linux-s390x/bin
     ```


### Step 3: Build grpc-node

### Method 1: Build from source

   The following command can be used to build from source when installing the package from npm:

```shell
npm install grpc --build-from-source --unsafe-perm
```

   The `--build-from-source` option will work even when installing another package that depends on grpc. To build only grpc from source, you can use the argument `--build-from-source=grpc`.



### Method 2: Build in GIT repository

* Step 1: Download source code

   ```shell
   cd $SOURCE_ROOT
   git clone https://github.com/grpc/grpc-node.git
   cd grpc-node/
   git checkout grpc@1.24.2
   git submodule update --init --recursive
   ```

* Step 2: Build source code

   ```shell
   cd packages/grpc-native-core/
   npm install --build-from-source --unsafe-perm
   npm install --save-dev electron-mocha@8.1.2 (For RHEL 7.6 and Ubuntu 19.10 only)
   ```

### Step 4: Testing (Optional)

   _**Note:** Run tests using the steps mentioned below if `grpc-node` is built using Method 2: Build in GIT repository above._

   The node 11.x binary throws an error `node: /lib64/libstdc++.so.6: version 'GLIBCXX_3.4.20' not found` when installed gcc version is `4.8.5` or less. This is observed with RHEL 7.x distributions. 
   - To remove node v11 support, edit `/<source_root>/grpc-node/run-tests.sh`. (For RHEL 7.x only)

      ```diff
      diff --git a/run-tests.sh b/run-tests.sh
      index 01e6741..37a8bfd 100755
      --- a/run-tests.sh
      +++ b/run-tests.sh
      @@ -26,7 +26,7 @@ set -ex
       cd $ROOT

       if [ ! -n "$node_versions" ] ; then
      -  node_versions="6 7 8 9 10 11 12"
      +  node_versions="6 7 8 9 10 12"
       fi
                  
       set +ex
      ```

   - Execute the test suite:
      ```shell
      cd $SOURCE_ROOT/grpc-node
      ./run-tests.sh
      ```

   - Execute scenario test:

       [gRPC Node Quick Start](https://grpc.io/docs/quickstart/node)

### Reference
* [https://www.npmjs.com/package/grpc](https://www.npmjs.com/package/grpc)

