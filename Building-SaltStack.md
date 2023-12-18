# Building SaltStack

Below versions of SaltStack(Salt) are available in respective distributions at the time of creation of these build instructions:  
*   SLES 15 SP4 has `3006.0`
*   Ubuntu 22.04 has `3004.1`
*   RHEL (9.0, 9.2) have `3005.2`

The instructions provided below specify the steps to build [SaltStack(Salt)](https://docs.saltproject.io/en/latest/contents.html) v3006.3 on Linux on IBM Z for the following distributions:
*   RHEL (7.8, 7.9, 8.6, 8.8, 9.0, 9.2)
*   SLES (12 SP5, 15 SP4)
*   Ubuntu (20.04, 22.04)
           
_**General notes:**_ 

*   _When following the steps below please use a standard permission user unless otherwise specified._  
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build Salt using manual steps, go to STEP 2.

Use the following commands to build Salt using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/SaltStack). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/SaltStack/3006.3/build_salt.sh

# Build Salt
bash build_salt.sh   [Provide -t for executing build with tests]

```

If the build completes successfully, go to STEP 5 to configure salt. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## Step 2: Install the dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.8, 7.9)
    ```
    sudo yum install -y procps-ng cyrus-sasl-devel gcc gcc-c++ git libffi-devel libtool libxml2-devel libxslt-devel make man swig tar wget
    ```
    *   Install Openssl
        ```
        cd $SOURCE_ROOT
        wget https://www.openssl.org/source/openssl-1.1.1q.tar.gz --no-check-certificate
        tar -xzf openssl-1.1.1q.tar.gz
        cd openssl-1.1.1q
        ./config --prefix=/usr/local --openssldir=/usr/local
        make
        sudo make install
        sudo ldconfig /usr/local/lib64

        export PATH=/usr/local/bin:$PATH
        export LDFLAGS="-L/usr/local/lib/ -L/usr/local/lib64/"
        export LD_LIBRARY_PATH="/usr/local/lib/:/usr/local/lib64/"
        export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig
        export CPPFLAGS="-I/usr/local/include/ -I/usr/local/include/openssl"

*   RHEL (8.6, 8.8)
    ```
    sudo yum install -y procps-ng cyrus-sasl-devel gcc gcc-c++ git libffi-devel libtool libxml2-devel libxslt-devel make man openssl-devel swig tar wget cmake
    ```

*   RHEL (9.0, 9.2)
    ```
    sudo yum install -y procps-ng cyrus-sasl-devel gcc gcc-c++ git libffi-devel libtool libxml2-devel libxslt-devel make man openssl-devel swig tar wget cmake python3-pip python3-devel
    ```

*   SLES (12 SP5)
    ```bash
    sudo zypper install -y curl cyrus-sasl-devel gawk gcc gcc-c++ git libopenssl-devel libxml2-devel libxslt-devel make man tar wget cmake libnghttp2-devel zeromq-devel
     ```

*   SLES (15 SP4)
    ```bash
    sudo zypper install -y curl cyrus-sasl-devel gawk gcc gcc-c++ git libffi-devel libopenssl-devel libxml2-devel libxslt-devel make man tar wget zeromq-devel cmake libnghttp2-devel
     ```

*   Ubuntu (20.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y g++ gcc git libffi-dev libsasl2-dev libssl-dev libxml2-dev libxslt1-dev libzmq3-dev make man python3-pip tar wget libz-dev pkg-config apt-utils curl cmake
    ```
*   Ubuntu (22.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y g++ gcc git libffi-dev libsasl2-dev libssl-dev libxml2-dev libxslt1-dev libzmq3-dev make man python3-dev python3-pip tar wget libz-dev pkg-config apt-utils curl cmake make
    ```
### 2.1) Install Python and required dependencies
- Install `Python 3.10.2` (for RHEL (7.x, 8.x), SLES and Ubuntu 20.04)

    ```
    wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python3/3.10.2/build_python3.sh
    bash build_python3.sh
    ```

* Install M2Crypto (RHEL only)
    ```
    sudo /usr/local/bin/python3.10 -m pip install M2Crypto #for RHEL 7.x and 8.x
    sudo -H pip install M2Crypto #for RHEL 9.x
    ```

* Install ZeroMQ (RHEL only)
    ```bash
    cd $SOURCE_ROOT
    wget https://github.com/zeromq/zeromq4-1/releases/download/v4.1.6/zeromq-4.1.6.tar.gz
    tar -xzvf zeromq-4.1.6.tar.gz
    cd zeromq-4.1.6
    ./configure
    make
    sudo make install
    sudo ldconfig
    ```
    
* Install Rust
    ```bash
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
    source $HOME/.cargo/env
    rustup default 1.56.0
    ```

* Install Libgit2 (Ubuntu, RHEL8.x, RHEL7.x, SLES and RHEL9.2 only)
    ```bash
    cd /usr/local
    sudo wget https://github.com/libgit2/libgit2/archive/refs/tags/v1.4.6.tar.gz -O libgit2-1.4.6.tar.gz
    sudo tar xzf libgit2-1.4.6.tar.gz
    cd libgit2-1.4.6/
    sudo cmake .
    sudo make
    sudo make install
    ```

* Install Libgit2 (RHEL 9.0 Only)
    ```bash
    cd /usr/local
    sudo wget https://github.com/libgit2/libgit2/archive/refs/tags/v1.1.1.tar.gz -O libgit2-1.1.1.tar.gz
    sudo tar xzf libgit2-1.1.1.tar.gz
    cd libgit2-1.1.1/
    sudo cmake .
    sudo make
    sudo make install
    ```
* Install Python packages-
    ```
    sudo -H pip3 install pyzmq 'PyYAML<5.1' pycrypto msgpack-python jinja2 psutil futures==2.2.0 tornado python-dateutil genshi #for Ubuntu only
    sudo -H pip install pyzmq 'PyYAML<5.1' pycrypto msgpack-python jinja2 psutil futures tornado python-dateutil genshi #for RHEL 9.x only
    sudo /usr/local/bin/python3.10 -m pip install pyzmq 'PyYAML<5.1' pycrypto msgpack-python jinja2 psutil futures tornado python-dateutil genshi #for RHEL (7.x, 8.x and SLES)
    ```

## Step 3: Build and install
### 3.1) Clone the repository and install SaltStack
```bash
cd $SOURCE_ROOT
git clone https://github.com/saltstack/salt.git
cd salt
git checkout v3006.3
```
### 3.2) Build Salt
```
sudo -H pip3 install -e . #for ubuntu and RHEL 9.x
sudo /usr/local/bin/python3.10 -m pip install -e . #for RHEL (7.x, 8.x) and SLES
```

### Step 4: Test SaltStack (Optional)
* Ubuntu and RHEL 9.x
    ```bash
    cd $SOURCE_ROOT/salt
    python3 -m pip install nox
    python3 -m nox -e "test-3(coverage=False)" -- tests/pytests/unit/cli/test_batch.py
    ```
* RHEL 8.x and SLES 15-sp4
    ```bash
    cd $SOURCE_ROOT/salt
    sudo /usr/local/bin/python3.10 -m pip install nox
    python3 -m nox -e "test-3(coverage=False)" -- tests/pytests/unit/cli/test_batch.py
    ```
* RHEL 7.x and SLES 12-sp5
    ```bash
    cd $SOURCE_ROOT/salt
    sudo /usr/local/bin/python3.10 -m pip install nox
    CFLAGS="-std=c99" python3 -m nox -e "test-3(coverage=False)" -- tests/pytests/unit/cli/test_batch.py
    ```

### Step 5: Configure SaltStack to run self-contained version
```bash
cd $SOURCE_ROOT/salt
mkdir -p local/etc/salt/
```
*   Create a master config file as `local/etc/salt/master`:
    ```bash
    cat <<EOF >local/etc/salt/master
    user: $(whoami)
    root_dir: $PWD/local/
    publish_port: 55505
    ret_port: 55506
    EOF
    ```

*   Create a minion config as `local/etc/salt/minion`:
    ```bash
    cat <<EOF >local/etc/salt/minion
    user: $(whoami)
    root_dir: $PWD/local/
    master: localhost
    id: saltdev
    master_port: 55506
    EOF
    ```
    _**Note**: If the ret_port value in the master config file is changed, set the same value to master_port value in the minion config file_

*   Now you can start your Salt master and minion, specifying the config dir.:
    ```bash
    cd $SOURCE_ROOT/salt
    salt-master --config-dir=local/etc/salt/ --log-level=debug --daemon
    salt-minion --config-dir=local/etc/salt/ --log-level=debug --daemon
    ```
*   Now you should be able to accept the minion key:
    ```bash
    salt-key -c local/etc/salt -Ay
    ```
*   Check that your master/minion are communicating:
    ```bash
    salt -c local/etc/salt \* test.version
    ```

### References: 
- [https://docs.saltproject.io/salt/user-guide/en/latest/topics/overview.html](https://docs.saltproject.io/salt/user-guide/en/latest/topics/overview.html)  
- [https://docs.saltstack.com/en/latest/topics/development/hacking.html](https://docs.saltstack.com/en/latest/topics/development/hacking.html)  
