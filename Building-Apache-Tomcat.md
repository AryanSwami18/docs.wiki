<!---PACKAGE:Apache Tomcat--->
<!---DISTRO:SLES 12:8.5.11--->
<!---DISTRO:SLES 11:8.5.11--->
<!---DISTRO:RHEL 7.1:8.5.11--->
<!---DISTRO:RHEL 6.6:8.5.11--->
<!---DISTRO:Ubuntu 16.x:8.5.11--->

# Building Apache Tomcat

Below versions of Apache Tomcat are available in respective distributions at the time of this recipe creation:

*    RHEL   6.8 has `6.0.24`
*    RHEL   7.1 has `7.0.54`
*    RHEL   (7.2 and 7.3) have `7.0.69`
*    SLES   12 has `7.0.68`
*    SLES   12 SP1 has `8.032`
*    SLES   12 SP2 has `8.036`
*    Ubuntu 16.04 has `8.0.32`
*    Ubuntu 16.10 has `8.0.37`

The instructions provided below specify the steps to build Apache Tomcat v8.5.11 on IBM z Systems for following distributions:

* RHEL (6.8, 7.1, 7.2, 7.3)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing Apache Tomcat
#### 1.1) Install the Dependencies


 *	RHEL 6.8
	```
		sudo yum install -y wget git tar java-1.8.0-ibm-devel make gcc
	```

 *	RHEL (7.1, 7.2, 7.3)

	With IBM SDK:

	```
		sudo yum install -y wget git tar java-1.8.0-ibm-devel make gcc
	```  

	With OpenJDK:  
	```
		sudo yum install -y wget git tar java-1.8.0-openjdk-devel make gcc
	```

 *	SLES 11 SP4  
	```
		sudo zypper install -y wget tar git-core make gcc
	```

	* To install IBM Java 8, download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.

 *	SLES 12  

	With IBM SDK:

	```
		sudo zypper install -y wget git-core tar make gcc
	```

	* To install IBM Java 8, download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.

	With OpenJDK:  
	```
		sudo zypper install -y wget git-core tar java-1_7_0-openjdk-devel make gcc
	```

 *	SLES (12 SP1, 12 SP2)

	With IBM SDK:

	```
		sudo zypper install -y wget git-core tar java-1_8_0-ibm-devel make gcc
	```

	With OpenJDK:  
	```
		sudo zypper install -y wget git-core tar java-1_8_0-openjdk-devel make gcc
	```

 *  Ubuntu (16.04, 16.10)

	With IBM SDK:

			sudo apt-get update
			sudo apt-get install -y tar git make gcc ant wget
			
	* Install IBM Java 8, download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

	With OpenJDK:

			sudo apt-get update
			sudo apt-get install -y openjdk-8-jdk tar git make gcc ant

						

* Install OpenSSL version 1.0.2j using following steps

             cd /<source_root>/
             git clone https://github.com/openssl/openssl.git
             cd openssl
             git checkout OpenSSL_1_0_2j
			 
             ./config --prefix=/usr --openssldir=/usr/local/openssl shared
             make
             sudo make install

* Install Ant using following steps (For RHEL (6.8, 7.1, 7.2, 7.3) and SLES (11 SP4, 12, 12 SP1, 12 SP2) only.)

    Download a binary distribution of Ant from:
		http://ant.apache.org/bindownload.cgi
			
			cd /<source_root>/
			wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.9.6-bin.tar.gz 
			tar -zxvf apache-ant-1.9.6-bin.tar.gz

#### 1.2) Set Environment Variables
* Set JAVA_HOME and PATH

			export JAVA_HOME=<path to Java installation directory>
			export PATH=$JAVA_HOME/bin:$PATH
					
* Set ANT_HOME and PATH (For RHEL (6.8, 7.1, 7.2, 7.3) and SLES (11 SP4, 12, 12 SP1, 12 SP2) only.)

			export ANT_HOME=/<source_root>/apache-ant-1.9.6
			export PATH=$PATH:$ANT_HOME/bin
        
#### 1.3) Build and Install Apache Tomcat
* Get the source
    
			cd /<source_root>/
			git clone https://github.com/apache/tomcat85.git
			cd /<source_root>/tomcat85
			git checkout TOMCAT_8_5_11
		
* Create build properties file

			cd /<source_root>/tomcat85
			cp build.properties.default build.properties
		
* Build Tomcat source

			ant


**Note:** `ant` command will download dependencies, when executed the first time. Ensure that you have write permissions to the folder where the dependencies are saved.


* Run Tests (Optional)

			ant test


**Note:** When using IBM Java we may face this error while trying to run tests

			The certificate issued by CN=DST Root CA X3, O=Digital Signature Trust Co. is not trusted

* To remedy that, we need to add the certificate of 'Digital Signature Trust Co.' to the keystore. Create a file named cert1.crt with the following contents. Make sure that there are no spaces at the beginning of any line.

   ```
   -----BEGIN CERTIFICATE-----
   MIIEkjCCA3qgAwIBAgIQCgFBQgAAAVOFc2oLheynCDANBgkqhkiG9w0BAQsFADA/
   MSQwIgYDVQQKExtEaWdpdGFsIFNpZ25hdHVyZSBUcnVzdCBDby4xFzAVBgNVBAMT
   DkRTVCBSb290IENBIFgzMB4XDTE2MDMxNzE2NDA0NloXDTIxMDMxNzE2NDA0Nlow
   SjELMAkGA1UEBhMCVVMxFjAUBgNVBAoTDUxldCdzIEVuY3J5cHQxIzAhBgNVBAMT
   GkxldCdzIEVuY3J5cHQgQXV0aG9yaXR5IFgzMIIBIjANBgkqhkiG9w0BAQEFAAOC
   AQ8AMIIBCgKCAQEAnNMM8FrlLke3cl03g7NoYzDq1zUmGSXhvb418XCSL7e4S0EF
   q6meNQhY7LEqxGiHC6PjdeTm86dicbp5gWAf15Gan/PQeGdxyGkOlZHP/uaZ6WA8
   SMx+yk13EiSdRxta67nsHjcAHJyse6cF6s5K671B5TaYucv9bTyWaN8jKkKQDIZ0
   Z8h/pZq4UmEUEz9l6YKHy9v6Dlb2honzhT+Xhq+w3Brvaw2VFn3EK6BlspkENnWA
   a6xK8xuQSXgvopZPKiAlKQTGdMDQMc2PMTiVFrqoM7hD8bEfwzB/onkxEz0tNvjj
   /PIzark5McWvxI0NHWQWM6r6hCm21AvA2H3DkwIDAQABo4IBfTCCAXkwEgYDVR0T
   AQH/BAgwBgEB/wIBADAOBgNVHQ8BAf8EBAMCAYYwfwYIKwYBBQUHAQEEczBxMDIG
   CCsGAQUFBzABhiZodHRwOi8vaXNyZy50cnVzdGlkLm9jc3AuaWRlbnRydXN0LmNv
   bTA7BggrBgEFBQcwAoYvaHR0cDovL2FwcHMuaWRlbnRydXN0LmNvbS9yb290cy9k
   c3Ryb290Y2F4My5wN2MwHwYDVR0jBBgwFoAUxKexpHsscfrb4UuQdf/EFWCFiRAw
   VAYDVR0gBE0wSzAIBgZngQwBAgEwPwYLKwYBBAGC3xMBAQEwMDAuBggrBgEFBQcC
   ARYiaHR0cDovL2Nwcy5yb290LXgxLmxldHNlbmNyeXB0Lm9yZzA8BgNVHR8ENTAz
   MDGgL6AthitodHRwOi8vY3JsLmlkZW50cnVzdC5jb20vRFNUUk9PVENBWDNDUkwu
   Y3JsMB0GA1UdDgQWBBSoSmpjBH3duubRObemRWXv86jsoTANBgkqhkiG9w0BAQsF
   AAOCAQEA3TPXEfNjWDjdGBX7CVW+dla5cEilaUcne8IkCJLxWh9KEik3JHRRHGJo
   uM2VcGfl96S8TihRzZvoroed6ti6WqEBmtzw3Wodatg+VyOeph4EYpr/1wXKtx8/
   wApIvJSwtmVi4MFU5aMqrSDE6ea73Mj2tcMyo5jMd6jmeWUHK8so/joWUoHOUgwu
   X4Po1QYz+3dszkDqMp4fklxBwXRsW10KXzPMTZ+sOPAveyxindmjkW8lGy+QsRlG
   PfZ+G6Z6h7mjem0Y+iWlkYcV4PIWL1iwBi8saCbGS5jN2p8M+X+Q7UNKEkROb3N6
   KOqkqm57TH2H3eDJAkSnh6/DNFu0Qg==
   -----END CERTIFICATE-----
   ```

* Add the certificate to the list of trusted certificates in the keystore

		yes | sudo $JAVA_HOME/bin/keytool -import -alias DigiSign -keystore $JAVA_HOME/jre/lib/security/cacerts -file cert1.crt -keypass <keypass> -storepass <storepass>

Unless it has been changed earlier, the default keypass and storepass is 'changeit'.

**Note:** There are a few test case failures which are also seen on x86. These can be ignored.

* Set CATALINA_HOME and PATH

			export CATALINA_HOME=/<source_root>/tomcat85/output/build
			export PATH=$PATH:$CATALINA_HOME/bin
			
* Run the tomcat server

			cd $CATALINA_HOME/bin
			sh catalina.sh start		
	
## References:
* http://tomcat.apache.org/
* http://tomcat.apache.org/download-85.cgi
* https://github.com/apache/tomcat/blob/trunk/BUILDING.txt
* https://tomcat.apache.org/tomcat-8.5-doc/manager-howto.html
