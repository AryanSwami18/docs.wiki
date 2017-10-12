# Building Ruby on Rails

Below versions of Ruby on Rails are available in respective distributions at the time of creation of these build instructions:

  * Ubuntu 16.04 has `4.2.6`
  * Ubuntu 17.04 has `4.2.7`
  
The instructions provided below specify the steps to build Rails version 5.1.4 on Linux on IBM Z for following distributions:
* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 17.04)  

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._     
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Build Ruby
#### 1.1) Build Ruby 2.4.2 
 * [Building Ruby](https://github.com/linux-on-ibm-z/docs/wiki/Building-Ruby) (For RHEL (6.9, 7.1, 7.2, 7.3, 7.4) and SLES (11 SP4, 12, 12 SP1, 12 SP2)) 

_**Note:** The available yum / zypper version of Ruby is too low level for the distros._
#### 1.2) Correct the gem environment for a standard user

  * RHEL (6.9, 7.1, 7.2, 7.3, 7.4) and  SLES (11 SP4, 12, 12 SP1, 12 SP2)
		
          export GEM_HOME=/home/<USER>/.gem/ruby
          export PATH=/home/<USER>/.gem/ruby/bin:$PATH
		
_**Note:** Where `<USER>` is the standard user you are installing under._

## Step 2: Installing Ruby on Rails
#### 2.1) Add build dependencies
    
   * RHEL (6.9, 7.1, 7.2, 7.3, 7.4)

          sudo yum install -y patch make gcc
    
   * SLES (11 SP4, 12, 12 SP1, 12 SP2)

          sudo zypper install -y patch make gcc
        
   * Ubuntu (16.04, 17.04)
 
          sudo apt-get update
		  sudo apt-get install -y ruby ruby-dev patch make gcc zlib1g-dev
 

#### 2.2) Install Ruby on Rails via gem

   * RHEL (6.9, 7.1, 7.2, 7.3, 7.4) and SLES (11 SP4, 12, 12 SP1, 12 SP2)
      
          gem install rails -v 5.1.4
          
   * Ubuntu (16.04, 17.04)
           
          sudo gem install rails -v 5.1.4
    
#### 2.3) Ruby on Rails is now installed. Verify version with command `rails -v`
    
   * (Output)
      
          5.1.4
     
## References:	 
* http://rubyonrails.org/