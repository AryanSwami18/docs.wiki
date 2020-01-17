### Building Alfresco

The instructions provided below specify the steps to build [Alfresco](https://www.alfresco.com/) version 5.2 on Linux on IBM Z for following distributions:  
*	RHEL (6.10, 7.4, 7.5, 7.6)  
*	SLES (12 SP4, 15)  
*	Ubuntu (16.04, 18.04, 19.04)  

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Alfresco
#### 1) Install dependencies  

  * RHEL 6.10
  
	With IBM SDK:
		
		sudo yum install -y wget tar subversion  java-1.8.0-ibm.s390x  java-1.8.0-ibm-devel.s390x

  * RHEL (7.4, 7.5, 7.6)
  
    With IBM SDK:
		
		sudo yum install -y wget tar subversion java-1.8.0-ibm-devel.s390x java-1.8.0-ibm.s390x
			
    With AdoptOpenJDK(OpenJDK8 with Hotspot):
		
		sudo yum install -y wget tar subversion 
	    wget https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u181-b13/OpenJDK8U-jdk_s390x_linux_hotspot_8u181b13.tar.gz
		tar -xvzf OpenJDK8U-jdk_s390x_linux_hotspot_8u181b13.tar.gz

  * SLES (12 SP4, 15)
  
	With IBM SDK:
			
		sudo zypper install -y wget tar subversion java-1_8_0-ibm java-1_8_0-ibm-devel
			
	With AdoptOpenJDK(OpenJDK8 with Hotspot):
		
		sudo zypper install -y wget tar subversion 
	    wget https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u181-b13/OpenJDK8U-jdk_s390x_linux_hotspot_8u181b13.tar.gz
		tar -xvzf OpenJDK8U-jdk_s390x_linux_hotspot_8u181b13.tar.gz
		sudo ln -s /usr/lib64/libffi.so.4 /usr/lib64/libffi.so.6 (SLES 12-SP4 only)
		sudo ln -s /usr/lib64/libffi.so.7 /usr/lib64/libffi.so.6 (SLES 15 only)
		
  * Ubuntu (16.04, 18.04, 19.04)
  
	With IBM SDK:
			
		sudo apt-get update
		sudo apt-get install -y wget tar subversion
	
	*  Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).
	

	With AdoptOpenJDK(OpenJDK8 with Hotspot):
		
		sudo apt-get install -y wget tar subversion 
	    wget https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u181-b13/OpenJDK8U-jdk_s390x_linux_hotspot_8u181b13.tar.gz
		tar -xvzf OpenJDK8U-jdk_s390x_linux_hotspot_8u181b13.tar.gz
_**Note:**_
* At the time of creation of these build instructions, Alfresco was verified with AdoptOpenJDK (8u181).
* There is a known issue with IBM SDK on server start. For details click [here](https://issues.alfresco.com/jira/browse/ALF-10799).


#### 2)  Install Maven

	wget https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
	tar -xvzf apache-maven-3.3.9-bin.tar.gz

#### 3) Get Alfresco Source code
    
	cd  /<source_root>/
	svn co https://svn.alfresco.com/repos/alfresco-open-mirror/alfresco/COMMUNITYTAGS/5.2.g/
	
#### 4)  Remove or comment on the line 31 of the file:	./5.2.g/root/projects/solr4/source/java/org/alfresco/solr/AlfrescoSolrCloseHook.java

		File is shown as:
        ......
	    29 import java.util.Set;
 	    30
        31 //import com.sun.org.apache.xpath.internal.operations.Bool;
     	32 import org.alfresco.solr.tracker.ModelTracker;
        ......


#### 5) Set Environment Variables
 
	export M2_HOME=<path to apache-maven>
	export JAVA_HOME=<path to java>
	export PATH=$M2_HOME/bin:$JAVA_HOME/bin:$PATH
	export MAVEN_OPTS="-Xmx1024m "

#### 6) Build and Install Alfresco (Skipping Test cases)
		
	cd /<source_root>/5.2.g/root/
	mvn clean install -DskipTests	
        
   On successful build following wars will be created on the below mentioned paths

 *  `/<source_root>/5.2.g/root/projects/web-client/target/alfresco.war`
 *  `/<source_root>/5.2.g/root/projects/server-root/target/ROOT.war`
 *  `/<source_root>/5.2.g/root/projects/solr4/target/solr4.war`
 *  `/<source_root>/5.2.g/root/projects/solr/source/solr/instance/apache-solr-1.4.1.war`
 *  `/<source_root>/5.2.g/root/projects/solr/target/solr.war`
		
	

## Step 2 Testing ( Optional )

	cd /<source_root>/5.2.g/root/
	mvn clean install -fn
		
It was observed that some test cases failed when executed from top of the source tree.
All these test cases passed when executed individually.
	
_**Note**_:
If you are using IBM JDK following test case failures will be seen. These are not related to IBM Z Systems.
	
 * EncryptorTest
 * KeyStoreKeyProviderTest
 * MLAnalayserTest
 * AlfrescoFTSQParserPluginTest
	
### Reference:

https://www.alfresco.com/	
