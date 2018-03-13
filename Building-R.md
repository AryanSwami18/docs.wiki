# Building R

Below versions of R are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 16.04 has `3.2.3`
* Ubuntu 17.04 has `3.3.2`
* Ubuntu 17.10 has `3.4.2`

The instructions provided below specify the steps to build R version 3.4.3 on Linux on IBM Z for following distributions:
*	RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
*	SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
*	Ubuntu (16.04, 17.04, 17.10)

_**General Notes:**_
* _When following the steps low please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing R

#### 1.1) Install dependencies

  * RHEL 6.9

    * With IBM JDK: 

        ```shell
        sudo yum install wget tar make rpm-build.s390x help2man git ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel xdg-utils pango-devel tcl-devel tk-devel texinfo gcc-gfortran libXt-devel  perl-Text-Unidecode.noarch java-1.8.0-ibm
        ```

    * With AdoptOpenJDK 9: 

        ```shell  
        sudo yum install wget tar make rpm-build help2man git ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel  xdg-utils pango-devel tcl-devel tk-devel  texinfo gcc-gfortran libXt-devel  perl-Text-Unidecode.noarch 
        ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux).


  * RHEL (7.1, 7.2, 7.3, 7.4)  

    * With IBM JDK:

      ```shell
      sudo yum install wget tar make rpm-build.s390x help2man zlib-devel xz-devel ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel  texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel perl-macros texinfo gcc-gfortran libXt-devel perl-Text-Unidecode.noarch bzip2-devel pcre-devel java-1.8.0-ibm-devel java-atk-wrapper.s390x javapackages-tools.noarch
      ```

    * With OpenJDK:

      ```shell
      sudo yum install wget tar make rpm-build.s390x help2man zlib-devel xz-devel ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel fdupes texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel xorg-x11-devel perl-macros texinfo gcc-gfortran libXt-devel java-1.8.0-openjdk-devel perl-Text-Unidecode.noarch bzip2-devel pcre-devel
      ```

    * With AdoptOpenJDK 9: 

        ```shell  
        sudo yum install wget tar make rpm-build help2man zlib-devel xz-devel ncurses-devel cairo-devel gcc-c++ libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel fdupes texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel xorg-x11-devel perl-macros texinfo gcc-gfortran libXt-devel  perl-Text-Unidecode.noarch bzip2-devel pcre-devel
        ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux).

  * SLES 11 SP4

    * With IBM JDK:

      ```shell
      sudo zypper install wget tar help2man ncurses-devel zlib-devel make cairo-devel gcc-c++ libjpeg-devel libpng-devel libtiff-devel readline-devel fdupes xdg-utils pango-devel tcl-devel tk-devel xorg-x11-devel texinfo posix_cc posix_cc-debuginfo posix_cc-debugsource git php53-posix man-pages-posix glibc-locale wget-openssl1 curl-openssl1
      sudo zypper install gcc45-fortran
      sudo ln -fs /usr/bin/gfortran-4.5 /usr/bin/gfortran
      sudo mkdir -p $HOME/packages/lib
      sudo cp /usr/lib64/gcc/s390x-suse-linux/4.5/libgfortran* $HOME/packages/lib/ 
      ````
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/). 

    * With AdoptOpenJDK 9: 

      ```shell
      sudo zypper install wget tar help2man ncurses-devel zlib-devel make cairo-devel gcc-c++ libjpeg-devel libpng-devel libtiff-devel readline-devel fdupes xdg-utils pango-devel tcl-devel tk-devel xorg-x11-devel texinfo posix_cc posix_cc-debuginfo posix_cc-debugsource git php53-posix man-pages-posix glibc-locale wget-openssl1 curl-openssl1
      sudo zypper install gcc45-fortran
      sudo ln -fs /usr/bin/gfortran-4.5 /usr/bin/gfortran
      sudo mkdir -p $HOME/packages/lib
      sudo cp /usr/lib64/gcc/s390x-suse-linux/4.5/libgfortran* $HOME/packages/lib/ 
      ````
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux).

 * SLES 12 

    * With IBM JDK:

      ```shell
      sudo zypper install wget tar rpm-build help2man zlib-devel xz-devel ncurses-devel make cairo-devel gcc-c++ gcc-fortran libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel fdupes texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel xorg-x11-devel perl-macros texinfo 
      ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/). 


    * With AdoptOpenJDK 9: 

        ```shell  
        sudo zypper install wget tar rpm-build help2man zlib-devel xz-devel ncurses-devel make cairo-devel gcc-c++ gcc-fortran libcurl-devel libjpeg-devel libpng-devel libtiff-devel readline-devel fdupes texlive-helvetic texlive-metafont texlive-psnfss texlive-times xdg-utils pango-devel tcl-devel tk-devel xorg-x11-devel perl-macros texinfo  
        ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux).

  * SLES (12 SP1, 12 SP2, 12 SP3)  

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
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux).

  * Ubuntu (16.04, 17.04, 17.10)  

    * With IBM JDK:

      ```shell
      sudo apt-get update
      sudo apt-get install wget tar gcc g++ ratfor gfortran-4.7 gfortran-4.8 libx11-dev make r-base libcurl4-openssl-dev locales
      ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/). 

    * With OpenJDK:

      ```shell
      sudo apt-get update
      sudo apt-get install wget tar gcc g++ ratfor gfortran-4.7 gfortran-4.8 libx11-dev make r-base openjdk-8-jdk libcurl4-openssl-dev locales
      ```
    * With AdoptOpenJDK 9: 

        ```shell  
        sudo apt-get update
        sudo apt-get install wget tar gcc g++ ratfor gfortran-4.8 libx11-dev make r-base libcurl4-openssl-dev locales
        ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux).

#### 1.2) Set Environment Variables
      
   ```shell  
   export JAVA_HOME=<path to java>
   export PATH=$JAVA_HOME/bin:$PATH
   ``` 

  * Set other variables (for RHEL 6.9 and SLES 11 SP4)
    ```bash
    export PATH=$HOME/packages/bin:$PATH
    export LD_LIBRARY_PATH=$HOME/packages/lib:$LD_LIBRARY_PATH
    export CFLAGS="-I$HOME/packages/include"
    export LDFLAGS="-L$HOME/packages/lib"
    ```
    _**Note:** Make sure `/usr/local/bin` and `/sbin` are available in `PATH` environment variable._

#### 1.3) Install other dependencies (for RHEL 6.9 and SLES 11 SP4)

  * Build and install zlib   (Only for RHEL 6.9)
    ```bash
    cd /<source_root>/
    wget https://sourceforge.net/projects/libpng/files/zlib/1.2.8/zlib-1.2.8.tar.gz/download
    tar xzvf download 
    cd zlib-1.2.8
    ./configure && make && sudo make install
    ```

  * Build and install bzip
    ```bash
    cd /<source_root>/
    wget http://www.bzip.org/1.0.6/bzip2-1.0.6.tar.gz
    tar xzvf bzip2-1.0.6.tar.gz
    cd bzip2-1.0.6
    make && sudo make install
    ```

  * Build and install XZ Utils
    ```bash
    cd /<source_root>/
    wget https://distfiles.macports.org/xz/xz-5.2.2.tar.bz2
    tar xjvf xz-5.2.2.tar.bz2
    cd xz-5.2.2
    ./configure --prefix=$HOME/packages
    make -j3 && sudo make install
    ```

  * Build and install PCRE
    ```bash
    cd /<source_root>/
    wget ftp://ftp.csx.cam.ac.uk/pub/software/programming/pcre/pcre-8.40.tar.gz
    tar xzvf pcre-8.40.tar.gz
    cd pcre-8.40
    ./configure --enable-utf8 --prefix=$HOME/packages
    make && sudo make install
    ```

  * Build and install OpenSSL
    ```bash
    cd /<source_root>/
    git clone git://github.com/openssl/openssl.git
    cd openssl && git checkout OpenSSL_1_1_0e
    ./config enable-shared && sudo make depend && make && sudo make install
    sudo ln -sf /usr/local/ssl/bin/openssl `which openssl`
    export LD_LIBRARY_PATH=<source_root>/openssl:$LD_LIBRARY_PATH
    sudo ldconfig
    ```

  * Build and install curl
    ```bash
    cd /<source_root>/
    wget http://curl.askapache.com/download/curl-7.54.0.tar.gz
    tar xzvf curl-7.54.0.tar.gz
    cd curl-7.54.0
    LDFLAGS=-R/usr/local/ssl/lib ./configure --with-ssl && make && sudo make install
    export LD_LIBRARY_PATH=/<source_root>/curl-7.54.0/lib/.libs:$LD_LIBRARY_PATH
    sudo ldconfig
    ```
    _**Note:** Sometimes you might encounter SSL certificate issue while downloading curl tar file. You can use alternate file from the [mirror server](https://curl.haxx.se/latest.cgi?curl=tar.gz&all=yes)._

#### 1.4) Download R source code

  ```bash
  cd /<source_root>/
  wget https://cran.r-project.org/src/base/R-3/R-3.4.3.tar.gz
  tar zxvf R-3.4.3.tar.gz
  ```

#### 1.5) Build and Install R

  ```bash
  cd /<source_root>/R-3.4.3
  ./configure --with-x=no
  make
  sudo make install
  ```

## Step 2: Testing(Optional)

#### 2.1) Execute test cases

  * For RHEL (7.1, 7.2, 7.3, 7.4) and SLES (12, 12 SP1, 12 SP2, 12 SP3)
    ```bash
    export LANG="en_US.UTF-8"
    make check
    ```

  * For RHEL 6.9 and SLES 11 SP4
	```bash
	export LANG="en_US.UTF-8"
	export TZ=CET
	make check
	```
	
  * For Ubuntu (16.04, 17.04, 17.10)
    ```bash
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
