# Building Snappy-Java

Below versions of Snappy-Java are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.6, 7.7, 7.8) have `1.1.2.4`
*    Ubuntu 16.04 has `1.1.2.1-2`
*    Ubuntu 18.04 has `1.1.4-1`
*    Ubuntu 19.10 has `1.1.7.2-1`

[Snappy-Java](https://github.com/xerial/snappy-java) is a library that provides Java bindings for the popular [snappy](http://google.github.io/snappy/) compression engine from Google. The [latest release in Maven Central](http://search.maven.org/#artifactdetails|org.xerial.snappy|snappy-java|1.1.7|bundle) already contains support for Linux on IBM Z.

If you are running a Java application on Linux on z Systems that already bundles an older version of Snappy-Java, you can simply replace it with [the Snappy-Java 1.1.7 JAR file](http://repo1.maven.org/maven2/org/xerial/snappy/snappy-java/1.1.7/) from Maven Central. You may need to update the class path of the application, and potentially other meta-data used by the application to locate and load the JAR file.

The instructions provided below specify the steps to build Snappy Java 1.1.7 on Linux on IBM Z for following distributions:

 * RHEL (7.6, 7.7, 7.8, 8.0, 8.1)
 * SLES (12 SP4, 12 SP5, 15 SP1) 
 * Ubuntu (16.04, 18.04)

_**General Notes:**_ 	

* _When following the steps below please use a standard permission user unless otherwise specified._
	 
* _A directory `/<source_root>/` will be referred to in these instructions. This is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Snappy-Java

#### 1.1) Build using script

If you want to build Snappy-Java using manual steps, go to Step 1.2.

Use the following commands to build Snappy-Java using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Snappy-Java). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Snappy-Java/1.1.7/build_snappyjava.sh
# Build Snappy-Java
bash build_snappyjava.sh
```

If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install the dependencies
```
export SOURCE_ROOT=/<source_root>/
```
  * RHEL (7.6, 7.7, 7.8)
  ```
  sudo yum install -y  automake which autoconf libtool pkgconfig gcc-c++ libstdc++-static git wget tar make patch curl java-1.8.0-ibm.s390x java-1.8.0-ibm-devel.s390x
  ```
  * RHEL 8.0
  ```
  sudo yum install -y automake which cmake autoconf libtool pkgconfig gcc-c++-8.2.1 libstdc++-static-8.2.1 git wget tar make patch curl java-1.8.0-openjdk java-1.8.0-openjdk-devel
  ```
   * RHEL 8.1
  ```
  sudo yum install -y  automake which autoconf libtool pkgconfig gcc-c++ libstdc++-static git wget tar make patch curl java-1.8.0-ibm.s390x java-1.8.0-ibm-devel.s390x cmake
  ```
   
  * SLES (12 SP4, 12 SP5, 15 SP1)
  ```
  sudo zypper install -y automake autoconf libtool pkg-config gcc-c++ git-core wget tar make patch which curl net-tools cmake
  sudo zypper install -y --auto-agree-with-licenses java-1_8_0-ibm-devel
  ```

  * Ubuntu (16.04, 18.04)
  ```    
  sudo apt-get update
  sudo apt-get install -y openjdk-8-jdk automake autoconf libtool pkg-config git wget tar make patch cmake curl
  ```

  * Install Cmake 3.1.0 (Only for RHEL (7.6, 7.7, 7.8))
  ```
  cd $SOURCE_ROOT
  wget http://www.cmake.org/files/v3.1/cmake-3.1.0.tar.gz
  gzip -d cmake-3.1.0.tar.gz
  tar xvf cmake-3.1.0.tar
  cd cmake-3.1.0
  ./configure --prefix=/cmake-3.1.0/cmake
  make && sudo make install
  export PATH=$SOURCE_ROOT/cmake-3.1.0/bin:$PATH
  ```
 
   _**Note:**_ On RHEL 7, you will need the RHEL Optional and Supplementary repositories set up in order to install the libstdc++-static and IBM JDK packages. See this article for more information: [Adding RHEL Optional and Supplementary Repositories](https://github.com/linux-on-ibm-z/docs/wiki/Adding-RHEL-Optional-and-Supplementary-Repositories).
   
#### 1.3) Check out the Snappy-Java source code:
    
   ```
    cd $SOURCE_ROOT
    git clone https://github.com/xerial/snappy-java.git
    cd snappy-java
    git checkout 1.1.7
   ```

#### 1.4) Set the JAVA_HOME environment variable
        
   ```
   export JAVA_HOME=/<path where IBM Java SDK is installed>/   # RHEL (7.6, 7.7, 7.8, 8.1) 
   export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk            # RHEL 8.0
   export JAVA_HOME=/usr/lib64/jvm/java-1_8_0-ibm-1.8.0        # SLES 
   export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-s390x          # Ubuntu
   export PATH=$JAVA_HOME/bin:$PATH
   ```     

#### 1.5) Issue this command to checkout the source code for Snappy, build the C++ code as well as the Java classes, and use Scala SBT to package the binaries into a JAR file
   ```
   make IBM_JDK_7=1 USE_GIT=1 GIT_SNAPPY_BRANCH=1.1.7 GIT_REPO_URL=https://github.com/google/snappy.git 
   ``` 

   _**Note:**_ In case of `make` command fails for any reason, first apply `make clean` and then restart `make`. Otherwise the build will try to continue with an incomplete source tree and it will keep failing. 
This command will also run some unit tests to ensure that the JAR file works.     

_**Note:**_ In some distributions you may get a warning while running the make command as 
`Warning: Java version mismatch between PATH and JAVA_HOME/JDK_HOME, sbt will use the one in PATH
Either: fix your PATH, remove JAVA_HOME/JDK_HOME`,
In such case you will need to set additional parameter using 
`export JDK_HOME=/<path where IBM Java SDK is installed>/`

#### 1.6) Issue this command to ensure that libsnappyjava.so is not linked against libstdc++.so and libgcc_s.so:
   ```
    ldd target/snappy-1.1.7-Linux-s390x/libsnappyjava.so
   ```
   * Check dynamic library links as a results of above ldd command 

        ```
        libm.so.6 => /lib64/libm.so.6 
        libc.so.6 => /lib64/libc.so.6 
        /lib/ld64.so.1 
        ```
   * In case of RHEL 6.10 another two libraries will be linked  

        ```
        libstdc++.so.6 => /usr/lib64/libstdc++.so.6 
        libgcc_s.so.1 => /lib64/libgcc_s.so.1 
        ```        

   _**Note:**_ The resulting JAR file can be found under snappy-java/target/ as snappy-java-1.1.7.jar. It is used to add it to the class path of any Java project that uses the snappy compression engine (e.g. Cassandra). It works as a drop-in replacement for any copy of Snappy-Java that comes with the Java project.

## Step 2: Testing 
	
#### 2.1) Example to test Snappy-Java 1.1.7 library:

   Create Test.java in target folder, compile and run Test.java as shown below :

   ```
        import org.xerial.snappy.*;
        public class Test {
            public static void main(String[] args) {
                try {
                    String input = "Hello snappy-java! Snappy-java is a JNI-based wrapper of " + 
						"Snappy, a fast compresser/decompresser.";
					byte[] compressed = Snappy.compress(input.getBytes("UTF-8"));
					byte[] uncompressed = Snappy.uncompress(compressed);

					String result = new String(uncompressed, "UTF-8");
					System.out.println(result);
                } catch(Exception e){
                         System.out.println(e);
                }
            }
        }
   ```
   Compile java example: `javac -cp ".:snappy-java-1.1.7.jar" Test.java`

   Run example: `java -cp ".:snappy-java-1.1.7.jar" Test`

   Following ouput should be observed:

   ```Hello snappy-java! Snappy-java is a JNI-based wrapper of Snappy, a fast compresser/decompresser.```
    
