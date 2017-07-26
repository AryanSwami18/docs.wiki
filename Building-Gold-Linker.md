Gold linker is available on RHEL 7.1, 7.2, 7.3, SLES 12, 12 SP1, 12 SP2 or Ubuntu 16.04. The 2.27 release has been built and tested on Linux on IBM Z.

1. Install prerequisites:

    For RHEL 7.1, 7.2, 7.3

        sudo yum install bison flex texinfo

    For SLES 12, 12 SP1, 12 SP2

        sudo zypper install bison flex texinfo

    For Ubuntu 16.04

        sudo apt-get install bison flex texinfo

2. Clone the code and check out the 2.27 release:

        git clone git://sourceware.org/git/binutils-gdb.git
        cd binutils-gdb
        git checkout tags/binutils-2_27

3. Build and install:

        ./configure --prefix=/opt/binutils-2.27 --enable-gold
        make
        sudo make install
