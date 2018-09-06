# Building Fluentd

The instructions provided below specify the steps to build Fluentd 1.2.5 on Linux on IBM Z for the following distributions:

*	RHEL (6.9, 7.3, 7.4, 7.5)
*	SLES (11 SP4, 12 SP3)
*	Ubuntu (16.04, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

## Step 1: Building and Installing Fluentd
#### 1.1) Install dependencies 

  * RHEL (6.9, 7.3, 7.4, 7.5) and  SLES (11 SP4, 12 SP3) build Ruby from the instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Ruby)
  
  * Ubuntu (16.04, 18.04) 
  
	```shell
	sudo apt-get update
	sudo apt-get install ruby ruby-dev gcc make
	```

  Once the Ruby build is completed and installed continue with the instructions below

#### 1.2) Setup the GEM_HOME and PATH environment for a standard user (For RHEL and SLES)

  ```shell
  export GEM_HOME=/home/<USER>/.gem/ruby
  export PATH=/home/<USER>/.gem/ruby/bin:$PATH
  ```  
  Where `<USER>` is the standard user you are logged in as
	
#### 1.3) Build and install the latest stable fluentd gem and dependencies

  Fluentd is a gem based product, so the rubygem install process will automatically build the necessary native parts

* RHEL and SLES	

  ```shell
  gem install fluentd -v 1.2.5
  ```
* Ubuntu
	
  ```shell
  sudo gem install fluentd -v 1.2.5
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
  2018-09-04 20:48:49 +0000 [info]: #0 [forward_input] listening port port=24224 bind="0.0.0.0"
  2018-09-04 20:48:49 +0000 [info]: #0 fluentd worker is now running worker=0
  2018-09-04 20:48:54.967502596 +0000 debug.test: {"json":"message"} 
  ```
  If the fluent process is not running the response will be similar to the following:
  ```shell
  connect failed: Connection refused - connect(2) for "127.0.0.1" port 24224  
  ```
  

 _**Note:** Typing `fluentd -help` gives an outline of `fluentd` commands available. If it throws error 'fluentd command not found', set `fluentd` binary path to PATH environment variable._

## References:
https://github.com/fluent/fluentd