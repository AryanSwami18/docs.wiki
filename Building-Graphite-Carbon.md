# Building Graphite Carbon

Carbon is one of the components of Graphite which is responsible for receiving metrics over the network and writing them down to disk using a storage back end.

Below versions of Carbon are available in respective distributions at the time of creation of these build instructions:
*    Ubuntu 16.04 has `0.9.15-1`
*	 Ubuntu 18.04 has `1.0.2-1`
*	 Ubuntu 19.10 has `1.1.4-2`

The instructions provided below specify the steps to build and install [Carbon](https://github.com/graphite-project/carbon) version 1.1.6 on Linux on IBM Z for following distributions:

*    RHEL (7.5, 7.6, 7.7, 8.0)
*    SLES (12 SP4, 15 SP1)
*    Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Install dependencies

*    RHEL (7.5, 7.6, 7.7, 8.0)

     ```
     sudo yum install -y libffi-devel wget gcc curl make tar bzip2-devel openssl-devel python3 python3-pip python3-devel
     ```

*    SLES (12 SP4)

     ```
     sudo zypper install -y python-devel gcc curl libffi-devel python-xml
     ```
*    SLES (15 SP1)

     ```
     sudo zypper install -y python3-devel gcc curl libffi-devel python3-xml
     sudo ln -s /usr/bin/python3 /usr/bin/python
     ```

*    Ubuntu (16.04, 18.04, 19.10)

     ```
     sudo apt-get update
     sudo apt-get install -y python3-dev python3-pip python3-cairocffi python3-cairo gcc curl
     sudo ln -s /usr/bin/python3 /usr/bin/python
     ```

* Install pip (Only for SLES)
     ```
     curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
     sudo python get-pip.py
     pip install -U setuptools
     ```

### Step 2: Install Carbon

* Ubuntu and RHEL
```
export PYTHONPATH="/opt/graphite/lib/:/opt/graphite/webapp/"
sudo pip3 install -U setuptools
sudo pip3 install wheel # Only for RHEL
sudo pip3 install --no-binary=:all: https://github.com/graphite-project/whisper/tarball/1.1.6
sudo pip3 install --no-binary=:all: https://github.com/graphite-project/carbon/tarball/1.1.6
sudo pip3 install --no-binary=:all: https://github.com/graphite-project/graphite-web/tarball/1.1.6
```
* SLES
```
export PYTHONPATH="/opt/graphite/lib/:/opt/graphite/webapp/"
sudo pip install --no-binary=:all: https://github.com/graphite-project/whisper/tarball/1.1.6
sudo pip install --no-binary=:all: https://github.com/graphite-project/carbon/tarball/1.1.6
sudo pip install --no-binary=:all: https://github.com/graphite-project/graphite-web/tarball/1.1.6
```
_**Note:** If your version of pip is < 7.0.0 then no need to use --no-binary=:all: parameter_

### Step 3: Configure and Start Carbon

Please refer to the [documentation](https://graphite.readthedocs.io) for instructions. 

### References:
https://github.com/graphite-project/carbon

https://graphite.readthedocs.io/en/latest/
