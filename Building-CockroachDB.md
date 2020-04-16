# Building CockroachDB

The DRAFT instructions provided below specify the steps to build CockroachDB version 19.2.5 on Linux on IBM Z for the following distributions:
*   Ubuntu 18.04

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Building and Installing CockroachDB

#### 1.1) Build using script

If you want to build CockroachDB using manual steps, go to STEP 1.2.

Use the following commands to build CockroachDB using the build script. Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CockroachDB/19.2.5/build_crdb.sh

# Build CockroachDB
bash build_crdb.sh    [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install the Dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```

```bash
sudo apt-get update && sudo apt-get -y install g++ autoconf automake cmake wget libncurses5-dev bison xz-utils patch
```

#### 1.3) Install Go 1.12.17
   ```bash
   cd $SOURCE_ROOT
   wget https://storage.googleapis.com/golang/go1.12.17.linux-s390x.tar.gz
   sudo tar -C /usr/local -xzf go1.12.17.linux-s390x.tar.gz
   export PATH=/usr/local/go/bin:$PATH
   ```

#### 1.4) Build and install CockroachDB

*   Download source code  
    ```bash
    export GOPATH=$SOURCE_ROOT
    cd $SOURCE_ROOT
    wget https://binaries.cockroachdb.com/cockroach-v19.2.5.src.tgz
    tar -xvzf cockroach-v19.2.5.src.tgz
    cd cockroach-v19.2.5
    ```    

*   Create a patch file `$SOURCE_ROOT/cockroach-v19.2.5/patch_config.diff` with the following contents:  

    ```diff  
    @@ -1,7 +1,7 @@
     /* Hand written config.h suitable for a modern GNU/Linux system.  */

     /* ELF size: 32 or 64 */
    -#if defined(__x86_64__) || defined(__aarch64__) || defined(__mips64) || defined(_ARCH_PPC64)
    +#if defined(__x86_64__) || defined(__aarch64__) || defined(__mips64) || defined(_ARCH_PPC64) || defined(__s390x__)
     #define BACKTRACE_ELF_SIZE 64
     #elif defined(__i386__) || defined(__arm__) || defined(__mips__) || defined(_ARCH_PPC)
     #define BACKTRACE_ELF_SIZE 32
    ```  

    Apply patch using below command:  

    ```bash  
    cd $SOURCE_ROOT/cockroach-v19.2.5
    patch --ignore-whitespace src/github.com/cockroachdb/cockroach/vendor/github.com/ianlancetaylor/cgosymbolizer/config.h < patch_config.diff
    ```  

* Build and install
  ```bash
  cd $SOURCE_ROOT/cockroach-v19.2.5
  make build
  sudo env GOPATH=$GOPATH PATH=$PATH make install
  ```

### Step 2: Testing (Optional)

   ```bash
   cd $GOPATH/cockroach-v19.2.5
   make test
   ```
_**Note:**_

   _1. There are some test failures observed which are mentioned below and they are currently being investigated._
   ```
   github.com/cockroachdb/cockroach/pkg/col/colserde
   github.com/cockroachdb/cockroach/pkg/server
   github.com/cockroachdb/cockroach/pkg/sql/colexec
   github.com/cockroachdb/cockroach/pkg/sql/logictest
   github.com/cockroachdb/cockroach/pkg/sql/opt/memo
   github.com/cockroachdb/cockroach/pkg/storage/bulk
   github.com/cockroachdb/cockroach/pkg/ccl/logictestccl
   ```
   _2. Below are known failures on x86 and s390x with an error: `Failed to get version tag from git. Are you running in the cockroach repo directory? err=exit status 128, out=fatal: not a git repository`_
   ```
   github.com/cockroachdb/cockroach/pkg/cmd/github-post
   github.com/cockroachdb/cockroach/pkg/cmd/roachtest
   ```


### Step 3: Verify
```bash
cockroach version
```

_Output should look like:_

```bash
Build Tag:    v19.2.5
Build Time:   2020/04/14 08:58:06
Distribution: CCL
Platform:     linux s390x (s390x-linux-gnu)
Go Version:   go1.12.17
C Compiler:   gcc 7.5.0
Build SHA-1:  4f36d0c62435596ca103454e113ebe8e55f005de
Build Type:   development
```

Please visit [this](https://www.cockroachlabs.com/docs/stable/start-a-local-cluster.html) link to start a local cluster and CockroachDB SQL.

#### References:
https://www.cockroachlabs.com/docs  
https://www.cockroachlabs.com/docs/stable/learn-cockroachdb-sql.html#before-you-begin  
https://github.com/cockroachdb/cockroach  
