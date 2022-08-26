# Building Ruby on Rails

Below versions of Ruby on Rails are available in respective distributions at the time of creation of these build instructions:

  * Ubuntu 18.04 has `4.2.10`
  * Ubuntu 20.04 has `5.2.3`
  * Ubuntu 22.04 has `6.1.4.1`
  * SLES 15 SP3 has `5.1.4`
  * SLES 15 SP4 has `5.2.3`

The instructions provided below specify the steps to build [Rails](https://rubyonrails.org/) version 7.0.3 on Linux on IBM Z for following distributions:
* RHEL (7.8, 7.9, 8.4, 8.6, 9.0)
* SLES (12 SP5, 15 SP3, 15 SP4)
* Ubuntu (18.04, 20.04, 22.04)

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._     
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build Ruby
#### 1.1) Build Ruby
 * [Building Ruby](https://github.com/linux-on-ibm-z/docs/wiki/Building-Ruby) (For RHEL (7.8, 7.9, 8.4, 8.6, 9.0) , SLES (12 SP5, 15 SP3, 15 SP4) , Ubuntu 18.04)

#### 1.2) Correct the gem environment for a standard user

  * RHEL (7.8, 7.9, 8.4, 8.6, 9.0) , SLES (12 SP5, 15 SP3, 15 SP4) , Ubuntu 18.04
    ```
    export GEM_HOME=$HOME/.gem/ruby
    export PATH=$HOME/.gem/ruby/bin:$PATH
    ```

## Step 2: Install Ruby on Rails
#### 2.1) Add build dependencies
   * RHEL (7.8, 7.9)
       ```
       sudo yum install -y patch make gcc gcc-c++ npm 
       ```
   * Install SQLite 3.8 (Only for RHEL 7.x) 
      ```bash
      wget https://www.sqlite.org/2019/sqlite-autoconf-3280000.tar.gz
      tar zxvf sqlite-autoconf-3280000.tar.gz
      cd sqlite-autoconf-3280000
      ./configure
      make
      sudo make install
      sqlite3 --version
      ```

   * RHEL (8.4, 8.6)
       ```
       sudo yum groupinstall -y 'Development Tools'
       sudo yum install -y zlib-devel zlib make gcc wget which patch gcc-c++ npm sqlite-devel
       ```
       
   * RHEL 9.0
       ```
       sudo yum install -y rpmdevtools
       sudo yum install -y zlib-devel zlib make gcc wget which patch gcc-c++ npm sqlite-devel
       ```

   * SLES 12 SP5
       ```
       sudo zypper install -y bison flex libopenssl-devel libyaml-devel libffi48-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite3-devel gcc make wget shared-mime-info tar  gcc-c++ libxslt-devel npm14 timezone 
       ```

   * SLES 15 SP3
       ```
       sudo zypper install -y gcc zlib-devel gawk make patch tar gzip shared-mime-info sqlite-devel gcc-c++ libxslt-devel npm14	
       ```
   
   * SLES 15 SP4
       ```
       sudo zypper install -y gcc zlib-devel gawk make patch tar gzip shared-mime-info sqlite-devel gcc-c++ libxslt-devel npm16
       ```
   
       
   * Ubuntu 18.04
       ```
       sudo apt-get update
       sudo apt-get install -y make gcc zlib1g-dev patch build-essential libsqlite3-dev  npm tzdata
       ```
   
   * Ubuntu 20.04
       ```
       sudo apt-get update
       sudo apt-get install -y ruby ruby-dev make gcc zlib1g-dev patch build-essential libsqlite3-dev  npm tzdata
       ```
       
   * Ubuntu 22.04
       ```
       sudo apt-get update
       sudo apt-get install -y ruby ruby-dev make gcc zlib1g-dev patch ruby-nokogiri build-essential libsqlite3-dev npm tzdata
       ```    
   

#### 2.2) Install Ruby on Rails via gem

       gem install rake                         # For Ubuntu
       gem install rails -v 7.0.3               # For All except SLES 15.x
       gem install rails -v 7.0.3 -- --use-system-libraries	#For SLES 15.x

#### 2.3) Ruby on Rails is now installed. Verify version with command `rails -v`

   * (Output)

       Rails 7.0.3

#### 2.4) Verification

  * Install `NodeJS` 
    ```bash
	cd $SOURCE_ROOT
	wget  https://nodejs.org/download/release/v16.3.0/node-v16.3.0-linux-s390x.tar.gz
	tar xzf node-v16.3.0-linux-s390x.tar.gz
	export PATH=$SOURCE_ROOT/node-v16.3.0-linux-s390x/bin:$PATH
    node -v
    ```


  * Install required dependencies

    ```bash
	gem install bundler 
	sudo npm install -g yarn
    ```


 * Create a new Rails application and start the web server

    ```bash
	mkdir myapp
	cd myapp
	echo "source 'https://rubygems.org'" > Gemfile
	echo "gem 'rails', '7.0.3'" >> Gemfile
	bundle install
	bundle exec rails new . --force --skip-bundle
	bundle install
	bin/rails server &
    ```
    **Note:** Use -b to bind Rails to the specified IP. By default, it is localhost.

  * After starting Rails server, go to  http://localhost:3000
    ```bash
    curl http://127.0.0.1:3000 
    ```

## References:	 
- http://rubyonrails.org/
- https://github.com/rails/rails#getting-started
