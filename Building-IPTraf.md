# Building IPTraf

**Note:** These build instructions will not be maintained.

Below version of IPTraf is available in respective distributions at the time of this recipe creation:

*    Rhel 6.9 has `3.0.1`
*    SLES 11 SP4 has `3.0.0`
*    Ubuntu (16.04, 17.10, 18.04) has `1.1.4`

The instructions provided below specify the steps to build IPTraf version 3.0.0 on Linux on the IBM Z Systems for:

*	 RHEL (7.3, 7.4)
*	 SLES (12 SP2, 12 SP3)
*	 Ubuntu (16.04, 17.10, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


### 1. Install build dependencies

For RHEL (7.3, 7.4)

	sudo yum install gcc tar git wget ncurses-devel ncurses make

For SLES (12 SP2, 12 SP3)

	sudo zypper install gcc tar git wget ncurses-devel ncurses make
	
For Ubuntu (16.04, 17.10, 18.04)
	
	sudo apt-get install gcc tar git wget libncurses5-dev libncurses5 make

### 2. Download and extract IPTraf source tarball

	cd /<source_root>/
	wget ftp://iptraf.seul.org/pub/iptraf/iptraf-3.0.0.tar.gz
	tar zxvf iptraf-3.0.0.tar.gz
				
### 3. Build and install IPTraf  

	cd /<source_root>/iptraf-3.0.0
	sudo cp /usr/include/netinet/if_tr.h /usr/include/linux/
	sudo ./Setup

### 4. Set PATH variable

	export PATH=$PATH:/usr/local/bin
		
### 5. Run IPTraf using the command below

	sudo /usr/local/bin/iptraf
		
## References:  
http://iptraf.seul.org/