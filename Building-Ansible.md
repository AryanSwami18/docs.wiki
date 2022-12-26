## Building Ansible

Below versions of Ansible are available in respective distributions at the time creation of these build instructions:

*  RHEL (8.4, 8.6, 8.7, 9.1) have `6.3.0`
*  RHEL 9.0 have `5.4.0`
*  SLES 12 SP5 has `2.8.1`
*  SLES 15 SP3 has `2.9.21`
*  SLES 15 SP4 has `2.9.27`
*  Ubuntu 18.04 has `2.5.1`
*  Ubuntu 20.04 has `2.9.6`
*  Ubuntu 22.04 has `2.10.8`
*  Ubuntu 22.10 has `2.12.4`

_**Note:** For Ubuntu (20.04, 22.04, 22.10), please refer to this [link](https://docs.ansible.com/ansible/latest/installation_guide/installation_distros.html#installing-ansible-on-ubuntu) to install Ansible from the community Ansible PPA (ppa:ansible/ansible)._

The instructions provided below specify the steps to build [Ansible](http://www.ansible.com/) latest version on Linux on IBM Z for the following distributions:
* RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
* SLES (12 SP5, 15 SP3, 15 SP4)
* Ubuntu 18.04

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

_**Note:** Ansible(v7.1.0) was verified at the time of creation of these instructions_

## Step 1: Install dependencies

* RHEL (7.8, 7.9)

   ```shell
	sudo yum install -y gcc libffi-devel openssl-devel
	export LANG="en_US.UTF-8"
	export LC_ALL=en_US.UTF-8
   ```

* RHEL (8.4, 8.6, 8.7)

   ```shell
	sudo yum install -y python39-devel gcc libffi-devel openssl-devel
   ```

* RHEL (9.0, 9.1)

   ```shell
	sudo yum install -y python3-devel.s390x gcc libffi-devel openssl-devel
   ```
   
* SLES 12 SP5
   ```shell
   sudo zypper install -y libffi48-devel openssl-devel gcc make gzip glibc-locale
   export LANG="en_US.UTF-8"
   export LC_ALL=en_US.UTF-8
   ```

* SLES (15 SP3, 15 SP4)
   ```shell
   sudo zypper install -y gcc libffi-devel make openssl-devel wget glibc-locale
   export LANG="en_US.UTF-8"
   export LC_ALL=en_US.UTF-8
   ```
 
* Ubuntu 18.04
   ```shell
   sudo apt-get update
   sudo apt-get install -y python3.8-dev python3.8 python3-markupsafe python3-pip gcc libffi-dev libssl-dev
   sudo ln -s /usr/bin/python3.8 /usr/bin/python
   python --version
   ```
   
* Install Python version `3.10.x` (RHEL 7.x, SLES)

    * Instructions for building Python 3.10.x can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python)

## Step 2: Install Ansible

```shell
sudo pip3 install cryptography==3.3.2
sudo pip3 install ansible                      # For RHEL, SLES 
sudo python -m pip install ansible             # For Ubuntu
```
_**Note:**_ In case of an error `sudo: pip3: command not found` on RHEL or SLES, run above command as `sudo -H env PATH=$PATH pip3 install ...` instead of `sudo pip3 install ...`.

## Step 3: Verification (Optional)

Follow the official guide given [here](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#confirming-your-installation) to verify the installation.

## References
- https://github.com/ansible/ansible
- https://pypi.org/project/ansible/
