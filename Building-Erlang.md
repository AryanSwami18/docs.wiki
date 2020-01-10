# Building Erlang

Below versions of Erlang are available in respective distributions at the time of creation of these build instructions:

*   Ubuntu 16.04 has `18.3.0`
*   Ubuntu 18.04 has `20.2.2`
*   Ubuntu 19.10 has `21.2.6`

The instructions provided below specify the steps to build Erlang version 22.2 on Linux on IBM Z for following distributions:
*   RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
*   SLES (12 SP4, 15 SP1)
*   Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_ 	 
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._ 

## Step 1: Building and Installing Erlang 

#### 1.1) Build using script

If you want to build erlang using manual steps, go to STEP 1.2.

Use the following commands to build erlang using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Erlang). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Erlang/22.2/build_erlang.sh

# Build erlang
bash build_erlang.sh   [Provide -t option for executing build with tests]
```	

If the build completes successfully, go to STEP 1.4. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install the build dependencies
```
export SOURCE_ROOT=/<source_root>/
```
  
*   RHEL 6.10
    ```
    sudo yum install -y autoconf gawk gcc gcc-c++ gzip java-1.8.0-ibm-devel libatomic_ops-devel libxml2-devel libxslt ncurses-devel openssl-devel make tar unixODBC-devel wget
    ```
  
*   RHEL (7.5, 7.6, 7.7)
	
    *   With IBM JDK
        ```
        sudo yum install -y autoconf flex gawk gcc gcc-c++ gzip java-1.8.0-ibm-devel libxml2-devel libxslt ncurses-devel openssl-devel make tar unixODBC-devel wget
        ```
	
    *   With OpenJDK 
        ```
        sudo yum install -y autoconf fop flex-devel gawk gcc gcc-c++ gzip java-1.8.0-openjdk-devel libxml2-devel libxslt ncurses-devel openssl-devel make tar unixODBC-devel wget
        ```

*   RHEL 8.0
	
    *   With IBM JDK
        ```
        sudo yum install -y autoconf flex gawk gcc gcc-c++ gzip libxml2-devel libxslt ncurses-devel openssl-devel make tar unixODBC-devel wget
        ```
	To install IBM Java 8, download IBM Java 8 SDK binary from [here](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per the given link. Ensure to update both `JAVA_HOME` and `PATH` environment variables after the installation.
	
    *   With OpenJDK 
        ```
        sudo yum install -y autoconf fop flex-devel gawk gcc gcc-c++ gzip java-1.8.0-openjdk-devel libxml2-devel libxslt ncurses-devel openssl-devel make tar unixODBC-devel wget
        ```
  
*   SLES 12 SP4
    
    *   With IBM JDK
        ```bash
        sudo zypper install -y --auto-agree-with-licenses autoconf flex gawk gcc gcc-c++ gzip java-1_8_0-ibm-devel libopenssl-devel libxml2-devel libxslt-tools ncurses-devel make tar unixODBC-devel wget xmlgraphics-fop
        ```
	
    *   With OpenJDK 
        ```bash
        sudo zypper install -y autoconf flex gawk gcc gcc-c++ gzip java-1_8_0-openjdk-devel libopenssl-devel libxml2-devel libxslt-tools ncurses-devel make tar unixODBC-devel wget xmlgraphics-fop
        ```
	  
*   SLES 15 SP1
    
    *   With IBM JDK
        ```bash
        sudo zypper install -y --auto-agree-with-licenses autoconf flex gcc gcc-c++ gzip java-1_8_0-ibm-devel libopenssl-1_1-devel libxml2-devel libxslt-tools ncurses-devel make tar unixODBC-devel wget
        ```
	
    *   With OpenJDK 
        ```bash
        sudo zypper install -y autoconf flex gawk gcc gcc-c++ gzip java-1_8_0-openjdk-devel libopenssl-1_1-devel libxml2-devel libxslt-tools ncurses-devel make tar unixODBC-devel wget
        ```

*   Ubuntu (16.04, 18.04, 19.10)
    
    *   With IBM JDK
        ```bash
        sudo apt-get update
        sudo apt-get install -y autoconf fop flex gawk gcc g++ gzip libncurses-dev libssl-dev libxml2-utils make tar unixodbc-dev wget xsltproc
        ```
        To install IBM Java 8, download IBM Java 8 SDK binary from [here](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per the given link. Ensure to update both `JAVA_HOME` and `PATH` 
        environment variables after the installation.

    *   With OpenJDK
        ```bash
        sudo apt-get update
        sudo apt-get install -y autoconf fop flex gawk gcc g++ gzip libncurses-dev libssl-dev libxml2-utils make openjdk-8-jdk tar unixodbc-dev wget xsltproc
        ```

#### 1.3) Download, configure and install Erlang
 
```
cd $SOURCE_ROOT
wget http://erlang.org/download/otp_src_22.2.tar.gz
tar -xzf otp_src_22.2.tar.gz
cd otp_src_22.2
./configure
make
sudo make install
```

#### 1.4) To verify the build, start the Erlang shell

```
erl --version
```
You should see a shell shown below:
```
Erlang/OTP 22 [erts-10.6] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1]
Eshell V10.6  (abort with ^G)
1>
```
_**Note:**_ To exit from the shell type \<CTRL\>-G, and then once User switch command is displayed, type q to exit.


## Step 2: Testing
#### 2.1) Run the smoke tests

```
cd $SOURCE_ROOT/otp_src_22.2
export ERL_TOP=`pwd`
make release_tests
cd release/tests/test_server
$ERL_TOP/bin/erl -s ts install -s ts smoke_test batch -s init stop
```
_**Note:**_ *Based on your timezone, 2 test cases could fail in the `time_SUITE` test suite. The test suite checks the output of `date +%Z`, and if it starts with "SAST", the test assumes that the time zone is UTC+2 all year; otherwise it assumes UTC+1 in the winter and UTC+2 in the summer (northern hemisphere). 
They can be fixed by editing the file `$SOURCE_ROOT/otp/erts/emulator/test/time_SUITE.erl`.*

For example: If your timezone is EST, add the following changes to `time_SUITE.erl`.
  
```diff
@@ -865,8 +865,8 @@ test_data() ->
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
  
#### 2.2) OPTIONAL - Run the full functional verification test suites. This will take a long time (~12 hours)
 
```
cd $SOURCE_ROOT/otp_src_22.2
export ERL_TOP=`pwd`
make release_tests
cd release/tests/test_server
$ERL_TOP/bin/erl -s ts install -s ts run all_tests -s init stop
```
 
## References:
[https://github.com/erlang/otp/wiki/Running-tests](https://github.com/erlang/otp/wiki/Running-tests)  
[http://erlang.org/doc/installation_guide/INSTALL.html](http://erlang.org/doc/installation_guide/INSTALL.html)
