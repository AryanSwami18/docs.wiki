# Building SaltStack

Below versions of SaltStack(Salt) are available in respective distributions at the time of creation of these build instructions:  
*   SLES 15 SP4 has `3006.0`
*   Ubuntu 22.04 has `3004.1`
*   RHEL (9.0, 9.2) have `3005.2`

The instructions provided below specify the steps to build SaltStack v3006.3 on Linux on IBM Z for the following distributions:
*   RHEL (7.8, 7.9, 8.6, 8.8, 9.0, 9.2)
*   SLES (12 SP5, 15 SP4)
*   Ubuntu (20.04, 22.04)
           
_**General notes:**_ 

*   _When following the steps below please use a standard permission user unless otherwise specified._  
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Install the dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   Install Python 3.7.x or higher (Only for RHEL 7.x, RHEL 8.x, SLES, Ubuntu 20.04) -- 
Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python)
**Note:** Python 3.10.2 is verified when creating this instruction

*   RHEL (9.x)
    ```
    sudo yum install -y procps-ng cyrus-sasl-devel gcc gcc-c++ git libffi-devel libtool libxml2-devel libxslt-devel make man openssl-devel swig tar wget cmake python3-pip python3-devel
    ```
    *   Install M2Crypto
        ```
        sudo -H pip install M2Crypto
        ```
*   RHEL (8.x)
    ```
    sudo yum install -y procps-ng cyrus-sasl-devel gcc gcc-c++ git libffi-devel libtool libxml2-devel libxslt-devel make man openssl-devel swig tar wget cmake
    ```

    *   Install M2Crypto
        ```
        sudo /usr/local/bin/python3.10 -m pip install M2Crypto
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

*   Install ZeroMQ (Only RHEL)
        ```
        cd $SOURCE_ROOT
        wget https://github.com/zeromq/zeromq4-1/releases/download/v4.1.6/zeromq-4.1.6.tar.gz
        tar -xzvf zeromq-4.1.6.tar.gz
        cd zeromq-4.1.6
        ./configure
        make
        sudo make install
        sudo ldconfig
        ```
    
*   Install Rust
    ```bash
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
    source $HOME/.cargo/env
    rustup default 1.56.0 (Only Ubuntu, RHEL(9.x and 8.x) and SLES)
    rustup default 1.64.0 (Only RHEL 7.x)
    ```

*   Install Libgit2 (Only Ubuntu, RHEL8.x, RHEL7.x, SLES and RHEL9.2)
    ```bash
    cd /usr/local
    sudo wget https://github.com/libgit2/libgit2/archive/refs/tags/v1.4.6.tar.gz -O libgit2-1.4.6.tar.gz
    sudo tar xzf libgit2-1.4.6.tar.gz
    cd libgit2-1.4.6/
    sudo cmake .
    sudo make
    sudo make install
    ```

*   Install Libgit2 (Only RHEL 9.0)
    ```bash
    cd /usr/local
    sudo wget https://github.com/libgit2/libgit2/archive/refs/tags/v1.1.1.tar.gz -O libgit2-1.1.1.tar.gz
    sudo tar xzf libgit2-1.1.1.tar.gz
    cd libgit2-1.1.1/
    sudo cmake .
    sudo make
    sudo make install
    ```

### Step 2: Clone the repository and install SaltStack
```bash
cd $SOURCE_ROOT
git clone https://github.com/saltstack/salt.git
cd salt
git checkout v3006.3
```

* Only for Ubuntu
```
sudo -H pip3 install pyzmq 'PyYAML<5.1' pycrypto msgpack-python jinja2 psutil futures==2.2.0 tornado python-dateutil genshi
sudo -H pip3 install -e .
```
* Only for RHEL(9.0)
```
sudo -H pip install pyzmq 'PyYAML<5.1' pycrypto msgpack-python jinja2 psutil futures tornado python-dateutil genshi
sudo -H pip install -e .
```
* Only for RHEL(7.x and 8.x), SLES
```
sudo /usr/local/bin/python3.10 -m pip install pyzmq 'PyYAML<5.1' pycrypto msgpack-python jinja2 psutil futures tornado python-dateutil genshi
sudo /usr/local/bin/python3.10 -m pip install -e .
```

### Step 3: Configure SaltStack to run self-contained version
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
### Step 4: Test SaltStack (Optional)
* Only for (Ubuntu and RH9.x)
    ```bash
    cd $SOURCE_ROOT/salt
    python3 -m pip install nox
    python3 -m nox -e "test-3(coverage=False)" -- tests/pytests/unit/cli/test_batch.py
    ```
* Only for RHEL(8.x) and SLES (15.4)
```bash
cd $SOURCE_ROOT/salt
sudo /usr/local/bin/python3.10 -m pip install nox
python3 -m nox -e "test-3(coverage=False)" -- tests/pytests/unit/cli/test_batch.py
```
* Only for RHEL(7.x) and SLES (12.5)
```bash
cd $SOURCE_ROOT/salt
sudo /usr/local/bin/python3.10 -m pip install nox
CFLAGS="-std=c99" python3 -m nox -e "test-3(coverage=False)" -- tests/pytests/unit/cli/test_batch.py
```

### References: 
[https://docs.saltstack.com/en/latest/topics/installation/index.html](https://docs.saltstack.com/en/latest/topics/installation/index.html)  
[https://docs.saltstack.com/en/latest/topics/development/hacking.html](https://docs.saltstack.com/en/latest/topics/development/hacking.html)  
[https://docs.saltstack.com/en/latest/topics/development/tests/index.html](https://docs.saltstack.com/en/latest/topics/development/tests/index.html)
