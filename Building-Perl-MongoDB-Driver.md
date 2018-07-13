### Building Perl MongoDB Driver
Below versions of Perl MongoDB Driver are available in respective distributions at the time of creation of these build instructions:   

*  Ubuntu 16.04 has `1.2.2`
*  Ubuntu 18.04 has `1.8.1`

The instructions provided below specify the steps to build Perl MongoDB Driver version 2.0.0 on Linux on IBM Z for following distributions:

* RHEL (6.9, 7.3, 7.4, 7.5)
* SLES (11 SP4, 12 SP3)
* Ubuntu (16.04, 18.04)

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _At the time of writing recipe, Perl MongoDB version was 2.0.0._


## Step 1 : Building and Installing Perl MongoDB Driver

#### 1.1) Install the dependencies

   * RHEL (6.9, 7.3, 7.4, 7.5)
   ```shell
     sudo yum install -y make gcc tar zip perl perl-YAML cpan git
   ```

   * SLES 11 SP4
   ```shell
     sudo zypper install -y make gcc tar zip perl-YAML awk wget libopenssl-devel git
   ```
   
   * SLES 12 SP3
   ```shell
     sudo zypper install -y make gcc tar zip perl perl-YAML git 
   ```
   
   * Ubuntu 16.04
   ```shell
     sudo apt-get install build-essential make gcc tar zip perl-modules-5.22 libyaml-perl libtest-yaml-perl git
   ```
   
   * Ubuntu 18.04
   ```shell
     sudo apt-get install build-essential make gcc tar zip perl-modules-5.26 libyaml-perl libtest-yaml-perl git
   ```
   
#### 1.2) Install perl (SLES 11 SP4)
   ```shell
     cd /<source_root>
     wget http://www.cpan.org/src/5.0/perl-5.24.1.tar.gz
     tar -xvzf perl-5.24.1.tar.gz
     cd /<source_root>/perl-5.24.1
     ./Configure -des -Dprefix=$HOME/localperl
     make && sudo make install
     cd /usr/bin/
     sudo rm -rf perl
     sudo ln -s $HOME/localperl/bin/perl5.24.1 perl
     perl -v
   ```	
    
   _**Note:**_ If you get the warning `perl: warning: Setting locale failed.` , set LANG environment variable.
   
   ```shell 
     export LANG=C
   ```

#### 1.3) Dependency Build - Install latest CPAN (version 2.16)

   * Check the version of CPAN that is installed.
      ```shell
      perl -MCPAN -le 'print "CPAN Version -> $CPAN::VERSION"'
      ```

   * Install the latest CPAN version - (The -fi flags force install to over-ride some failures).
      ```shell
      sudo cpan -fi Bundle::CPAN
      ```
     * _**Note:** CPAN will ask for some configuration questions the first time it is used.
	  Answers to these questions will vary depending upon the user's location and environment. CPAN is however generally able to 'tune' itself for any environment, and it is usually sufficient to accept the default answer to the questions offered.
	  In the event of difficulty please refer the CPAN documentation link in the references below._

     * _**Note:** Once the CPAN configuration is complete the installation of `Bundle::CPAN` will begin .  Depending on the software already installed, some Perl modules will likely need to be installed or updated. 
	  CPAN will ask to follow sub-dependencies automatically, store data on the system permanently, and will report any test failures (etc.). A working system will generally be obtained by accepting the default answers offered but keeping a note of the errors reported is recommended as they might be useful in later testing._

   * Confirm the version of CPAN  has been updated correctly.
      ```shell
      perl -MCPAN -le 'print "CPAN Version -> $CPAN::VERSION"'
      ```

   * These two modules are bundled with the Perl install - It makes sense bring them up to the latest versions.
      ```shell
      sudo cpan Config::AutoConf
      sudo cpan -fi Path::Tiny
     ```

#### 1.4) Product Build - Perl MongoDB Driver

   * Install prerequisite modules (Respond to dialog questions as they occur by accepting the default)
	  ```shell
	  sudo cpan -fi Authen::SASL::SASLprep Authen::SCRAM::Client JSON::XS BSON
      sudo cpan -fi Class::XSAccessor JSON::MaybeXS namespace::clean boolean UUID::URandom Moo Moo::Role Net::DNS Safe::Isa Sub::Quote Tie::IxHash Type::Library Type::Tiny::XS Type::Utils Types::Standard Encode Digest::MD5 Math::BigInt MIME::Base64  
	  ```
	 * _**Note:** The CPAN repository is subjected to continual updates which leads to occasional intermittent build, and test failures, possibly leading to a dependent module not being installed. Where a module has not been installed, it will first become apparent at run time, or in the testing (below) should a script attempt to access missing code. In such circumstances you can, try to reload the failed module with `sudo cpan <moduleName>`, or find the CPAN build directory (default=`/root/.cpan/build/`) to install it 'by hand', or try to install an older/later module version, or consult the documentation or 'the web' for further advice._
   
   * Build & Install PerlMongoDB driver
	  ```shell
      cd /<source_root>/
	  git clone git://github.com/mongodb/mongo-perl-driver
      cd mongo-perl-driver/
      git checkout v2.0.0
      perl Makefile.PL
      make
      make test
	  sudo make install
	  ```
	 * _**Note:** Most tests will skip unless a MongoDB database is available either on the default localhost and port or on an alternate host:port specified by the MONGOD environment variable._
	 ```shell
	 export MONGOD=localhost:27017
	 ```     

## Step 2: Testing (Optional )

   This testing is based on information on https://metacpan.org/pod/distribution/MongoDB/lib/MongoDB/Tutorial.pod and demonstrates a MongoDB connection to a remote host.  A script (shown below) connects to the host and port (must be set to suit the target environment), and uses a database 'tutorial' and collection 'users' (which can also be edited). Information on MongoDB Installation is available at http://docs.mongodb.org/manual/installation/ .

   The script adds two users to the collection, one of whom likes 'math' and consequently is a geek.  There are some searches on the data, and then the other user is also made a geek, and the data searched again. A sample of the expected output for this is shown below.

   Data in the database accumulates if the script is run multiple times.  To aid testing, a Perl variable '$dropdata' can be set to '1', so the database will be deleted on exit. ( Make this change where it can only affect test database, otherwise important data may be lost).  In addition,  more detailed output can be obtained by setting the Perl variable '$dumper = 1', and sample output for this is also shown below.

   At run time, if a required module is found missing, a message of the form `Can't locate <Directory>>/<Module>.pm in @INC (@INC contains: inc /usr/...` is issued. Installation of the missing module can then be attempted using CPAN commands described above, (perhaps using the `-fi` flags to help force installation).

   To perform the MongoDB tests proceed as follows:-

   * Create a `/<source_root>/` directory (mentioned in a General Note above), and `cd` into it .
      ```shell
      mkdir /<source_root>/
      cd  /<source_root>/
      ```

   * Cut and paste the script (below) into a text file named `/<source_root>/test_MongoDB.pl`

   * Modify the Perl variables $DBhost, $DBport, $DBname, and $DBcolletion to connect with the target MongoDB database, then save the file.

   * Ensure execute permissions are set on the file so it can be run.
      ```shell
      chmod 755 /<source_root>/test_MongoDB.pl
      ```

   * Check the changes made to the Perl script are valid (Response should be `.../test_MongoDB.pl syntax OK`).
      ```shell
      perl -wc /<source_root>/test_MongoDB.pl
      ```

   * Run the script, and compare the results with those shown below.
      ```shell
      perl /<source_root>/test_MongoDB.pl
      ```

   * **OPTIONAL** Make any desired changes to the script and then remove the ` /<source_root>/` directory to tidy up.
      ```shell
      rm -rf  /<source_root>/
      ```

### Reference Files used for Testing

   Perl script for 'cut and paste' into text file 'test_MongoDB.pl'.

```shell
#!/usr/bin/perl
use strict ;
use MongoDB ;
use MongoDB::OID; ;
use Data::Dumper ;
#
# This is a simple test script to demonstrate  MongoDB accessed via a Perl driver. The code is based on information
# available at the below link, and the user is directed there for further explanation :

# https://metacpan.org/pod/distribution/MongoDB/lib/MongoDB/Tutorial.pod


# Configuration variables  (Need to be set to match the existing installation)
# ----------------------------------------------------------------------------
my $DBhost = 'SomeHost' ;    # Configure - to the machine hosting MongoDB.
my $DBport = '27017' ;       # Configure - 27017 is the default host, but site specific configuration may be required.
my $DBname = 'tutorial' ;    # Configure - Should be OK to use 'as is' provided the name does not clash with any existing database
my $DBcollection = 'users' ; # Configure - Should be OK to use 'as is' provided the name does not clash with any existing collection

#  Note: - if variable $dropdata is set to a 'non-empty' value the database and collection will be deleted when this script
#          is run. *** Do not set this variable unless you are sure no important data can be deleted ***.
my $dropData = '0' ; # See Note:- (above)Set this to '1' to delete the collection on exit (so it is empty next time)

my $dumper = '0' ;   # Set this to '1' for detailed output
#
# Add some users to add to the collection - these data can be edited to suit.
# ----------------------------------------------------------------------------
my $u1 = {  "name" => "Eddy",
             "age" => 52,
           "likes" => [qw/skiing math ponies/]
        };
#
my $u2 = {"name" => "Stan" };

#
# Connect to the database_host, connect to the database, and set the collection
# -----------------------------------------------------------------------------
my $client = MongoDB::MongoClient->new(host => "$DBhost", port => "$DBport");
my $db = $client->get_database("$DBname");
my $users = $db->get_collection("$DBcollection" );

# Start the database test
# ----------------------------------------------------------------------------

print("\nAdd two users (Eddy and Stan) and use the Dumper module to print some Details:- \n") ;
print("----------------------------------------------------------------------------------\n");
my $id1 = $users->insert_one( $u1)->inserted_id;
print 'Dumper id1 - $$u1{name} = '.Dumper $id1;

my $id2 = $users->insert_one( $u2)->inserted_id;
print 'Dumper id2 - $$u2{name} = '.Dumper $id2;

print("\nGet a list of the users in the collection :- \n") ;
print("-----------------------------------------------\n") ;
my $all_users = $users->find;
if ( $dumper ) { print 'Dumper all-users = '.Dumper $all_users;}
while (my $all = $all_users->next) { print 'User:'.$all->{'name'}."\n"; }

print("\nGet the name for user user1 :- \n") ;
print("---------------------------------\n");
my $user1 = $users->find({"name" => "$$u1{name}"});
if ( $dumper ) { print 'Dumper user1 = '.Dumper $user1;}
while (my $user = $user1->next) { print 'User1 :'.$user->{'name'}."\n"; }

print("\nFind the geek who likes math (should be user1 only) :- \n") ;
print("---------------------------------------------------------\n");
my $geeks = $users->find({"likes" => "math"});
if ( $dumper ) { print 'Dumper geeks = '.Dumper $geeks ; }
while (my $geek = $geeks->next) { print 'Geek:'.$geek->{'name'}."\n"; }

print("\nMake user2 a geek and change the name accordingly :- \n") ;
print("-------------------------------------------------------\n") ;
print("update_one({\"_id\" => $id2}, {'push' => {'likes' => 'math'}})\n");
print("update_one({\"_id\" => $id2}, {'set' => {'name' => \"$$u2{name} the Geek\"}})\n") ;

$users->update_one({"_id" => $id2}, {'$push' => {'likes' => 'math'}});
$users->update_one({"_id" => $id2}, {'$set' => {'name' => "$$u2{name}".' the Geek'}});

# ... and list the Geeks again ( should now include 'Stan the geek')
print("\nSearch again for the geeks which should now include user2 :- \n") ;
print("---------------------------------------------------------------\n") ;
my $geek2 = $users->find({"likes" => "math"});
if ( $dumper ) { print 'Dumper '.$$u2{name}.' is now a Geek = '.Dumper $geek2 ; }
while (my $geek = $geek2->next) { print 'Geek:'.$geek->{'name'}."\n"; }
#
# *** WARNING *** This next code segment can delete the collection which is useful for testing
#                 purposes.  Be sure not to delete any important data.
if ( $dropData ) {
   my $dropDB = $db->drop;
   print("\n---------------------------------------------------------------\n") ;
   print "Dropped Database - '$DBname' = ".Dumper $dropDB;
   print("---------------------------------------------------------------\n") ;
}
exit ;
#End.
```

   Sample results that should be obtained from running the testMongoDb.pl script with the dumper flag set to off.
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
User:Eddy
User:Stan

Get the name for user user1 :-
---------------------------------
User1 :Eddy

Find the geek who likes math (should be user1 only) :-
---------------------------------------------------------
Geek:Eddy

Make user2 a geek and change the name accordingly :-
-------------------------------------------------------
update_one({"_id" => 559cf20179e8d86f4956d612}, {'push' => {'likes' => 'math'}})
update_one({"_id" => 559cf20179e8d86f4956d612}, {'set' => {'name' => "Stan the Geek"}})

Search again for the geeks which should now include user2 :-
---------------------------------------------------------------
Geek:Eddy
Geek:Stan the Geek
```

   Sample results obtained from running the testMongoDb.pl script with the $dumper variable set to '1'.

```

Add two users (Eddy and Stan) and use the Dumper module to print some Details:- 
----------------------------------------------------------------------------------
Dumper id1 - $$u1{name} = $VAR1 = bless( {
                 'oid' => '55c46945638587752f160621'
               }, 'BSON::OID' );
Dumper id2 - $$u2{name} = $VAR1 = bless( {
                 'oid' => '55c46945638587752f160622'
               }, 'BSON::OID' );

Get a list of the users in the collection :- 
-----------------------------------------------
Dumper all-users = $VAR1 = bless( {
                 '_skip' => 0,
                 '_ns' => 'tutorial.users',
                 '_is_parallel' => 0,
                 '_master' => bless( {
                                       'w' => 1,
                                       'query_timeout' => 30000,
                                       'find_master' => 0,
                                       '_servers' => {},
                                       '_max_bson_wire_size' => 16793600,
                                       'sasl' => 0,
                                       'wtimeout' => 1000,
                                       'j' => 0,
                                       '_readpref_mode' => 0,
                                       'timeout' => 20000,
                                       '_readpref_pingfreq_sec' => 5,
                                       '_readpref_retries' => 3,
                                       '_is_mongos' => 0,
                                       'sasl_mechanism' => 'GSSAPI',
                                       'auto_connect' => 1,
                                       'auto_reconnect' => 1,
                                       'db_name' => 'admin',
                                       'ts' => 0,
                                       'ssl' => 0,
                                       'inflate_dbrefs' => 1,
                                       'port' => '27017',
                                       'host' => 'ww.xx.yy.zz',
                                       'inflate_regexps' => 0,
                                       'min_wire_version' => 0,
                                       'max_wire_version' => 3,
                                       'max_bson_size' => 16777216,
                                       'dt_type' => 'DateTime',
                                       '_max_write_batch_size' => 1000,
                                       '_opts' => {
                                                    'port' => '27017',
                                                    'host' => 'ww.xx.yy.zz'
                                                  }
                                     }, 'MongoDB::MongoClient' ),
                 'partial' => 0,
                 '_query' => bless( [
                                      {},
                                      [],
                                      [],
                                      0
                                    ], 'Tie::IxHash' ),
                 '_tailable' => 0,
                 '_client' => $VAR1->{'_master'},
                 '_limit' => 0,
                 '_agg_batch_size' => 0,
                 '_batch_size' => 0,
                 'slave_okay' => 0,
                 '_request_id' => 0,
                 'immortal' => 0,
                 'started_iterating' => 0
               }, 'MongoDB::Cursor' );
User:Eddy
User:Stan

Get the name for user user1 :- 
---------------------------------
Dumper user1 = $VAR1 = bless( {
                 '_skip' => 0,
                 '_ns' => 'tutorial.users',
                 '_is_parallel' => 0,
                 '_master' => bless( {
                                       'w' => 1,
                                       'query_timeout' => 30000,
                                       'find_master' => 0,
                                       '_servers' => {},
                                       '_max_bson_wire_size' => 16793600,
                                       'sasl' => 0,
                                       'wtimeout' => 1000,
                                       'j' => 0,
                                       '_readpref_mode' => 0,
                                       'timeout' => 20000,
                                       '_readpref_pingfreq_sec' => 5,
                                       '_readpref_retries' => 3,
                                       '_is_mongos' => 0,
                                       'sasl_mechanism' => 'GSSAPI',
                                       'auto_connect' => 1,
                                       'auto_reconnect' => 1,
                                       'db_name' => 'admin',
                                       'ts' => 0,
                                       'ssl' => 0,
                                       'inflate_dbrefs' => 1,
                                       'port' => '27017',
                                       'host' => 'ww.xx.yy.zz',
                                       'inflate_regexps' => 0,
                                       'min_wire_version' => 0,
                                       'max_wire_version' => 3,
                                       'max_bson_size' => 16777216,
                                       'dt_type' => 'DateTime',
                                       '_max_write_batch_size' => 1000,
                                       '_opts' => {
                                                    'port' => '27017',
                                                    'host' => 'ww.xx.yy.zz'
                                                  }
                                     }, 'MongoDB::MongoClient' ),
                 'partial' => 0,
                 '_query' => bless( [
                                      {
                                        'name' => 0
                                      },
                                      [
                                        'name'
                                      ],
                                      [
                                        'Eddy'
                                      ],
                                      0
                                    ], 'Tie::IxHash' ),
                 '_tailable' => 0,
                 '_client' => $VAR1->{'_master'},
                 '_limit' => 0,
                 '_agg_batch_size' => 0,
                 '_batch_size' => 0,
                 'slave_okay' => 0,
                 '_request_id' => 0,
                 'immortal' => 0,
                 'started_iterating' => 0
               }, 'MongoDB::Cursor' );
User1 :Eddy

Find the geek who likes math (should be user1 only) :- 
---------------------------------------------------------
Dumper geeks = $VAR1 = bless( {
                 '_skip' => 0,
                 '_ns' => 'tutorial.users',
                 '_is_parallel' => 0,
                 '_master' => bless( {
                                       'w' => 1,
                                       'query_timeout' => 30000,
                                       'find_master' => 0,
                                       '_servers' => {},
                                       '_max_bson_wire_size' => 16793600,
                                       'sasl' => 0,
                                       'wtimeout' => 1000,
                                       'j' => 0,
                                       '_readpref_mode' => 0,
                                       'timeout' => 20000,
                                       '_readpref_pingfreq_sec' => 5,
                                       '_readpref_retries' => 3,
                                       '_is_mongos' => 0,
                                       'sasl_mechanism' => 'GSSAPI',
                                       'auto_connect' => 1,
                                       'auto_reconnect' => 1,
                                       'db_name' => 'admin',
                                       'ts' => 0,
                                       'ssl' => 0,
                                       'inflate_dbrefs' => 1,
                                       'port' => '27017',
                                       'host' => 'ww.xx.yy.zz',
                                       'inflate_regexps' => 0,
                                       'min_wire_version' => 0,
                                       'max_wire_version' => 3,
                                       'max_bson_size' => 16777216,
                                       'dt_type' => 'DateTime',
                                       '_max_write_batch_size' => 1000,
                                       '_opts' => {
                                                    'port' => '27017',
                                                    'host' => 'ww.xx.yy.zz'
                                                  }
                                     }, 'MongoDB::MongoClient' ),
                 'partial' => 0,
                 '_query' => bless( [
                                      {
                                        'likes' => 0
                                      },
                                      [
                                        'likes'
                                      ],
                                      [
                                        'math'
                                      ],
                                      0
                                    ], 'Tie::IxHash' ),
                 '_tailable' => 0,
                 '_client' => $VAR1->{'_master'},
                 '_limit' => 0,
                 '_agg_batch_size' => 0,
                 '_batch_size' => 0,
                 'slave_okay' => 0,
                 '_request_id' => 0,
                 'immortal' => 0,
                 'started_iterating' => 0
               }, 'MongoDB::Cursor' );
Geek:Eddy

Make user2 a geek and change the name accordingly :- 
-------------------------------------------------------
update_one({"_id" => 55c46945638587752f160622}, {'push' => {'likes' => 'math'}})
update_one({"_id" => 55c46945638587752f160622}, {'set' => {'name' => "Stan the Geek"}})

Search again for the geeks which should now include user2 :- 
---------------------------------------------------------------
Dumper Stan is now a Geek = $VAR1 = bless( {
                 '_skip' => 0,
                 '_ns' => 'tutorial.users',
                 '_is_parallel' => 0,
                 '_master' => bless( {
                                       'w' => 1,
                                       'query_timeout' => 30000,
                                       'find_master' => 0,
                                       '_servers' => {},
                                       '_max_bson_wire_size' => 16793600,
                                       'sasl' => 0,
                                       'wtimeout' => 1000,
                                       'j' => 0,
                                       '_readpref_mode' => 0,
                                       'timeout' => 20000,
                                       '_readpref_pingfreq_sec' => 5,
                                       '_readpref_retries' => 3,
                                       '_is_mongos' => 0,
                                       'sasl_mechanism' => 'GSSAPI',
                                       'auto_connect' => 1,
                                       'auto_reconnect' => 1,
                                       'db_name' => 'admin',
                                       'ts' => 0,
                                       'ssl' => 0,
                                       'inflate_dbrefs' => 1,
                                       'port' => '27017',
                                       'host' => 'ww.xx.yy.zz',
                                       'inflate_regexps' => 0,
                                       'min_wire_version' => 0,
                                       'max_wire_version' => 3,
                                       'max_bson_size' => 16777216,
                                       'dt_type' => 'DateTime',
                                       '_max_write_batch_size' => 1000,
                                       '_opts' => {
                                                    'port' => '27017',
                                                    'host' => 'ww.xx.yy.zz'
                                                  }
                                     }, 'MongoDB::MongoClient' ),
                 'partial' => 0,
                 '_query' => bless( [
                                      {
                                        'likes' => 0
                                      },
                                      [
                                        'likes'
                                      ],
                                      [
                                        'math'
                                      ],
                                      0
                                    ], 'Tie::IxHash' ),
                 '_tailable' => 0,
                 '_client' => $VAR1->{'_master'},
                 '_limit' => 0,
                 '_agg_batch_size' => 0,
                 '_batch_size' => 0,
                 'slave_okay' => 0,
                 '_request_id' => 0,
                 'immortal' => 0,
                 'started_iterating' => 0
               }, 'MongoDB::Cursor' );
Geek:Eddy
Geek:Stan the Geek

---------------------------------------------------------------
Dropped Database - 'tutorial' = $VAR1 = {
          'ok' => '1',
          'dropped' => 'tutorial'
        };
---------------------------------------------------------------

```
### References:

http://search.cpan.org/dist/MongoDB - Source Code download site for Perl MongoDB Driver.

http://www.cpan.org/misc/cpan-faq.html - CPAN Frequently asked questions.

http://docs.mongodb.org/manual/installation - Installation manual for MongoDB database.

http://docs.mongodb.org/ecosystem/drivers/perl - Source  For information about the Perl MongoDB Driver.

https://metacpan.org/pod/distribution/MongoDB/lib/MongoDB/Tutorial.pod - Tutorial for Perl MongoDB Driver.

