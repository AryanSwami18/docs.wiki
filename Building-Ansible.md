## Building Ansible

Below versions of Ansible are available in respective distributions at the time of creation of these build instructions:

*  RHEL (8.8, 8.10) have `9.2.0` 
*  RHEL (9.2, 9.4) have `7.7.0`
*  SLES 12 SP5 has `2.8.1`
*  SLES 15 SP5 has `2.9.27`
*  SLES 15 SP6 has `9.4.0`
*  Ubuntu 20.04 has `2.9.6`
*  Ubuntu 22.04 has `2.10.8`
*  Ubuntu 24.04 has `9.2.0`

The instructions provided below specify the steps to build [Ansible](http://www.ansible.com/) latest version on Linux on IBM Z for the following distributions:

* RHEL (8.8, 8.10, 9.2, 9.4)
* SLES (12 SP5, 15 SP5, 15 SP6)
* Ubuntu (20.04, 22.04, 24.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

_**Note:** Ansible(v10.4.0) was verified at the time of creation of these instructions_

## Step 1: Install dependencies

* RHEL (8.8, 8.10, 9.2, 9.4)

   ```shell
	sudo yum install -y python3.12-devel python3.12-pip gcc openssl-devel wget
   ```

* SLES 12 SP5
   ```shell
   sudo zypper install -y libffi48-devel openssl-devel gcc make gzip glibc-locale wget
   export LANG="en_US.UTF-8"
   export LC_ALL=en_US.UTF-8
   ```

* SLES 15 SP5
   ```shell
   sudo zypper install -y gcc libffi-devel make openssl-devel wget glibc-locale
   export LANG="en_US.UTF-8"
   export LC_ALL=en_US.UTF-8
   ```
   
* SLES 15 SP6
   ```shell
   sudo zypper install -y python312-devel python312-pip gcc openssl-devel wget
   ```
   
* Ubuntu (20.04, 22.04, 24.04)
   ```shell
   sudo apt update
   sudo apt install -y wget
   ```

* Install Python version `3.12.x` (Ubuntu, SLES 12 SP5 and SLES 15 SP5)

    * Instructions for building Python 3.12.x can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.x)

## Step 2: Install Ansible

```shell
pip3 install cryptography==3.3.2 # For all distros except RHEL distros
python3.12 -m pip install cryptography==3.3.2 # For RHEL distros

pip3 install ansible==10.4.0 # For all distros except RHEL distros     
python3.12 -m pip install ansible==10.4.0 --use-pep517 # For RHEL distros
```
_**Note:**_ In case of an error `sudo: pip3: command not found` on RHEL or SLES, run above command as `sudo -H env PATH=$PATH pip3 install ...` instead of `sudo pip3 install ...`.

## Step 3: Verification (Optional)

Follow the official guide given [here](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#confirming-your-installation) to verify the installation.

## References
- https://github.com/ansible/ansible
- https://pypi.org/project/ansible/
