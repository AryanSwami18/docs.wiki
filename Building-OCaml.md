## Building OCaml

Below versions of OCaml are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.1, 7.2, 7.3, 7.4) have `4.01.0`
*    SLES 11 SP4 has `4.02.1`
*    SLES (12, 12 SP1)  have `4.02.3`
*    SLES (12 SP2, 12 SP3)  have `4.03.0`
*    Ubuntu (16.04, 17.04) have `4.02.3`

[OCaml](http://ocaml.org) is a popular object-oriented functional programming language. The OCaml system contains an interpreter as well as a compiler (that compiles OCaml source to machine code). The instructions provided below specify the steps to build OCaml 4.06.0 on Linux on IBM Z for following distributions:
*    RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
*    SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
*    Ubuntu (16.04, 17.04)

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


## Pre-requisites

#### 1. Ensure that GCC and GNU make are installed and up to date:

* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
  ```shell
  sudo yum install gcc make git
  ```

* SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3) 
  ```shell
  sudo zypper install gcc make git awk
  ```

* Ubuntu (16.04, 17.04)
  ```shell
  sudo apt-get update
  sudo apt-get install gcc make git
  ```

#### 2. Download the OCaml source and navigate into the top-level directory:
  ```shell
  git clone https://github.com/ocaml/ocaml.git
  cd ocaml
  git checkout 4.06.0
  ```

## Building and Installation

#### 1. Configure the build by issuing this command:
  ```shell
  ./configure
  ```

#### 2. Build the OCaml bytecode compiler:
  ```shell
  make world
  ```

#### 3. Build the native-code compiler, then use it to compile fast versions of the OCaml compilers:
  ```shell
  make opt
  make opt.opt
  ```

#### 4. Install the OCaml system:
  ```shell
  umask 022
  sudo make install
  ```
  
# References  
  http://ocaml.org  
  http://caml.inria.fr/ocaml/release.en.html