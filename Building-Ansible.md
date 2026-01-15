## Building Ansible

Below versions of Ansible are available in respective distributions at the time of creation of these build instructions:

*  RHEL 8.10 has `9.2.0` 
*  RHEL (9.4, 9.6, 9.7) have `7.7.0`
*  SLES 15 SP7 has `9.4.0`
*  SLES 16 has `11.3.0`
*  Ubuntu 22.04 has `2.10.8`
*  Ubuntu 24.04 has `9.2.0`
*  Ubuntu 25.10 has `11.2.0`

The instructions provided below specify the steps to build [Ansible](http://www.ansible.com/) version 13.2.0 on Linux on IBM Z for the following distributions:

* RHEL (8.10, 9.4, 9.6, 9.7, 10.0, 10.1)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04, 25.10)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

_**Note:** Ansible(v13.2.0) was verified at the time of creation of these instructions_

## 1. Install dependencies

* RHEL (8.10, 9.4, 9.6, 9.7, 10.0, 10.1)

   ```shell
	sudo yum install -y python3.12-devel python3.12-pip gcc openssl-devel wget
   ```

* SLES 15 SP7
   ```shell
   sudo zypper install -y gcc openssl-devel wget
   ```
* SLES 16
   ```shell
   sudo zypper install -y gcc openssl-devel wget python313-devel python313-pip
   ```
   
* Ubuntu 22.04
   ```shell
   sudo apt update
   sudo apt install -y wget
   ```

* Ubuntu (24.04, 25.10)
   ```shell
   sudo apt-get update
   sudo apt install -y curl wget python3 python3-pip pipx pkg-config openssl libssl-dev
   ```

* Install Python version `3.x` on Ubuntu 22.04 and SLES 15 SP7

    * Instructions for building Python 3.x can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.x)
* Install Rust on Ubuntu (24.x and 25.x)
    ```shell
    cd $SOURCE_ROOT
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh /dev/stdin -y
    export PATH="$HOME/.cargo/bin:$PATH"
    ```
## 2. Install Ansible
```shell
pip3 install cryptography==3.3.2 				# For Ubuntu 22.x and SLES 15.x
pip3 install cryptography                    # For SLES 16.x
python3.12 -m pip install cryptography==3.3.2 			# For RHEL 8.x and 9.x distros
python3.12 -m pip install cryptography				# For RHEL 10.x

pip3 install ansible==13.2.0 					# For all distros except RHEL distros and Ubuntu (24.x and 25.x)
python3.12 -m pip install ansible==13.2.0 --use-pep517 		# For RHEL distros
pipx install --include-deps ansible==13.2.0			# For Ubuntu (24.x and 25.x)
pipx ensurepath							# For Ubuntu (24.x and 25.x)
source ~/.bashrc 						# For Ubuntu (24.x and 25.x)
```
_**Note:**_ In case of an error `sudo: pip3: command not found` on RHEL or SLES, run above command as `sudo -H env PATH=$PATH pip3 install ...` instead of `sudo pip3 install ...`.

## 3. Verification (Optional)

Follow the official guide given [here](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#confirming-your-installation) to verify the installation.

## References:
- https://github.com/ansible/ansible
- https://pypi.org/project/ansible/
