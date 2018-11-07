# Building Graphite Carbon

Carbon is one of the components of Graphite which is responsible for receiving metrics over the network and writing them down to disk using a storage backend.

Below versions of Carbon are available in respective distributions at the time of creation of these build instructions:
*    Ubuntu 16.04 has `0.9.15-1`
*	 Ubuntu 18.04 has `1.0.2-1`

The instructions provided below specify the steps to build and install [Carbon](https://github.com/graphite-project/carbon) version 1.1.3 on Linux on IBM Z for following distributions:  

*    RHEL (7.3, 7.4, 7.5)
*    SLES (12 SP3, 15)
*    Ubuntu (16.04, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

### Step 1: Install dependencies

*    RHEL (7.3, 7.4, 7.5)

     ```
     sudo yum install -y python-devel python-cffi pycairo libffi-devel wget gcc curl
     ```

*    SLES (12 SP3, 15)

     ```
     sudo zypper install -y python-devel gcc curl libffi-devel python-xml
     ```
    
*    Ubuntu (16.04, 18.04)

     ```
     sudo apt-get update
     sudo apt-get install -y python-dev python-pip python-cairocffi python-cairo gcc
     ```

* Install pip (For RHEL, SLES 12 SP3 and SLES 15)

     ```
     curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
     sudo python get-pip.py
     pip install -U setuptools
     ```


### Step 2: Install Carbon

```
export PYTHONPATH="/opt/graphite/lib/:/opt/graphite/webapp/"
sudo pip install --no-binary=:all: https://github.com/graphite-project/whisper/tarball/1.1.3
sudo pip install --no-binary=:all: https://github.com/graphite-project/carbon/tarball/1.1.3
sudo pip install --no-binary=:all: https://github.com/graphite-project/graphite-web/tarball/1.1.3
```
_**Note:** If your version of pip is < 7.0.0 then no need to use --no-binary=:all: parameter_

### Step 3: Configure and Start Carbon

Please refer to the [documentation](https://graphite.readthedocs.io) for instructions. 

### References:
https://github.com/graphite-project/carbon

https://graphite.readthedocs.io/en/latest/