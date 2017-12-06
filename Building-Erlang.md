# Building Erlang

Below versions of Erlang are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 has `18.3`
*    Ubuntu 17.04 has `19.2`
*    Ubuntu 17.10 has `20.0`

The instructions provided below specify the steps to build Erlang version 20.0 on Linux on IBM Z for following distributions:
*	RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
*	SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
*	Ubuntu (16.04, 17.04)


_**General Notes:**_ 	 
  * _When following the steps below please use a standard permission user unless otherwise specified._

  * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._ 

## Step 1: Building and Installing Erlang 
                  
#### 1.1) Install the build dependencies
  
  * RHEL 6.9
  ```
  sudo yum install java-1.8.0-ibm java-1.8.0-ibm-devel wget tar make perl gcc gcc-c++ openssl openssl-devel ncurses-devel ncurses unixODBC unixODBC-devel
  ```
  
  * RHEL (7.1,7.2,7.3,7.4)
	
    * With IBM JDK  
      ```
      sudo yum install java-1.8.0-ibm java-1.8.0-ibm-devel wget tar make perl gcc gcc-c++ openssl openssl-devel ncurses-devel ncurses unixODBC unixODBC-devel
      ```
	
    * With OpenJDK 
      ```
      sudo yum install java-1.8.0-openjdk-devel wget tar make perl gcc gcc-c++ openssl openssl-devel ncurses-devel ncurses unixODBC unixODBC-devel
      ```

  * SLES 11 SP4
  ```
  sudo zypper install wget tar make perl gcc gcc-c++ libopenssl-devel libssh-devel ncurses-devel unixODBC unixODBC-devel
  ```
  
  * To install IBM Java 8, download IBM Java 8 sdk binary from  [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per the given link.

  
  * SLES 12
    
    * With IBM JDK
      ```bash
      sudo zypper install wget tar make perl gcc gcc-c++ libopenssl-devel libssh-devel ncurses-devel unixODBC unixODBC-devel
      ```

	* To install IBM Java 8, download IBM Java 8 sdk binary from  [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per the given link.
	  
	
    * With OpenJDK 
      ```bash
      sudo zypper install -y java-1_7_0-openjdk java-1_7_0-openjdk-devel wget tar make perl gcc gcc-c++ libopenssl-devel libssh-devel ncurses-devel unixODBC unixODBC-devel
      ```

  * SLES (12 SP1,12 SP2, 12 SP3)
    
    * With IBM JDK
      ```bash
      sudo zypper install java-1_8_0-ibm java-1_8_0-ibm-devel wget tar make perl gcc gcc-c++ libopenssl-devel libssh-devel ncurses-devel unixODBC unixODBC-devel
      ```
	
    * With OpenJDK 
      ```bash
      sudo zypper install java-1_8_0-openjdk  java-1_8_0-openjdk-devel wget tar make perl gcc gcc-c++ libopenssl-devel libssh-devel ncurses-devel unixODBC unixODBC-devel
      ```

  * Ubuntu (16.04, 17.04)
    
    * With IBM JDK
	
      ```bash
      sudo apt-get update
      sudo apt-get install wget tar make perl openssl gcc g++ libncurses-dev libncurses5-dev unixodbc unixodbc-dev libssl-dev
      ```
		
      To install IBM Java 8, download IBM Java 8 sdk binary from  [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per the given link.

    * With OpenJDK
      ```bash
      sudo apt-get update
      sudo apt-get install wget tar make perl openssl gcc g++ libncurses-dev libncurses5-dev unixodbc unixodbc-dev libssl-dev openjdk-8-jdk
      ```
  	  
#### 1.2) Move to a working directory with write permission to build Erlang
 
  ```
  cd /<source_root>/
  ```
#### 1.3) Download the Erlang/OTP source code from Erlang's official website
  ```
  wget http://www.erlang.org/download/otp_src_20.0.tar.gz
  ```

#### 1.4) Untar the source code and step down into a new working directory
   ```
  tar zxf otp_src_20.0.tar.gz
  cd otp_src_20.0
  export ERL_TOP=$(pwd)
   ```
 _**Note:**_ *The export variable ERL_TOP must be set exactly as shown to allow the tests to function correctly.*

#### 1.5) Configure and make Erlang

  ```
  ./configure --prefix=/usr
  make
  ```
#### 1.6) To verify the build, start the Erlang shell
  ```
  $ERL_TOP/bin/erl
  ```
You should see a shell as shown below:

 	 > Erlang/OTP 20 [erts-9.0] [source] [64-bit] [smp:1:1] [ds:1:1:10] [async-threads:10] [kernel-poll:false]

 	 > Eshell V9.0  (abort with ^G)

 	
_**Note:**_ *To exit from the shell type \<ctrl\>-G, and then, once User switch command is displayed type q then return.*

#### 1.7) Install Erlang
  ```
  cd /<source_root>/otp_src_20.0 
  sudo make install
  ```

  You can now remove the <source_root> directory and invoke the Erlang shell as /usr/bin/erl and EScript as /usr/bin/escript.

## Step 2: Testing

#### 2.1) Run the smoke tests
  ```
  cd /<source_root>/otp_src_20.0 
  make release_tests
  cd release/tests/test_server
  $ERL_TOP/bin/erl -s ts install -s ts smoke_test batch -s init stop
  ```
_**Note:**_ *Based on your timezone, Smoke tests could fail 2 test cases in `time_SUITE` test suite. The test suite checks the output of `date +%Z`, and if it starts with "SAST", the test assumes that the time zone is UTC+2 all year; otherwise it assumes UTC+1 in the winter and UTC+2 in the summer (northern hemisphere). They can be fixed by editing File `time_SUITE.erl` at location `/<source_root>/otp_src_19.3/erts/emulator/test`.*

  For example: For timezone in EST following are the changes to be done in the file.
  
  ```diff
@@ -865,8 +865,8 @@
        case os:type() of
            {unix,_} ->
                case os:cmd("date '+%Z'") of
-                   "SAST"++_ ->
-                       {2,2};
+                   "EST"++_ ->
+                       {-5,-4};
                    _ ->
                        {?timezone,?dst_timezone}
                end;
  ```
  
#### 2.2) OPTIONAL - Run the full functional verification test suites. This will take a long time (approximately 12 hours)
 
  ```
  cd /<source_root>/otp_src_20.0 
  make release_tests
  cd release/tests/test_server
  $ERL_TOP/bin/erl
  ```
    
  Then once in the Erlang shell enter
    
  ```
  ts:install(). 
  ts:run().
  ```

  _**Note:**_ *ts:install(). installs the framework, and then ts:run(). runs all the test suites. A "low_entropy" exception has been observed in crypto module tests when using latest version of OpenSSL in SLES 12 SP2. Try downgrading the OpenSSL version if such exception occurs.*

## References:
https://www.erlang.org/
