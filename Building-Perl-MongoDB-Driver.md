### Building Perl MongoDB Driver


Perl MongoDB Driver version 2.2.0 is the final release and will no longer be maintained.
For more details, click [here](https://metacpan.org/pod/MongoDB). 

Below versions of Perl MongoDB Driver are available in respective distributions at the time of creation of these build instructions:   

*  Ubuntu 16.04 has `1.2.2`
*  Ubuntu 18.04 has `1.8.1`
*  Ubuntu 19.04 has `2.0.3`

The instructions provided below specify the steps to build Perl MongoDB Driver version 2.2.0 on Linux on IBM Z for following distributions:

* RHEL (6.10, 7.5, 7.6, 7.7, 8)
* SLES (12 SP4, 15, 15 SP1)
* Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  


## Step 1 : Building and Installing Perl MongoDB Driver

#### 1.1) Install the dependencies
  ```
  export SOURCE_ROOT=/<source_root>/
  ```   
   * RHEL (6.10, 7.5, 7.6, 7.7, 8)
     ```shell
     sudo yum install -y cyrus-sasl-devel gcc krb5-devel make openssl-devel perl perl-CPAN perl-YAML tar wget
     ```

   * SLES (12 SP4, 15, 15 SP1)
     ```shell
     sudo zypper install -y cyrus-sasl-devel gcc krb5-devel libopenssl-devel make perl tar wget gzip
     ```

   * Ubuntu (16.04, 18.04, 19.04)
     ```shell
     sudo apt-get install -y build-essential libkrb5-dev libsasl2-dev libssl-dev libyaml-perl tar wget
     ```

#### 1.2) Install MongoDB Perl Driver
```shell
cd $SOURCE_ROOT
wget https://cpan.metacpan.org/authors/id/M/MO/MONGODB/MongoDB-v2.2.0.tar.gz
tar -xzf MongoDB-v2.2.0.tar.gz
cd MongoDB-v2.2.0
sudo cpan .
```

**Note:** This will install all of the required modules and MongoDB Perl Driver itself. The last test suite will mostly be skipped unless MongoDB is running on localhost with default port, 27017.
You can set the environment variable, MONGOD and run `make test` reverify the results.
```shell
export MONGOD=localhost:27017
```     

## Step 2: Testing (Optional)

   This testing is based on the tutorial provided [here](http://metacpan.org/pod/distribution/MongoDB/lib/MongoDB/Tutorial.pod). The script below connects to a running MongoDB server, and uses a database 'tutorial' and collection 'users'.
   Instructions to install MongoDB can be found on their official website [here](https://docs.mongodb.com/manual/installation/).

   The script adds two users to the collection, one of whom likes math and consequently is a geek. There are some searches on the data, and then the other user is also made a geek, and the data searched again.
   The data in the database will accumulates if the script is run multiple times.  To aid testing, a Perl variable '$dropdata' can be set to '1', so the database will be deleted on exit.
   In addition, a more detailed output can be obtained by setting the Perl variable '$dumper = 1'.

   To perform the MongoDB test proceed as follows:

   * Create a perl script named `test_MongoDB.pl`:
	 ```shell
	 #!/usr/bin/perl
	 use strict ;
	 use MongoDB ;
	 use MongoDB::OID ;
	 use Data::Dumper ;

 	 # This is a simple test script to demonstrate MongoDB accessed via a Perl driver. The code is based on information
	 # available at the below link, and the user is directed there for further explanation :
	 # https://metacpan.org/pod/distribution/MongoDB/lib/MongoDB/Tutorial.pod

	 # Configuration variables  (Need to be set to match the existing installation)
	 # ----------------------------------------------------------------------------
	 my $DBhost = 'localhost' ;   # Configure - to the machine hosting MongoDB.
 	 my $DBport = '27017' ;       # Configure - 27017 is the default host, but site specific configuration may be required.
	 my $DBname = 'tutorial' ;    # Configure - Should be OK to use 'as is' provided the name does not clash with any existing database
	 my $DBcollection = 'users' ; # Configure - Should be OK to use 'as is' provided the name does not clash with any existing collection

	 #  Note: - if variable $dropdata is set to a 'non-empty' value the database and collection will be deleted when this script
	 #          is run. *** Do not set this variable unless you are sure no important data can be deleted ***.
	 my $dropData = '0' ; # See note above: Set this to '1' to delete the collection on exit (so it is empty next time)

	 my $dumper = '0' ;   # Set this to '1' for detailed output

	 # Add some users to add to the collection - these data can be edited to suit.
	 # ----------------------------------------------------------------------------
	 my $u1 = {  "name" => "Eddy",
	 		   "age" => 52,
	 		   "likes" => [qw/skiing math ponies/]
	 };
	 my $u2 = {"name" => "Stan" };

	 # Connect to the database_host, connect to the database, and set the collection
	 # -----------------------------------------------------------------------------
	 my $client = MongoDB::MongoClient->new(host => "$DBhost", port => "$DBport") ;
	 my $db = $client->get_database("$DBname") ;
	 my $users = $db->get_collection("$DBcollection") ;

	 # Start the database test
	 # ----------------------------------------------------------------------------
	 print("\nAdd two users (Eddy and Stan) and use the Dumper module to print some Details:- \n") ;
	 print("----------------------------------------------------------------------------------\n") ;
 	 my $id1 = $users->insert_one( $u1)->inserted_id ;
	 print 'Dumper id1 - $$u1{name} = '.Dumper $id1 ;

	 my $id2 = $users->insert_one( $u2)->inserted_id ;
	 print 'Dumper id2 - $$u2{name} = '.Dumper $id2 ;

	 print("\nGet a list of the users in the collection :- \n") ;
	 print("-----------------------------------------------\n") ;
	 my $all_users = $users->find;
	 if ( $dumper ) { print 'Dumper all-users = '.Dumper $all_users;}
	 while (my $all = $all_users->next) { print 'User: '.$all->{'name'}."\n"; }

	 print("\nGet the name for user user1 :- \n") ;
	 print("---------------------------------\n");
	 my $user1 = $users->find({"name" => "$$u1{name}"});
	 if ( $dumper ) { print 'Dumper user1 = '.Dumper $user1;}
	 while (my $user = $user1->next) { print 'User1: '.$user->{'name'}."\n"; }

	 print("\nFind the geek who likes math (should be user1 only) :- \n") ;
	 print("---------------------------------------------------------\n") ;
	 my $geeks = $users->find({"likes" => "math"});
	 if ( $dumper ) { print 'Dumper geeks = '.Dumper $geeks ; }
	 while (my $geek = $geeks->next) { print 'Geek: '.$geek->{'name'}."\n"; }

	 print("\nMake user2 a geek and change the name accordingly :- \n") ;
	 print("-------------------------------------------------------\n") ;
	 print("update_one({\"_id\" => $id2}, {'push' => {'likes' => 'math'}})\n") ;
	 print("update_one({\"_id\" => $id2}, {'set' => {'name' => \"$$u2{name} the Geek\"}})\n") ;

	 $users->update_one({"_id" => $id2}, {'$push' => {'likes' => 'math'}}) ;
	 $users->update_one({"_id" => $id2}, {'$set' => {'name' => "$$u2{name}".' the Geek'}}) ;

	 # ... and list the Geeks again ( should now include 'Stan the geek')
	 print("\nSearch again for the geeks which should now include user2 :- \n") ;
	 print("---------------------------------------------------------------\n") ;
	 my $geek2 = $users->find({"likes" => "math"}) ;
	 if ( $dumper ) { print 'Dumper '.$$u2{name}.' is now a Geek = '.Dumper $geek2 ; }
	 while (my $geek = $geek2->next) { print 'Geek: '.$geek->{'name'}."\n"; }

	 # *** WARNING ***
	 # This next code segment can delete the collection which is useful for testing
	 # purposes.  Be sure not to delete any important data.
	 if ( $dropData ) {
	    my $dropDB = $db->drop;
	    print("\n---------------------------------------------------------------\n") ;
	    print "Dropped Database - '$DBname' = ".Dumper $dropDB;
	    print("---------------------------------------------------------------\n") ;
	 }
	 exit ;
	 ```

   * Run the script, and compare the results with those shown below.
      ```shell
      cpan Mojolicious::Plugin::Mongodb (Only for RHEL 6.10)
      perl test_MongoDB.pl
      ```

Sample output that should be obtained from running the `test_MongoDB.pl` script.
```shell
Add two users (Eddy and Stan) and use the Dumper module to print some Details:-
----------------------------------------------------------------------------------
Dumper id1 - $$u1{name} = $VAR1 = bless( {
                 'oid' => '559cf20179e8d86f4956d611'
               }, 'BSON::OID' );
Dumper id2 - $$u2{name} = $VAR1 = bless( {
                 'oid' => '559cf20179e8d86f4956d612'
               }, 'BSON::OID' );

Get a list of the users in the collection :-
-----------------------------------------------
User: Eddy
User: Stan

Get the name for user user1 :-
---------------------------------
User1: Eddy

Find the geek who likes math (should be user1 only) :-
---------------------------------------------------------
Geek: Eddy

Make user2 a geek and change the name accordingly :-
-------------------------------------------------------
update_one({"_id" => 559cf20179e8d86f4956d612}, {'push' => {'likes' => 'math'}})
update_one({"_id" => 559cf20179e8d86f4956d612}, {'set' => {'name' => "Stan the Geek"}})

Search again for the geeks which should now include user2 :-
---------------------------------------------------------------
Geek: Eddy
Geek: Stan the Geek
```

### References:
Installation manual for MongoDB - [http://docs.mongodb.org/manual/installation](http://docs.mongodb.org/manual/installation)  
Information about the Perl MongoDB Driver - [http://docs.mongodb.org/ecosystem/drivers/perl](http://docs.mongodb.org/ecosystem/drivers/perl)  
Source code download site for Perl MongoDB Driver - [https://metacpan.org/release/MongoDB](https://metacpan.org/release/MongoDB)  
Tutorial documentation for MongoDB Perl Driver - [http://metacpan.org/pod/distribution/MongoDB/lib/MongoDB/Tutorial.pod](http://metacpan.org/pod/distribution/MongoDB/lib/MongoDB/Tutorial.pod)
