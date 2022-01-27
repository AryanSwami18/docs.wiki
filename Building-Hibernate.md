### Building Hibernate

_**Note**_: These instructions are no longer maintained. Please refer [here](https://www.ibm.com/community/z/open-source-software/) for latest information.

The instructions provided below specify the steps to build [Hibernate](http://hibernate.org/orm/) 5.4.10 on the Linux on IBM Z for the following distributions:

_**ATTENTION!!! This version of the package uses an older version of Log4j. Please see details [here](https://logging.apache.org/log4j/2.x/security.html), for the updates on security vulnerabilities.**_

* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)


_**General Notes:**_  
*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Install the Dependencies

* RHEL (7.5, 7.6, 7.7, 8.0)

   ```bash
   sudo yum install -y git boost-locale glibc-common wget
   ```

* SLES 12 SP4

   ```bash	 
   sudo zypper install -y git libicu-devel libboost_locale1_54_0 perl-Encode-Locale  gcc-locale glibc-locale tar gzip wget
   ```

* SLES (15 SP1)

   ```bash	 
   sudo zypper install -y git libicu-devel libboost_locale1_66_0 perl-Encode-Locale  gcc-locale glibc-locale tar gzip wget
   ```

* Ubuntu (16.04, 18.04, 19.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y git wget liblocales-perl libghc-old-locale-dev locales-all libboost-locale-dev locales
  ```

 * Download and install AdoptOpenJDK 11 (With Hotspot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux).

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
    export SOURCE_ROOT=/<source_root>/
    cd $SOURCE_ROOT
    git clone git://github.com/hibernate/hibernate-orm.git
    cd hibernate-orm
    git checkout 5.4.10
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

_**Note 1:** If  `hibernate-core:test` module  fails due to memory issues, edit the `gradle/java-module.gradle` file as below_

```diff
@@ -169,10 +169,10 @@ tasks.withType( Test.class ).all { task ->
        task.jvmArgs += [
                        '-XX:+HeapDumpOnOutOfMemoryError',
                        "-XX:HeapDumpPath=${file( "${buildDir}/OOM-dump.hprof" ).absolutePath}",
-                       '-XX:MetaspaceSize=512M'
+                       '-XX:MetaspaceSize=1024M'
        ]

-       task.maxHeapSize = '4G'
+       task.maxHeapSize = '10G'

        task.systemProperties['hibernate.test.validatefailureexpected'] = true
```

_**Note 2:** Test module `hibernate-core:test` might fail on initial run, to re-run a module:_

```bash
./gradlew hibernate-core:test test
```

### References  
https://github.com/hibernate/hibernate-orm/tree/5.4.10
