## Building the Ruby Driver for MongoDB

Below versions of Ruby Driver for MongoDB are available in respective distributions at the time of creation of these build instructions:

*   Ubuntu 16.04 has `1.10.0-1`
*   Ubuntu (18.04, 19.04) has `2.5.1-1`

The instructions provided below specify the steps to build [MongoDB Ruby Driver](http://docs.mongodb.org/ecosystem/drivers/ruby/) version 2.10.2 on Linux on IBM Z for following distributions:

*   RHEL (6.10, 7.5, 7.6, 7.7, 8)
*   SLES (12 SP4, 15, 15 SP1)
*   Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_ 	
* _When following the steps below please use a standard permission user unless otherwise specified._  
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_


## Step 1 : Building and Installing MongoDB Ruby Driver

#### 1.1) Install the build dependencies
```
export SOURCE_ROOT=/<source_root>/
```   

*   RHEL (6.10, 7.5, 7.6, 7.7)
    ```
    sudo yum install -y make gcc
    ```
    *   MongoDB Ruby driver requires Ruby version  >= 2.3. Instructions to build the latest Ruby are available [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Ruby).

*   RHEL 8
    ```
    sudo yum install -y make gcc ruby ruby-devel redhat-rpm-config
    ```

*   SLES (12 SP4 )
    ```
    sudo zypper install -y make gcc 
    ```
	*   MongoDB Ruby driver requires Ruby version  >= 2.3. Instructions to build the latest Ruby are available [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Ruby).

*   SLES (15, 15 SP1)
    ```
    sudo zypper install -y make gcc ruby ruby-devel
    ```

*   Ubuntu (16.04, 18.04, 19.04)
    ```
    sudo apt-get update
    sudo apt-get install -y make gcc ruby ruby-dev
    ```

#### 1.2) Install the mongo gem
```shell
sudo env PATH=$PATH gem install mongo -v 2.10.2		# RHEL 6.10, RHEL 7.x and SLES 12 SP4
sudo gem install mongo -v 2.10.2		        # RHEL 8, SLES 15.x and Ubuntu
```

## Step 2 : Basic validation test

The example code section given below is used to perform a basic test to ensure that the MongoDB Ruby Driver is working as expected, and can connect to, modify and query a MongoDB server.
Instructions to install MongoDB can be found on their official website [here](https://docs.mongodb.com/manual/installation/).


#### 2.1) Starting MongoDB

To run this test, MongoDB must be running on the default port, 27017.
The following commands are an example of how to start a MongoDB server and then connect to it with the client shell.

Issue the following command to start mongod and to check if it is up, connect to it with the MongoDB shell.
```shell
mongod > /tmp/mongodb.log &
mongo --host localhost --port 27017
```

```shell
MongoDB shell version v4.0.11
connecting to: mongodb://localhost:27017/?gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("685bdf50-84e1-4540-95e7-ffcc21352323") }
MongoDB server version: 4.0.11
Welcome to the MongoDB shell.
...
>
```

#### 2.2) The Test Code

Create a file named `test.rb` with the content shown below.  
If you are connecting to a remote server then you need to substitute the `localhost` with the hostname or IP address of the MongoDB server.

```shell
require 'mongo'

server="localhost"
test_db='ibm_test_db'
collection='mongodb_ruby_driver_2_x'

server_addr=server + ":27017"

Mongo::Logger.logger.level = ::Logger::FATAL   # hide DEBUG logging

db = Mongo::Client.new([ server_addr ], :database => test_db)

db[:collection].drop

result = db[:collection].insert_one({ company: 'IBM' , project: 'MongoDB Driver', language: 'Ruby', version: '2.10.2'})

3.times { |i| db[:collection].insert_one({ _id: i+1, line: i+1 }) }

db[:collection].find().each do |document|
   printf("%s\n", document) #=> Yields a BSON::Document.
end
```

Execute the test program by:
```shell
ruby test.rb
```

Executing the test program should produce a similar output to this (the Object IDs will vary):
```shell
{"_id"=>BSON::ObjectId('5cc9a7de87e6fd31c75b5fd9'), "company"=>"IBM", "project"=>"MongoDB Driver", "language"=>"Ruby", "version"=>"2.8.0"}
{"_id"=>1, "line"=>1}
{"_id"=>2, "line"=>2}
{"_id"=>3, "line"=>3}
```

## References:
MongoDB Ruby Driver Overview - [https://docs.mongodb.com/ruby-driver/current/](https://docs.mongodb.com/ruby-driver/current/)
