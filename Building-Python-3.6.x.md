# Building Python 3.6.x

Below versions of Python are available in respective distributions at the time of creation of these build instructions:
* SLES (12, 12 SP1, 12 SP2) have `3.4.5`
* SLES 12 SP3 has `3.4.6`
* Ubuntu 16.04 has `3.5.1`
* Ubuntu 17.04 has `3.5.3`
* Ubuntu 17.10 has `3.6.3`

The instructions provided below specify the steps to build Python version 3.6.4 on Linux on IBM Z for following distributions:
* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
* SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.04, 17.10)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and installing Python 3.6.x

#### 1.1) Install dependencies

* RHEL 6.9
  ```bash
  sudo yum install gcc gcc-c++ make ncurses patch xz xz-devel wget tar zlib zlib-devel
  ```

* RHEL (7.1, 7.2, 7.3, 7.4)
  ```bash
  sudo yum install gcc gcc-c++ make ncurses patch wget tar zlib zlib-devel
  ```

* SLES 11 SP4
  ```bash
  sudo zypper install gcc gcc-c++ make ncurses patch zlib-devel wget tar xz awk netcfg wget-openssl1 curl-openssl1 libtool automake autoconf
  ```
    *  Build OpenSSL
       ```bash	
		cd /source_root/
		git clone git://github.com/openssl/openssl.git
		cd openssl
		git checkout OpenSSL_1_0_2l	 
		./config --prefix=/usr --openssldir=/usr/local/openssl shared
		make
		sudo make install
         ```
    *  Build curl
       ```bash	
		cd /source_root/
		git clone git://github.com/curl/curl.git
		cd curl
		git checkout curl-7_52_1
		./buildconf 
		./configure --prefix=/usr/local --with-ssl --disable-shared
		make && sudo make install
		export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib64
		export PATH=/usr/local/bin:$PATH
         ```
    *  Generate ca-bundle.crt for curl
       ```bash	
		echo insecure >> $HOME/.curlrc
		wget https://raw.githubusercontent.com/curl/curl/curl-7_53_0/lib/mk-ca-bundle.pl
		perl mk-ca-bundle.pl -k
		export SSL_CERT_FILE=`pwd`/ca-bundle.crt
		rm  $HOME/.curlrc
         ```
    *  Set the Environment variables
	   ```bash
	    export LDFLAGS="-L/usr/local/lib/"
        export LD_LIBRARY_PATH="/usr/local/lib/"
        export CPPFLAGS="-I/usr/local/include -I/usr/local/include/openssl"
		 ```
	

* SLES (12, 12 SP1, 12 SP2, 12 SP3)
  ```bash
  sudo zypper install gcc gcc-c++ make ncurses patch wget tar zlib-devel
  ```

* Ubuntu (16.04, 17.04, 17.10)
  ```bash
  sudo apt-get update
  sudo apt-get install gcc g++ make libncurses5-dev libreadline6-dev libssl-dev libgdbm-dev libc6-dev libsqlite3-dev libbz2-dev xz-utils patch wget tar 
  ```

#### 1.2) Download source code
```bash
cd /<source_root>/
wget https://www.python.org/ftp/python/3.6.4/Python-3.6.4.tar.xz
tar -xvf Python-3.6.4.tar.xz
```

#### 1.3) Configure the build
Skipping the prefix will result in installing Python in default location `/usr/local`.
```bash
cd /<source_root>/Python-3.6.4
./configure --prefix=<build-location> --exec-prefix=<build-location>
```
For instance,
```bash
cd /<source_root>/Python-3.6.4
./configure --prefix=/usr/local --exec-prefix=/usr/local
```

#### 1.4) Build the source
```bash
cd /<source_root>/Python-3.6.4
make
```

#### 1.5) Install the binaries
```bash
cd /<source_root>/Python-3.6.4
sudo make install
```

## Step 2: Testing (Optional)
#### 2.1) Run the functional verification test suites
```bash
cd /<source_root>/Python-3.6.4
make test
```

#### 2.2) Make verbose test suite
```bash
cd /<source_root>/Python-3.6.4
./python Lib/test/regrtest.py -v test_<suite_name>
```
For instance,
```bash
cd /<source_root>/Python-3.6.4
./python Lib/test/regrtest.py -v test_posix
```

## References:
[Release notes for Python 3.6.4](https://www.python.org/downloads/release/python-364/)
