## Building MySQL 5.x

Below versions of MySQL are available in respective distributions at the time creation of these build instructions:

*   RHEL 6.10 has `5.1.73`
*	Ubuntu (16.04, 18.04) has `5.7.27`

The instructions provided below specify the steps to build MySQL version 5.7.28 on Linux on IBM Z for the following distributions:
*	RHEL (6.10, 7.5, 7.6, 7.7)
*	SLES (12 SP4)
*   Ubuntu (16.04, 18.04)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building MySQL

### Step 1: Build using script

If you want to build MySQL using manual steps, go to Step 2.

Use the following commands to build MySQL using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MySQL). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MySQL/5.7.28/build_mysql.sh
# Build MySQL
bash build_mysql.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.


### Step 2: Install the dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL 6.10
    ```shell
    sudo yum install -y autoconf automake bison bzip2 cmake gcc gcc-c++ git gzip hostname libtool make ncurses-devel openssl openssl-devel tar wget zlib-devel
    ```
    
    *   Install GCC 4.9.4
        ```
        cd $SOURCE_ROOT
        wget http://ftp.gnu.org/gnu/gcc/gcc-4.9.4/gcc-4.9.4.tar.gz
        tar xzf gcc-4.9.4.tar.gz
        cd gcc-4.9.4/
        ./contrib/download_prerequisites
        mkdir build
        cd build/
        ../configure --enable-shared --disable-multilib --enable-threads=posix --with-system-zlib --enable-languages=c,c++
        make
        sudo make install
        sudo cp /usr/local/lib64/libstdc* /usr/lib64/
        ```
        ```
        export PATH=/usr/local/bin:$PATH
        export LD_LIBRARY_PATH=/usr/local/lib64:$LD_LIBRARY_PATH
        ```
    
    *   Build OpenSSL 1.0.2
        ```
        cd $SOURCE_ROOT
        git clone git://github.com/openssl/openssl.git
        cd openssl
        git checkout OpenSSL_1_0_2l
        ./config --prefix=/usr --openssldir=/usr/local/openssl shared
        make
        sudo make install
        ```

*   RHEL (7.5, 7.6, 7.7)
    ```shell
    sudo yum install -y bison cmake gcc gcc-c++ git hostname make ncurses-devel openssl openssl-devel
    ```

*   SLES (12 SP4)
    ```shell
    sudo zypper install -y bison cmake gawk gcc gcc-c++ git libopenssl-devel make ncurses-devel
    ```

*   Ubuntu (16.04,18.04)
    ```shell
    sudo apt-get update
    sudo apt-get install -y bison cmake gcc g++ git libncurses-dev libssl-dev hostname openssl make pkg-config
    ```

### Step 3: Product Build - MySQL

#### 3.1) Download the MySQL source code from Github
     
```shell
cd $SOURCE_ROOT
git clone git://github.com/mysql/mysql-server.git
cd mysql-server
git checkout mysql-5.7.28
mkdir build
cd build
```

#### 3.2) Configure MySQL

*   RHEL 6.10
    ```shell
    cmake .. -DCMAKE_C_COMPILER=/usr/local/bin/gcc -DCMAKE_CXX_COMPILER=/usr/local/bin/g++ -DDOWNLOAD_BOOST=1 -DWITH_BOOST=. -DWITH_SSL=system
    ```

*   RHEL (7.5, 7.6, 7.7), SLES (12 SP4) and Ubuntu (16.04,18.04)
    ```shell
    cmake .. -DDOWNLOAD_BOOST=1 -DWITH_BOOST=. -DWITH_SSL=system
    ```
    **Note:** For more MySQL source configuration options, please visit their official [guide](https://dev.mysql.com/doc/refman/5.7/en/source-configuration-options.html).

#### 3.3) Build and install MySQL

```
make
sudo make install
```

#### 3.4) _[Optional]_ Run unit tests

The testing should take only a few seconds.

```shell
make test
```

### Step 4: Postinstallation Setup _[Optional]_ 

Refer to this [guide](https://dev.mysql.com/doc/refman/5.7/en/postinstallation.html) for the Postinstallation Setup and Testing overview.

_[Optional]_ Clean up

```shell
cd $SOURCE_ROOT
rm -rf mysql-server
```

### References:
[https://dev.mysql.com/doc/refman/5.7/en/](https://dev.mysql.com/doc/refman/5.7/en/) - MySQL 5.7 Reference Manual  
[https://dev.mysql.com/doc/refman/5.7/en/source-installation.html](https://dev.mysql.com/doc/refman/5.7/en/source-installation.html) - Installing MySQL from Source
