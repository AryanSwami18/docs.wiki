### Building Hibernate

The instructions provided below specify the steps to build Hibernate 5.2.15 on the Linux on IBM Z for the following distributions:

* RHEL (7.3, 7.4, 7.5)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)


_**General Notes:**_  
*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Install the Dependencies
		     	
* RHEL (7.3, 7.4, 7.5)
	
   ```bash	
   sudo yum install -y git java-1.8.0-openjdk java-1.8.0-openjdk-devel boost-locale glibc-common
   ```

* SLES 12 SP3

   ```bash	 
   sudo zypper install -y git java-1_8_0-openjdk java-1_8_0-openjdk-devel libicu-devel libboost_locale1_54_0 perl-Encode-Locale  gcc-locale glibc-locale   
   ``` 
   
* SLES 15

   ```bash	 
   sudo zypper install -y git java-1_8_0-openjdk java-1_8_0-openjdk-devel libicu-devel libboost_locale1_66_0 perl-Encode-Locale  gcc-locale glibc-locale
   ``` 
	
* Ubuntu (16.04, 18.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y git openjdk-8-jdk wget liblocales-perl libghc-old-locale-dev locales-all libboost-locale-dev locales
  ```	
### Step 2: Set Environment Variables

  ```bash
  export JAVA_HOME=/<path to java>/
  export PATH=$JAVA_HOME/bin:$PATH 
  export JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8     
  export _JAVA_OPTIONS=-Xmx10g                     
  export LANG=en_US.UTF-8
  ```
  

### Step 3: Build and install Hibernate
  * Get the source

    ```bash
    cd /<source_root>/
    git clone git://github.com/hibernate/hibernate-orm.git
    cd hibernate-orm
    git checkout 5.2.15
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
@@ -251,10 +251,10 @@ subprojects { subProject ->
 		task.jvmArgs += [
 				'-XX:+HeapDumpOnOutOfMemoryError',
 				"-XX:HeapDumpPath=${project.file( "${project.buildDir}/OOM-dump.hprof" ).absolutePath}",
-				'-XX:MetaspaceSize=512M'
+				'-XX:MetaspaceSize=1024M'
 		]
 
-		task.maxHeapSize = '2G'
+		task.maxHeapSize = '10G'
 
 		task.systemProperties['hibernate.test.validatefailureexpected'] = true
 		task.systemProperties += System.properties.findAll { it.key.startsWith( "hibernate.") }
```

### References  
https://github.com/hibernate/hibernate-orm/tree/5.2.15
