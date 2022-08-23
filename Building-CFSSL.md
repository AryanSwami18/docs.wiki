# Building CFSSL

Below version of CFSSL is available in respective distributions at the time of creation of these build instructions:
*   Ubuntu 18.04, 20.04 and 22.04 have `1.2.0`

The instructions provided below specify the steps to build [CFSSL](https://cfssl.org/) version 1.6.1 on Linux on IBM Z for the following distributions:
*   RHEL (7.8, 7.9, 8.4, 8.6, 9.0)
*   SLES (12 SP5, 15 SP3, 15 SP4)
*   Ubuntu (18.04, 20.04, 22.04)

_**General Notes:**_  
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Build and Install CFSSL

#### Step 1: Build using script

If you want to build CFSSL using manual steps, go to Step 2.

Use the following commands to build CFSSL using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/CFSSL). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CFSSL/1.6.1/build_cfssl.sh
# Build CFSSL
bash build_cfssl.sh   [Provide -t option for executing build with tests]
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### Step 2: Install the Dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.8, 7.9, 8.4, 8.6, 9.0)
    ```
    sudo yum install -y git gcc make wget tar
    ```

*   SLES (12 SP5, 15 SP3, 15 SP4)
    ```
    sudo zypper install -y git gcc make wget curl tar gzip
    ```

*   Ubuntu (18.04, 20.04, 22.04)
    ```
    sudo apt-get install -y git gcc make wget curl tar
    ```

*   Install Go
    ```bash
    cd $SOURCE_ROOT
    wget https://golang.org/dl/go1.16.5.linux-s390x.tar.gz
    sudo tar -C /usr/local -xvzf go1.16.5.linux-s390x.tar.gz
    export PATH=/usr/local/go/bin:$PATH
    sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc    # For RHEL and SLES only
    ```

#### Step 3: Build and Install CFSSL

*   Setup GO environment variable
    ```bash
    export GOPATH=$SOURCE_ROOT
    export PATH=$GOPATH/bin:$PATH
    ```

*   Install CFSSL
    ```bash
    cd $SOURCE_ROOT
    go get -u github.com/cloudflare/cfssl/cmd/cfssl
    go get -u github.com/cloudflare/cfssl/cmd/cfssljson
    mkdir -p $GOPATH/src/github.com/cloudflare
    cd $GOPATH/src/github.com/cloudflare
    git clone https://github.com/cloudflare/cfssl.git
    cd $GOPATH/src/github.com/cloudflare/cfssl
    git checkout v1.6.1
    ```
    The tools will be installed in `$GOPATH/bin`.

*   Run test cases (Optional)
    ```bash
    cd $GOPATH/src/github.com/cloudflare/cfssl
    go get -u golang.org/x/lint/golint
    go mod vendor
    cp -r $GOPATH/bin  $GOPATH/src/github.com/cloudflare/cfssl
    export PATH=$PATH:$GOPATH/bin
    export GO111MODULE=on
    ```
    
  * Run `test.sh`
    ```bash
    ./test.sh
    ```
_Note:_
* There is a test failure `github.com/cloudflare/cfssl/bundler` which can be ignored as it appears on x86 also.

#### References:
- [https://github.com/cloudflare/cfssl](https://github.com/cloudflare/cfssl)
