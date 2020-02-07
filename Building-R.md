# Building R

Below versions of R are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 16.04 has `3.2.3`
* Ubuntu 18.04 has `3.4.4-1`

The instructions provided below specify the steps to build [R](https://cran.r-project.org/) version 3.6.1 on Linux on IBM Z for following distributions:
*	RHEL (7.5, 7.6, 8.0)
*	SLES (12 SP4)
*	Ubuntu (16.04, 18.04)

_**General Notes:**_
* _When following the steps low please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing R

#### 1.1) Install dependencies


  * RHEL (7.5, 7.6)  

    * With IBM JDK:

      ```shell
      sudo yum install wget tar make rpm-build.s390x help2man zlib-devel xz-devel ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel  texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel perl-macros texinfo gcc-gfortran libXt-devel perl-Text-Unidecode.noarch bzip2-devel pcre-devel java-1.8.0-ibm-devel java-atk-wrapper.s390x javapackages-tools.noarch
      ```

    * With OpenJDK:

      ```shell
      sudo yum install wget tar make rpm-build.s390x help2man zlib-devel xz-devel ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel perl-macros texinfo gcc-gfortran libXt-devel java-1.8.0-openjdk-devel perl-Text-Unidecode.noarch bzip2-devel pcre-devel
      ```

    * With AdoptOpenJDK 9:

        ```shell  
        sudo yum install wget tar make rpm-build help2man zlib-devel xz-devel ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel perl-macros texinfo gcc-gfortran libXt-devel  perl-Text-Unidecode.noarch bzip2-devel pcre-devel
        ```
      * Download and install AdoptOpenJDK 9 (With Hotspot) from [here](https://adoptopenjdk.net/nightly.html?variant=openjdk9).

  * RHEL (8.0)  

    * Install help2man
		```bash
		export SOURCE_ROOT=/<source_root>
		cd $SOURCE_ROOT
		wget https://ftp.gnu.org/gnu/help2man/help2man-1.43.3.tar.gz 
		tar -xvzf help2man-1.43.3.tar.gz 
		cd help2man-1.43.3 
		./configure 
		make 
		sudo make install 
		```


    * With IBM JDK:

      ```shell
      sudo yum install -y gcc wget unzip tar make rpm-build.s390x  zlib-devel xz-devel ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel  texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel perl-macros info gcc-gfortran libXt-devel perl-Text-Unidecode.noarch bzip2-devel pcre-devel java-atk-wrapper.s390x javapackages-tools.noarch
	  ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).
      
    * With OpenJDK:

      ```shell
      sudo yum install -y gcc wget tar make rpm-build.s390x zlib-devel xz-devel ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel perl-macros info gcc-gfortran libXt-devel java-1.8.0-openjdk-devel perl-Text-Unidecode.noarch bzip2-devel pcre-devel
      ```

    * With AdoptOpenJDK 9:

        ```shell  
        sudo yum install -y gcc wget tar make rpm-build zlib-devel xz-devel ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel perl-macros info gcc-gfortran libXt-devel  perl-Text-Unidecode.noarch bzip2-devel pcre-devel
        ```
      * Download and install AdoptOpenJDK 9 (With Hotspot) from [here](https://adoptopenjdk.net/nightly.html?variant=openjdk9).

  * SLES (12 SP4)

    * With IBM JDK:

      ```shell
      sudo zypper install wget tar rpm-build help2man zlib-devel xz-devel ncurses-devel make cairo-devel gcc-c++ gcc-fortran libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel fdupes texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel xorg-x11-devel perl-macros texinfo java-1_8_0-ibm-devel
      ```

    * With OpenJDK:

      ```shell
      sudo zypper install wget tar rpm-build help2man zlib-devel xz-devel ncurses-devel make cairo-devel gcc-c++ gcc-fortran libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel fdupes texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel xorg-x11-devel perl-macros texinfo java-1_8_0-openjdk-devel
      ```

    * With AdoptOpenJDK 9:

      ```shell  
      sudo zypper install wget tar rpm-build help2man zlib-devel xz-devel ncurses-devel make cairo-devel gcc-c++ gcc-fortran libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel fdupes texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel xorg-x11-devel perl-macros texinfo  
      ```
      * Download and install AdoptOpenJDK 9 (With Hotspot) from [here](https://adoptopenjdk.net/nightly.html?variant=openjdk9).

  * Ubuntu (16.04, 18.04)  

    * With IBM JDK:

      ```shell
      sudo apt-get update
      sudo apt-get install wget tar gcc g++ ratfor gfortran-4.8 libx11-dev make r-base libcurl4-openssl-dev locales
      ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).

    * With OpenJDK:

      ```shell
      sudo apt-get update
      sudo apt-get install wget tar gcc g++ ratfor gfortran-4.8 libx11-dev make r-base openjdk-8-jdk libcurl4-openssl-dev locales
      ```
    * With AdoptOpenJDK 9:

        ```shell  
        sudo apt-get update
        sudo apt-get install wget tar gcc g++ ratfor gfortran-4.8 libx11-dev make r-base libcurl4-openssl-dev locales
        ```
      * Download and install AdoptOpenJDK 9 (With Hotspot) from [here](https://adoptopenjdk.net/nightly.html?variant=openjdk9).

  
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
  wget https://cran.r-project.org/src/base/R-3/R-3.6.1.tar.gz
  tar zxvf R-3.6.1.tar.gz
  ```

#### 1.4) Build and Install R

  ```bash
  cd $SOURCE_ROOT
  mkdir build && cd build
  ../R-3.6.1/configure --with-x=no
  make
  sudo make install
  ```

## Step 2: Testing(Optional)

#### 2.1) Execute test cases

  * For RHEL (7.5, 7.6, 8.0)
    ```bash
    yum install -y texlive.s390x
    export LANG="en_US.UTF-8"
    make check
    ```

  * For SLES (12 SP4)
    ```bash
    sudo zypper install -y texlive-courier texlive-dvips
    export LANG="en_US.UTF-8"
    make check
    ```

  * For Ubuntu (16.04, 18.04)
    ```bash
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
