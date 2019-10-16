# Building Ruby on Rails

Below versions of Ruby on Rails are available in respective distributions at the time of creation of these build instructions:

  * Ubuntu 16.04 has `4.2.6-1`
  * Ubuntu 18.04 has `4.2.10-0`
  * Ubuntu 19.04 has `5.2.2`
  
The instructions provided below specify the steps to build Rails version 5.2.3 on Linux on IBM Z for following distributions:
* RHEL (6.10, 7.4, 7.5, 7.6, 8.0)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04, 19.04)  

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._     
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build Ruby
#### 1.1) Build Ruby
 * [Building Ruby](https://github.com/linux-on-ibm-z/docs/wiki/Building-Ruby) (For RHEL (6.10, 7.4, 7.5, 7.6) and SLES (12 SP4, 15)) 

_**Note:** The available yum / zypper version of Ruby is too low level for the distros._
#### 1.2) Correct the gem environment for a standard user

  * RHEL (6.10, 7.4, 7.5, 7.6) and  SLES (12 SP4, 15)
  ```sh		
          export GEM_HOME=/home/<USER>/.gem/ruby
          export PATH=/home/<USER>/.gem/ruby/bin:$PATH
  ```		
_**Note:** Where `<USER>` is the standard user you are installing under._

## Step 2: Installing Ruby on Rails
#### 2.1) Add build dependencies
    
   * RHEL (6.10, 7.4, 7.5, 7.6)

          sudo yum install -y patch make gcc
          
   * RHEL (8.0)

           sudo yum install -y system-rpm-config zlib-devel.s390x zlib.s390x ruby-devel.s390x patch make gcc 
    
   * SLES (12 SP4, 15)

          sudo zypper install -y patch make gcc
        
   * Ubuntu (16.04, 18.04, 19.04)
 
          sudo apt-get update
		  sudo apt-get install -y ruby ruby-dev patch make gcc zlib1g-dev
 

#### 2.2) Install Ruby on Rails via gem

   * RHEL (6.10, 7.4, 7.5, 7.6, 8.0) and SLES (12 SP4, 15)
      
          gem install rails -v 5.2.3
          
   * Ubuntu (16.04, 18.04, 19.04)
  ```sh		
       sudo gem update --system      # For ubuntu 16.04 only
       sudo gem install sprockets -v 3.7.2 # For ubuntu 16.04 only
       sudo gem install rails -v 5.2.3
  ```	
          
    
#### 2.3) Ruby on Rails is now installed. Verify version with command `rails -v`
    
   * (Output)
      
          5.2.3
     
## References:	 
* http://rubyonrails.org/
