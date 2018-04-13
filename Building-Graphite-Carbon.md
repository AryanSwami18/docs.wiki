# Building Graphite Carbon

Carbon is one of the components of Graphite which is responsible for receiving metrics over the network and writing them down to disk using a storage backend.

Below versions of Carbon are available in respective distributions at the time of creation of these build instructions:
*    Ubuntu (16.04, 17.10) has `0.9.15-1`
*    Ubuntu 18.04 has `1.0.2-1`

The instructions provided below specify the steps to build and install [Carbon](https://github.com/graphite-project/carbon) version 1.1.2 on Linux on IBM Z for following distributions:  

*    RHEL (7.3, 7.4)
*    SLES (12 SP2, 12 SP3)
*    Ubuntu (16.04, 17.10, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

### Step 1: Install dependencies

*    RHEL (7.3, 7.4)

     ```
     sudo yum install -y python-devel wget gcc
     ```

*    SLES (12 SP2, 12 SP3)

     ```
     sudo zypper install -y python-devel python-pip gcc
     ```
    
*    Ubuntu (16.04, 17.10, 18.04)

     ```
     sudo apt-get update
     sudo apt-get install python-dev python-pip gcc
     ```

* Pip ( Only for RHEL 7.3, 7.4)

     ```
     wget https://bootstrap.pypa.io/get-pip.py
     sudo python get-pip.py
     ```


### Step 2: Install Carbon

```
export PYTHONPATH="/opt/graphite/lib/:/opt/graphite/webapp/"
sudo pip install --no-binary=:all: https://github.com/graphite-project/carbon/tarball/1.1.2
```
_**Note:** `--no-binary=:all:` option might not work for SLES, remove it if error related to the same is recieved._

### Step 3: Configure and Start Carbon

Please refer to the [documentation](https://graphite.readthedocs.io) for instructions. 

### References:
https://github.com/graphite-project/carbon

http://graphite.readthedocs.io/en/latest/