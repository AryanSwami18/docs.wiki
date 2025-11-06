# Building Doxygen

Below versions of Doxygen are available in respective distributions at the time of creation of these build instructions:

* RHEL 8.10 has `1.8.14`
* RHEL (9.4, 9.6) have `1.9.1`
* SLES (15 SP6, 15 SP7) have `1.8.14`
* Ubuntu 22.04 has `1.9.1`
* Ubuntu (24.04, 25.04) have `1.9.8`

The instructions provided below specify the steps to build [Doxygen](https://doxygen.nl/) version 1.15.0 on Linux on IBM Z for

* RHEL (8.10, 9.4, 9.6, 10.0)
* SLES (15 SP6, 15 SP7)
* Ubuntu (22.04, 24.04, 25.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build and Install Doxygen

### 1.1. Build using script

   If you want to build doxygen using manual steps, go to STEP 1.2.

   Use the following commands to build doxygen using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Doxygen/). Please make sure you have wget installed.

   ```
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Doxygen/1.15.0/build_doxygen.sh

   # Build doxygen
   bash build_doxygen.sh [Provide -t option for executing build with tests]
   ```

In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### 1.2. Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```
  * RHEL (8.10, 9.4, 9.6)
    ```sh
    sudo yum install -y git flex bison wget unzip gcc gcc-c++ python3 make qt5-devel texlive diffutils openssl-devel cmake
    ```

  * RHEL 10.0
    ```sh
    sudo yum install -y qt5-qtbase-devel qt5-qtsvg-devel git flex bison wget unzip gcc gcc-c++ python3 make texlive diffutils openssl-devel cmake
    ```

  * SLES (15 SP6, 15 SP7)
    ```sh
    sudo zypper install -y git flex bison wget tar unzip gcc gcc-c++ libxml2-devel glibc-locale texlive-bibtex-bin libqt5-qtsvg-devel make libqt5-qtbase-devel cmake openssl-devel
    ```
    
  * Ubuntu (22.04, 24.04, 25.04)
    ```sh
    sudo apt-get update
    sudo apt-get install -y git flex bison wget unzip python-is-python3 qtbase5-dev qtchooser libqt5svg5-dev qt5-qmake qtbase5-dev-tools build-essential libxml2-utils cmake texlive-latex-extra texlive-full
    ```

### 1.3. Download source code
  ```sh
  cd $SOURCE_ROOT
  git clone -b Release_1_15_0 https://github.com/doxygen/doxygen.git
  ```

### 1.4. Create a build directory
  ```sh
  cd $SOURCE_ROOT/doxygen
  mkdir build
  ```

### 1.5. Build and install
  ```sh
  cd $SOURCE_ROOT/doxygen/build
  cmake -G "Unix Makefiles" -Dbuild_doc=ON -Dbuild_wizard=YES ..
  make
  ```

* Download manual and install
  ```sh
  wget https://github.com/doxygen/doxygen/releases/download/Release_1_15_0/doxygen_manual-1.15.0.pdf.zip
  unzip doxygen_manual-1.15.0.pdf.zip
  mkdir -p latex
  mv doxygen_manual-1.15.0.pdf latex/doxygen_manual.pdf
  sudo make install
  ```

## 2. Run the functional test suite (Optional)
  ```sh
  cd $SOURCE_ROOT/doxygen/build
  sudo make tests
  ```

## 3. Verify Doxygen
  ```sh
  doxygen -v
  ```
## References:
- https://github.com/doxygen/doxygen
