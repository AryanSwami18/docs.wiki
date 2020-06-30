# Building R

Below versions of R are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 16.04 has `3.2.3`
* Ubuntu 18.04 has `3.4.4`
* Ubuntu 20.04 has `3.6.3`
* SLES 12 SP5 and 15 SP1  has `3.2.5`

The instructions provided below specify the steps to build [R](https://cran.r-project.org/) version 4.0.1 on Linux on IBM Z for following distributions:
*	RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*	SLES (12 SP5, 15 SP1)
*	Ubuntu (16.04, 18.04, 20.04)

_**General Notes:**_
* _When following the steps low please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install R

#### 1.1) Install dependencies


  * RHEL (7.6, 7.7, 7.8, 8.1, 8.2)  

    * With OpenJDK:	
       ```shell
    	 sudo yum install -y gcc wget tar make rpm-build zlib-devel xz-devel ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel perl-macros info gcc-gfortran libXt-devel  perl-Text-Unidecode.noarch bzip2-devel pcre-devel help2man procps which  java-11-openjdk java-11-openjdk-devel 
       ```
	
    * With AdoptOpenJDK 11:
       ```shell  
       sudo yum install -y gcc wget tar make rpm-build zlib-devel xz-devel ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel perl-macros info gcc-gfortran libXt-devel  perl-Text-Unidecode.noarch bzip2-devel pcre-devel help2man procps which 
        ```
      * Download and install AdoptOpenJDK 11 (With Hotspot and OpenJ9 - Normal Heap) from [here](https://adoptopenjdk.net/nightly.html?variant=openjdk11).

 
  * SLES (12 SP5, 15 SP1)

    * With OpenJDK

      ```shell  
      sudo zypper install -y wget tar rpm-build help2man zlib-devel xz-devel ncurses-devel make cairo-devel gcc-c++ gcc-fortran libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel fdupes texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel xorg-x11-devel perl-macros texinfo java-11-openjdk-devel
      ```

    * With AdoptOpenJDK 11:

      ```shell  
      sudo zypper install -y wget tar rpm-build help2man zlib-devel xz-devel ncurses-devel make cairo-devel gcc-c++ gcc-fortran libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel fdupes texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel xorg-x11-devel perl-macros texinfo  
      ```
      * Download and install AdoptOpenJDK 11 (With Hotspot and OpenJ9 - Normal Heap) from [here](https://adoptopenjdk.net/nightly.html?variant=openjdk11).
      
      

  * Ubuntu (16.04, 18.04, 20.04)  

    * With OpenJDK: (Ubuntu 18.04 & 20.04 only)
    
      ```shell
      sudo apt-get install -y wget tar gcc g++ ratfor gfortran libx11-dev make r-base libcurl4-openssl-dev locales openjdk-11-jdk
      ```
    * With AdoptOpenJDK 11:

        ```shell  
        sudo apt-get update
        sudo apt-get install -y wget tar gcc g++ ratfor gfortran libx11-dev make r-base libcurl4-openssl-dev locales
        ```
      * Download and install AdoptOpenJDK 11 (With Hotspot and OpenJ9 - Normal Heap) from [here](https://adoptopenjdk.net/nightly.html?variant=openjdk11).

    _**Note:** At the time of creating these instructions, R has been verified with AdoptOpenJDK 11 with Hotspot (`build 11.0.8+5`) and AdoptOpenJDK 11 with OpenJ9 (`build 11.0.8+7`)._


  
#### 1.2) Set Environment Variables

   ```shell  
   export JAVA_HOME=<path to java>
   export PATH=$JAVA_HOME/bin:$PATH
   ```
  _**Note:** Make sure `/usr/local/bin` and `/sbin` are available in `PATH` environment variable._

#### 1.3) Download R source code

  ```bash
  export SOURCE_ROOT=/<source_root>
  cd $SOURCE_ROOT
  wget https://cran.r-project.org/src/base/R-4/R-4.0.1.tar.gz
  tar zxvf R-4.0.1.tar.gz
  ```

#### 1.4) Build and Install R

  ```bash
  cd $SOURCE_ROOT
  mkdir build && cd build
  ../R-4.0.1/configure --with-x=no --with-pcre1
  make
  sudo make install
  ```

## Step 2: Testing(Optional)

#### 2.1) Execute test cases

  * For RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
    ```bash
    cd $SOURCE_ROOT/build
    yum install -y texlive.s390x
    export LANG="en_US.UTF-8"
    make check
    ```

  * For SLES (12 SP5, 15 SP1)
    ```bash
    cd $SOURCE_ROOT/build
    sudo zypper install -y texlive-courier texlive-dvips
    export LANG="en_US.UTF-8"
    make check
    ```

  * For Ubuntu (16.04, 18.04, 20.04)
    ```bash
    cd $SOURCE_ROOT/build
    sudo apt-get install -y texlive-latex-base texlive-latex-extra texlive-fonts-recommended texlive-fonts-extra
    sudo locale-gen "en_US.UTF-8"
    sudo locale-gen "en_GB.UTF-8"
    export LANG="en_US.UTF-8"
    make check
    ```

#### 2.2) Check for version of R-package installed

  ```bash
  echo "sessionInfo()" | R --save
  ```

## References
https://www.r-project.org/
