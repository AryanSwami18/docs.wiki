# Building Fluentd

The instructions provided below specify the steps to build Fluentd 1.3.3 on Linux on IBM Z for the following distributions:

*	RHEL (6.10, 7.4, 7.5, 7.6)
*	SLES (12 SP3, 15)
*	Ubuntu (16.04, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

## Step 1: Building and Installing Fluentd

#### 1.1) Build using script

   If you want to build fluentd using manual steps, go to STEP 1.2.

   Use the following commands to build fluentd using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Fluentd). Please make sure you have wget installed.
    
   ```
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Fluentd/build_fluentd.sh

   # Build fluentd
   bash build_fluentd.sh   
   ```	
	
If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install dependencies 

  * RHEL (6.10, 7.4, 7.5, 7.6) and  SLES (12 SP3, 15) build Ruby from the instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Ruby)

  * Ubuntu (16.04, 18.04) 
  
	```shell
	sudo apt-get update
	sudo apt-get install ruby ruby-dev gcc make
	```

  Once the Ruby build is completed and installed continue with the instructions below

#### 1.3) Setup the GEM_HOME and PATH environment for a standard user (For RHEL and SLES)

  ```shell
  export GEM_HOME=/home/<USER>/.gem/ruby
  export PATH=/home/<USER>/.gem/ruby/bin:$PATH
  ```  
  Where `<USER>` is the standard user you are logged in as
	
#### 1.4) Build and install the latest stable fluentd gem and dependencies

  Fluentd is a gem based product, so the rubygem install process will automatically build the necessary native parts

* RHEL and SLES	

  ```shell
  gem install fluentd -v 1.3.3
  ```

* Ubuntu
	
  ```shell
  sudo gem install fluentd -v 1.3.3
  ```
  Once complete it should report that a number of gems including fluentd are installed. Verify the installed version with `gem list fluentd`

## Step 2: Testing (Optional)
#### 2.1) Quick test of the fluentd installation

This test is to setup/install a config directory, then start a fluent process which is put into the background. Finally a message is piped to `fluent-cat`

  ```shell
  fluentd -s conf
  fluentd -c conf/fluent.conf &
  echo '{"json":"message"}' | fluent-cat debug.test
  ```
  This should display similar to the following:
  ```shell
  2018-11-15 21:15:03.768985896 +0000 debug.test: {"json":"message"}
  ```
  If the fluent process is not running the response will be similar to the following:
  ```shell
  connect failed: Connection refused - connect(2) for "127.0.0.1" port 24224
  ```
  

 _**Note:** Typing `fluentd -help` gives an outline of `fluentd` commands available. If it throws error `fluentd command not found`, set `fluentd` binary path to PATH environment variable._

## References:
https://github.com/fluent/fluentd