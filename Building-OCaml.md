## Building OCaml

Below versions of OCaml are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.8, 7.9) has `4.05.0`
*    RHEL (8.2, 8.3, 8.4) has `4.07.0`
*    SLES 12 SP5 has `4.03.0` 
*    SLES (15 SP2, 15 SP3) has `4.05.0`
*    Ubuntu 18.04 has `4.05.0`
*    Ubuntu 20.04 has `4.08.1`
*    Ubuntu 21.04 has `4.11.1`

The instructions provided below specify the steps to build [OCaml](http://ocaml.org) v4.13.0 on Linux on IBM Z for following distributions:
*    RHEL (7.8, 7.9, 8.2, 8.3, 8.4)
*    SLES (12 SP5, 15 SP2, 15 SP3)
*    Ubuntu (18.04, 20.04, 21.04)

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Pre-requisites

#### 1. Ensure that GCC and GNU make are installed and up to date:

* RHEL (7.8, 7.9)
  ```shell
  sudo yum install -y gcc make git awk sed diff
  ```
* RHEL (8.2, 8.3, 8.4)
  ```shell
  sudo yum install -y gcc make git gawk sed diffutils
  ```
* SLES (12 SP5, 15 SP2, 15 SP3) 
  ```shell
  sudo zypper install -y gcc make git gawk sed diffutils
  ```

* Ubuntu (18.04, 20.04, 21.04)
  ```shell
  sudo apt-get update
  sudo apt-get -y install gcc make git gawk sed diffutils
  ```

#### 2. Download the OCaml source and navigate into the top-level directory:
  ```shell
  cd /<source_root>/
  git clone git://github.com/ocaml/ocaml.git
  cd ocaml
  git checkout 4.13.0
  ```

## Build and Install

#### 1. Configure the build by issuing this command:
  ```shell
  ./configure --enable-ocamltest
  ```

#### 2. Build the bytecode, native-code and fast versions of OCaml compilers:
  ```shell
  make
  ```

#### 3. Run the test suits (Optional):
  ```shell
  make tests
  ```

#### 4. Install the OCaml system:
  ```shell
  sudo make install
  ```
#### 5. Validate installation (Optional):
  ```shell
  ocaml --version
  ```
  The output should be:
  ```shell
  The OCaml toplevel, version 4.13.0
  ```
  
# References
 - http://ocaml.org
 - http://caml.inria.fr/ocaml/release.en.html
 - https://ocaml.org/releases/4.13/notes/INSTALL.adoc
