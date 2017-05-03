### Building Hibernate

The instructions provided below specify the steps to build Hibernate 5.2.9 on the IBM z Systems for the following distributions:

* RHEL (6.9, 7.1, 7.2, 7.3)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10)


_**General Notes:**_  
*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Install the Dependencies

* RHEL 6.9
		
    With IBM SDK:
			
        sudo yum install -y git java-1.8.0-ibm java-1.8.0-ibm-devel boost-devel.s390x boost.s390x 
				     	
* RHEL (7.1, 7.2, 7.3)
		
    With IBM SDK:

        sudo yum install -y git java-1.8.0-ibm java-1.8.0-ibm-devel boost-locale.s390x glibc-common
			
    With Open JDK:
		
        sudo yum install -y git java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x boost-locale.s390x glibc-common

* SLES 11 SP4
		
    With IBM SDK:
		
        sudo zypper install -y git wget boost-devel gcc-locale glibc-locale libicu-devel
			
    *  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

* SLES 12
		
    With IBM SDK:
		
        sudo zypper install -y git wget libicu-devel libboost_locale1_54_0 perl-Encode-Locale gcc-locale glibc-locale
			
    *  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link
   			
* SLES (12 SP1, 12 SP2)
		
    With IBM SDK:
		
        sudo zypper install -y git java-1_8_0-ibm java-1_8_0-ibm-devel libicu-devel libboost_locale1_54_0 perl-Encode-Locale gcc-locale glibc-locale
			
    With Open JDK:
		 
        sudo zypper install -y git java-1_8_0-openjdk java-1_8_0-openjdk-devel libicu-devel libboost_locale1_54_0 perl-Encode-Locale  gcc-locale glibc-locale    
		
* Ubuntu (16.04, 16.10)
	
    With IBM SDK:   

        sudo apt-get update
        sudo apt-get install -y git wget liblocales-perl libghc-old-locale-dev locales-all libboost-locale-dev locales
			
    *  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

    	
    With Open JDK:
	
        sudo apt-get update
        sudo apt-get install -y git openjdk-8-jdk wget liblocales-perl libghc-old-locale-dev locales-all libboost-locale-dev locales
			
### Step 2: Set Environment Variables

  ```bash
     export JAVA_HOME=<path to java>
     export PATH=$JAVA_HOME/bin:$PATH 
     export JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8 (for RHEL, SLES)
     export _JAVA_OPTIONS=-Xmx10g
     export LANG=en_US.UTF-8
  ```
  

### Step 3: Build and install Hibernate
  * Get the source

     ```bash
        cd /<source_root>/
        git clone git://github.com/hibernate/hibernate-orm.git
        cd hibernate-orm
        git checkout 5.2.9
    ```

  * Build Hibernate  
    ```bash
	 mkdir -p $HOME/.gem/jruby/1.9
     ./gradlew build -x :documentation:renderGettingStartedGuides -x :documentation:renderIntegrationGuide -x :documentation:renderUserGuide -x test
    ```  
	
### Step 4: Run Testcases (Optional)
   
   ```bash
     ./gradlew test -Dtests.haltonfailure=false --continue
   ```  

_**Note:** If  `hibernate-core:test` module  fails due to memory issues, edit the `build.gradle` file as below_

```diff
+++ b/build.gradle
@@ -229,10 +229,10 @@ subprojects { subProject ->
                task.jvmArgs += [
                                '-XX:+HeapDumpOnOutOfMemoryError',
                                "-XX:HeapDumpPath=${project.file( "${project.buildDir}/OOM-dump.hprof" ).absolutePath}",
-                               '-XX:MetaspaceSize=512M'
+                               '-XX:MetaspaceSize=1024M'
                ]

-               task.maxHeapSize = '2G'
+               task.maxHeapSize = '10G'

                task.systemProperties['hibernate.test.validatefailureexpected'] = true
                task.systemProperties += System.properties.findAll { it.key.startsWith( "hibernate.") }
```
	


_**Note:** Following faliures are observed in hibernate-core module when built with IBM SDK:_
  * testSetLockModeDifferentFromNONELogAWarnMessageWhenTheDialectUseFollowOnLockingIsTrue and testSetLockModeNONEDoNotLogAWarnMessageWhenTheDialectUseFollowOnLockingIsTrue from CriteriaLockingTest module
  * testQuerySetLockModeNONEDoNotLogAWarnMessageWhenTheDialectUseFollowOnLockingIsTrue from LockNoneWarmingTest module
  * testMessageException from PostgreSQL81DialectTestCase module
  * 43 test cases due to `mokito` exceptions.
  
The above failures are also observed on Intel x86 and can be ignored.


### References  
https://github.com/hibernate/hibernate-orm/tree/5.2.9