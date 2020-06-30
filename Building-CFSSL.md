# Building CFSSL

Below version of [CFSSL](https://cfssl.org/) is available in respective distributions at the time of creation of these build instructions:
*   Ubuntu 18.04 and 20.04 have `1.2.0`

The instructions provided below specify the steps to build CFSSL version 1.4.1 on Linux on IBM Z for the following distributions:
*   RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*   SLES (12 SP5, 15 SP1)
*   Ubuntu (16.04, 18.04, 20.04)

_**General Notes:**_  
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Building and Installing CFSSL

#### Step 1: Build using script

If you want to build CFSSL using manual steps, go to Step 2.

Use the following commands to build CFSSL using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/CFSSL). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CFSSL/1.4.1/build_cfssl.sh
# Build CFSSL
bash build_cfssl.sh   [Provide -t option for executing build with tests]
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### Step 2: Install the Dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
    ```
    sudo yum install -y git gcc make
    ```

*   SLES (12 SP5, 15 SP1)
    ```
    sudo zypper install -y git gcc make
    ```

*   Ubuntu (16.04, 18.04, 20.04)
    ```
    sudo apt-get install -y git gcc make
    ```

*   Install Go 1.12.7
   -- Instructions for installing Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).

#### Step 3: Build and Install CFSSL

*   Setup GO environment variable
    ```
    export GOPATH=$SOURCE_ROOT
    export PATH=$GOPATH/bin:$PATH
    ```

*   Install CFSSL
    ```
    cd $SOURCE_ROOT
    go get -u github.com/cloudflare/cfssl/cmd/cfssl
    go get -u github.com/cloudflare/cfssl/cmd/cfssljson
    cd $GOPATH/src/github.com/cloudflare/cfssl
	git checkout v1.4.1
    ```
    The tools will be installed in `$GOPATH/bin`.

*   Run test cases (Optional)
    ```
    cd $GOPATH/src/github.com/cloudflare/cfssl
    go get -u golang.org/x/lint/golint
    export GO111MODULE=on
    ```

  * Create patch file `test.sh.patch` with following contents:
  
    ```diff
    diff --git a/test.sh b/test.sh
    index 99ae435..2e7d7b5 100755
    --- a/test.sh
    +++ b/test.sh
    @@ -32,6 +32,6 @@ for package in $(go list ./...); do
             continue
         fi
    
    -    echo "./bin/golint -set_exit_status=1 $package"
    -    ./bin/golint -set_exit_status=1 "$package"
    +    echo "$GOPATH/bin/golint -set_exit_status=1 $package"
    +    $GOPATH/bin/golint -set_exit_status=1 "$package"
     done
    ```
    
  * Apply the patch  
    ```
    git apply test.sh.patch
    ```
    
  * Run `test.sh`  
    ```
    ./test.sh
    ```
_Note:_
* There is a test failure `github.com/cloudflare/cfssl/bundler` which can be ignored as it appears on x86 also.

#### References:
[https://github.com/cloudflare/cfssl](https://github.com/cloudflare/cfssl)
