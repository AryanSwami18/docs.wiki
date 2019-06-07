# Building v8 3.14/3.28

The instructions provided below specify the steps to build V8 JavaScript engine Versions 3.14 and 3.28 on on Linux on IBM Z for following distributions:
*    RHEL (6.10, 7.4, 7.5, 7.6)
*    SLES (12 SP3)
*    Ubuntu (16.04, 18.04)

More information on the V8 JavaScript engine is available at [the V8 website](https://developers.google.com/v8/intro) and the source code for the Z Systems port can be obtained from [GitHub](https://github.com/andrewlow/v8z).

_**General Notes:**_

- When following the steps below, please use a standard permission user unless otherwise specified.

- A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you would like to place it.

## Step 1: Install dependencies

#### 1.1) Issue the following commands to install pre-built dependencies

  * RHEL (6.10, 7.4, 7.5, 7.6)
    ```shell
    sudo yum install git subversion make gcc-c++ tar wget
    ```

  * SLES (12 SP3)
    ```shell
    sudo zypper install git subversion make gcc-c++ tar wget python-xml python-pyOpenSSL
    ```

  * Ubuntu 16.04
    ```shell
	sudo apt-get update
    sudo apt-get install git subversion make tar wget gcc g++ python
    ```    

  * Ubuntu 18.04
    ```shell
    sudo apt-get update
    sudo apt-get install -y git subversion make tar wget gcc g++ python
    sudo apt-get install -y gcc-5 g++-5
    sudo rm -rf /usr/bin/gcc /usr/bin/g++ /usr/bin/cc
    sudo ln -s /usr/bin/gcc-5 /usr/bin/gcc
    sudo ln -s /usr/bin/g++-5 /usr/bin/g++
    sudo ln -s /usr/bin/gcc /usr/bin/cc
    ```  

#### 1.2)  Other dependencies for V8 3.28 only

   * Clone depot_tools from the Chromium project, as it contains a number of tools needed to build V8 3.28 
     ```shell
     cd /<source_root>/
     git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
     export PATH=$(pwd)/depot_tools:$PATH
     export VPYTHON_BYPASS="manually managed python not supported by chrome operations"
     ``` 

   * Install Python 2.7.11 **(RHEL 6.10 only)** 
       1. Issue the following commands to obtain pre-built dependencies

          **(For RHEL 6.10)**
          ```shell
          sudo yum install ncurses-devel patch zlib-devel bzip2-devel xz openssl-devel
          ```

       2. Download the Python source code

          ```shell
          cd /<source_root>/
          wget https://www.python.org/ftp/python/2.7.11/Python-2.7.11.tar.xz
          tar -xvf Python-2.7.11.tar.xz
          ```

       3. Configure Python

          ```shell
          cd /<source_root>/Python-2.7.11
          ./configure --prefix=/usr/local --exec-prefix=/usr/local
          ```

       4. Build and install Python

            ```shell
            make
            sudo make install
            ```

       5. **(Optional)** Verify the Python installation.

            The below command should display the version of Python that has been built, i.e. "Python 2.7.11"

            ```shell
            python --version
            ```

   * Install git 2.2.1 **( RHEL 6.10 only)**     

        depot-tools requires a later version of git than that which is available through yum install. This can be achieved by  building a suitable version of git from source, as follows:

       1. Issue the following command to obtain additional pre-built dependencies

           ```shell
           sudo yum install autoconf perl-devel
           ```

       2. Download the git source code

           ```shell
           cd /<source_root>/
           wget https://github.com/git/git/archive/v2.2.1.tar.gz
           tar -xf v2.2.1.tar.gz
           ```

       3. Build and install git
 
           ```shell
           cd /<source_root>/git-2.2.1
           make configure
           ./configure --prefix=/usr --without-tcltk
           make NO_GETTEXT=1
           sudo make install NO_GETTEXT=1
           ```

       4. **(Optional)** Verify the git installation 

           The below command should display the version of git that has been built, i.e. "git version 2.2.1"   

           ```shell
           git --version
           ```

## Step 2: Building V8

1. Obtain the V8 source code

    ```shell
    cd /<source_root>/
    git clone git://github.com/ibmruntimes/v8z
    cd v8z
    ```

2. Select the version to be built

   (For 3.28)
    
    ```shell
    git checkout 3.28-s390
    ```
     
   (For 3.14)
    
    ```shell
    git checkout 3.14-s390
    ```
 
3. Fetch source code for dependent libraries

    ```shell
    make dependencies
    ```
    _**Note:** (For SLES 12 SP3 Only) If you get the below error for this step, Ignore it and continue with the next build instructions_

    ```
    Error: Command 'download_from_google_storage --no_resume --platform=linux* --no_auth --bucket chromium-clang-format -s  v8/buildtools/linux64/clang-format.sha1'
    ```
    
4. Build V8 Library
    ```shell
    make s390x -j4
    ```
5. Build V8 shared library

    ```shell
    make s390x -j4 library=shared
    ```

   The 64-bit shared library will be output as `v8z/out/s390x.release/lib.target/libv8.so`. When building V8 3.28, libicui18n.so and libicuuc.so are also created in the same directory as libv8.so.

6. V8 header files will be required to build products invoking the V8 APIs. Issue the following commands to install the header files

    ```shell
    cd /<source_root>/v8z
    sudo cp -vR include/* /usr/include/
    ``` 

    For V8 3.28 change the file permissions of the following files to 644

    *  /usr/include/libplatform/libplatform.h
    *  /usr/include/v8*h

    For V8 3.14 change the file permissions of the following files to 644

    * /usr/include/v8*h

7. Install the V8 libraries into /usr/local/lib64/ (or /usr/lib64/ if you prefer) for RHEL 6.10/7.4/7.5/7.6 and SLES 12-SP3

    ```shell
    cd /<source_root>/v8z
    sudo cp -v out/s390x.release/lib.target/lib*.so /usr/local/lib64/ 
    sudo chmod -f 755 /usr/local/lib64/libv8.so
    sudo cp -v out/s390x.release/obj.target/tools/gyp/lib*.a /usr/local/lib64/

    ```
    For V8 3.28 follow below Instructions 

    ```shell
    sudo cp -v out/s390x.release/obj.target/third_party/icu/lib*.a /usr/local/lib64/
    sudo chmod -f 755 /usr/local/lib64/libicu*.so
    sudo chmod -f 644 /usr/local/lib64/libv8*.a /usr/local/lib64/libicu*.a
    ```
    For V8 3.14 follow below Instructions

    ```shell
    sudo chmod -f 644 /usr/local/lib64/libv8*.a /usr/local/lib64/libpreparser_lib.a
    ```
8. Install the V8 libraries into `/usr/local/lib/` for Ubuntu 16.04/18.04

    ```shell
    cd /<source_root>/v8z
    sudo cp -v out/s390x.release/lib.target/lib*.so /usr/local/lib/
    sudo chmod -f 755 /usr/local/lib/libv8.so
    sudo cp -v out/s390x.release/obj.target/tools/gyp/lib*.a /usr/local/lib/

    ```
    For V8 3.28 follow below Instructions 

    ```shell
    sudo cp -v out/s390x.release/obj.target/third_party/icu/lib*.a /usr/local/lib/
    sudo chmod -f 755 /usr/local/lib/libicu*.so
    sudo chmod -f 644 /usr/local/lib/libv8*.a /usr/local/lib/libicu*.a
    ```
    For V8 3.14 follow below Instructions

    ```shell
    sudo chmod -f 644 /usr/local/lib/libv8*.a /usr/local/lib/libpreparser_lib.a
    ```

9. List shared libraries
    
    ```shell
	sudo /sbin/ldconfig -v
    ```

10. **(Optional)** Check that the sample shell can be invoked and that it displays the expected V8 version. To exit from the shell, enter `quit()`.

    ```shell
    /<source_root>/v8z/out/s390x.release/shell
    ```

11. **(Optional)** Once you have installed the V8 libraries and header files outside `/<source_root>/` then `/<source_root>/` may be deleted.

## References

- [Official website for the V8 JavaScript engine](https://developers.google.com/v8/intro)
- [More information on building the V8 JavaScript engine](https://code.google.com/p/v8/)
