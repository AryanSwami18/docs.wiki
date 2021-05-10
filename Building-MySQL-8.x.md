## Building MySQL 8.x

Below versions of MySQL are available in respective distributions at the time creation of these build instructions:

*	RHEL (8.1, 8.2, 8.3) has `8.0.21`
*	Ubuntu 18.04 has `5.7.33` 
*	Ubuntu (20.04, 20.10) has `8.0.23`


The instructions provided below specify the steps to build MySQL version 8.0.23 on Linux on IBM Z for the following distributions:
*	RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
*	SLES (12 SP5, 15 SP2)
*	Ubuntu 18.04

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building MySQL

### Step 1: Build using script

If you want to build MySQL using manual steps, go to Step 2.

Use the following commands to build MySQL using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MySQL). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MySQL/8.0.23/build_mysql.sh
# Build MySQL
bash build_mysql.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.8, 7.9)
    ```shell
    sudo yum install -y bison bzip2 gcc gcc-c++ git hostname ncurses-devel openssl openssl-devel pkgconfig tar wget zlib-devel doxygen
    ```

    *   Install GCC 7.3.0
        ```
        cd $SOURCE_ROOT
        wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-7.3.0/gcc-7.3.0.tar.gz
        tar -xzf gcc-7.3.0.tar.gz
        cd gcc-7.3.0/
        ./contrib/download_prerequisites
        mkdir build
        cd build
        ../configure --enable-shared --disable-multilib --enable-threads=posix --with-system-zlib --enable-languages=c,c++
        make
        sudo make install
        sudo cp /usr/local/lib64/libstdc* /usr/lib64/
        ```

        Set the environment variable.
        ```shell
        export PATH=/usr/local/bin:$PATH
        export LD_LIBRARY_PATH=/usr/local/lib64:$LD_LIBRARY_PATH
        ```
        **Note:** You may need to set `LD_LIBRARY_PATH` if you plan on using superuser commands.


    *   Install CMake 3.5.2
        ```
        cd $SOURCE_ROOT
        wget https://cmake.org/files/v3.5/cmake-3.5.2.tar.gz
        tar -xzf cmake-3.5.2.tar.gz
        cd cmake-3.5.2
        ./bootstrap
        make
        sudo make install -e LD_LIBRARY_PATH=/usr/local/lib64/
        ```
		
*   RHEL (8.1, 8.2, 8.3)
    ```shell
    sudo yum install -y bison bzip2 gcc gcc-c++ git hostname ncurses-devel openssl openssl-devel pkgconfig tar wget zlib-devel doxygen cmake diffutils rpcgen make libtirpc-devel
    ```
	
*   SLES 12 SP5
    ```shell
    sudo zypper install -y cmake bison gcc gcc-c++ git ncurses-devel openssl openssl-devel pkg-config gawk doxygen tar
    ```

    *   Install GCC 7.3.0
        ```
        cd $SOURCE_ROOT
        wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-7.3.0/gcc-7.3.0.tar.gz
        tar -xzf gcc-7.3.0.tar.gz
        cd gcc-7.3.0/
        ./contrib/download_prerequisites
        mkdir build
        cd build
        ../configure --enable-shared --disable-multilib --enable-threads=posix --with-system-zlib --enable-languages=c,c++
        make
        sudo make install
        sudo cp /usr/local/lib64/libstdc* /usr/lib64/
        ```

        Set the environment variable.
        ```shell
        export PATH=/usr/local/bin:$PATH
        export LD_LIBRARY_PATH=/usr/local/lib64:$LD_LIBRARY_PATH
        ```

        Create Symbol Link with new version of GCC as follows:
        ```
        sudo ln -sf /usr/local/bin/gcc /usr/bin/gcc
        sudo ln -sf /usr/local/bin/g++ /usr/bin/g++
        sudo ln -sf /usr/bin/gcc /usr/bin/cc
        sudo ln -sf /usr/local/bin/g++ /usr/bin/c++
        ```
        **Note:** You may need to set `LD_LIBRARY_PATH` if you plan on using superuser commands.

*   SLES (15 SP1, 15 SP2)
    ```
    sudo zypper install -y cmake bison gcc gcc-c++ git hostname ncurses-devel openssl openssl-devel pkg-config gawk doxygen
    ```

*   Ubuntu 18.04
    ```
    sudo apt-get update
    sudo apt-get install -y bison cmake gcc g++ git hostname libncurses-dev libssl-dev make openssl pkg-config doxygen
    ```

### Step 3: Product Build - MySQL

#### 3.1) Download the MySQL source code

```shell
cd $SOURCE_ROOT
git clone git://github.com/mysql/mysql-server.git
cd mysql-server
git checkout mysql-8.0.23
mkdir build
cd build
wget https://boostorg.jfrog.io/artifactory/main/release/1.73.0/source/boost_1_73_0.tar.bz2 -O boost_1_73_0.tar.gz
```  

#### 3.2) Configure, build and install MySQL

*   RHEL (7.x)
    ```shell
    cmake .. -DDOWNLOAD_BOOST=0 -DWITH_BOOST=. -DWITH_SSL=system -DCMAKE_C_COMPILER=/usr/local/bin/gcc -DCMAKE_CXX_COMPILER=/usr/local/bin/g++
    make
    sudo make install -e LD_LIBRARY_PATH=/usr/local/lib64/  
    ```
	
*   RHEL (8.1, 8.2, 8.3)
    ```shell
    
	cmake .. -DDOWNLOAD_BOOST=0 -DWITH_BOOST=. -DWITH_SSL=system -DCMAKE_C_COMPILER=/usr/bin/gcc -DCMAKE_CXX_COMPILER=/usr/bin/g++
    make
	sudo make install
    ```

*   SLES and Ubuntu
    ```
    cmake .. -DDOWNLOAD_BOOST=0 -DWITH_BOOST=. -DWITH_SSL=system
    make
    sudo make install
    ```
    **Note:** For more MySQL source configuration options, please visit their official [guide](https://dev.mysql.com/doc/refman/8.0/en/source-configuration-options.html).

#### 3.3) _[Optional]_ Run unit tests

The testing should take only a few seconds.

```
make test
```

### Step 4: Post installation Setup and Testing (Optional)

Refer to this [guide](https://dev.mysql.com/doc/refman/8.0/en/postinstallation.html) for the Postinstallation Setup and Testing overview.

### References:

[https://dev.mysql.com/doc/refman/8.0/en/](https://dev.mysql.com/doc/refman/8.0/en/) - MySQL 8.0 Reference Manual  
[https://dev.mysql.com/doc/refman/8.0/en/source-installation.html](https://dev.mysql.com/doc/refman/8.0/en/source-installation.html) - Installing MySQL from Source
