<!---PACKAGE:Deis Workflow Buildpacks--->
<!---DISTRO:UBUNTU 16.04:2--->

# Building Deis Buildpacks

Deis Workflow supports use of Heroku [buildpacks](https://deis.com/docs/workflow/applications/using-buildpacks/). However Heroku buildpacks use x86 packaged binaries which need to be rebuilt on Linux on Z systems.

For Java, Gradle, Grails, Play, Closure, Scala and Multi buildpacks ensure you have s390x openjdk-1.8.0.tar.gz hosted on an accessible HTTP server

To build and package OpenJDK
```
sudo apt-get install openjdk-8-jdk
mkdir /tmp/openjdk1.8
cp -rL /usr/lib/jvm/java-8-openjdk-s390x/* /tmp/openjdk1.8
cd /tmp/openjdk1.8
tar czf openjdk-1.8.0.tar.gz ./*
```

* Building [Heroku Java Buildpack](https://github.com/heroku/heroku-buildpack-java)
 * Fork the repository and specify JDK_URL_1_8 in ```bin/compile``` to your hosted JDK
  ```
JDK_URL_1_8="http://<your HTTP server>/openjdk-1.8.0.tar.gz
  ```
 * Commit the changes back to your repository
 
* Building [Heroku Gradle Buildpack](https://github.com/heroku/heroku-buildpack-gradle)
 * Fork the repository and specify JDK_URL_1_8 in ```bin/compile``` to your hosted JDK
  ```
JDK_URL_1_8="http://<your HTTP server>/openjdk-1.8.0.tar.gz
  ```
 * Commit the changes back to your repository

* Building [Heroku Grails Buildpack](https://github.com/heroku/heroku-buildpack-grails)
 * Fork the repository and specify JDK_URL_1_8 in ```bin/compile``` to your hosted JDK
  ```
JDK_URL_1_8="http://<your HTTP server>/openjdk-1.8.0.tar.gz
  ```
 * Commit the changes back to your repository

* Building [Heroku Play Buildpack](https://github.com/heroku/heroku-buildpack-play)
 * Fork the repository and specify JDK_URL_1_8 in ```bin/compile``` to your hosted JDK
  ```
JDK_URL_1_8="http://<your HTTP server>/openjdk-1.8.0.tar.gz
  ```
 * Commit the changes back to your repository

* Building [Heroku Closure Buildpack](https://github.com/heroku/heroku-buildpack-clojure)
 * Fork the repository and specify JDK_URL_1_8 in ```bin/compile``` to your hosted JDK
  ```
JDK_URL_1_8="http://<your HTTP server>/openjdk-1.8.0.tar.gz
  ```
 * Commit the changes back to your repository

* Building [Heroku Scala Buildpack](https://github.com/heroku/heroku-buildpack-scala)
 * Fork the repository and specify JDK_URL_1_8 in ```bin/compile``` to your hosted JDK
  ```
JDK_URL_1_8="http://<your HTTP server>/openjdk-1.8.0.tar.gz
  ```
 * Commit the changes back to your repository

* Building [Heroku Multi Buildpack](https://github.com/heroku/heroku-buildpack-multi)
 * No changes are required for this buildpack

[Linux on Z systems Cloud Foundry buildpack recipes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Cloud-Foundry-Buildpacks) can be utilized to build Nodejs, Ruby, Python, PHP and Go buildpacks. Some specific changes for Deis compatible buildpack are noted below which must be followed in addition to what the recipes demand. These changes are noted below:

* [Building Cloud Foundry Ruby Buildpack](https://github.com/linux-on-ibm-z/docs/wiki/Building-Cloud-Foundry-Ruby-Buildpack)
 * Follow the instruction and also comment this line in ```bin/compile``` script prior to building the buildpack
  ```
#$BP_DIR/compile-extensions/bin/check_stack_support
  ```

* [Building Cloud Foundry Go Buildpack](https://github.com/linux-on-ibm-z/docs/wiki/Building-Cloud-Foundry-Go-Buildpack)
 * Follow the instruction and also comment this line in ```bin/compile``` script prior to building the buildpack
  ```
#$BUILDPACK_PATH/compile-extensions/bin/check_stack_support
  ```

* [Building Cloud Foundry Node.js Buildpack](https://github.com/linux-on-ibm-z/docs/wiki/Building-Cloud-Foundry-Node.js-Buildpack)
 * Follow the instruction and comment this line in ```bin/compile``` script
  ```
#exit(44) unless system("#{compile_extensions_dir}/bin/check_stack_support")
  ```
  
* [Building Cloud Foundry Python Buildpack](https://github.com/linux-on-ibm-z/docs/wiki/Building-Cloud-Foundry-Python-Buildpack)
 * Follow the instruction and comment this line in ```bin/compile``` script
  ```
#$ROOT_DIR/compile-extensions/bin/check_stack_support
  ```
  
* [Building Cloud Foundry PHP Buildpack](https://github.com/linux-on-ibm-z/docs/wiki/Building-Cloud-Foundry-PHP-Buildpack)
 * Follow the instruction and comment this line in ```bin/compile``` script
  ```
#$BP/compile-extensions/bin/check_stack_support
  ```
 * Modify this line in ```extensions/composer/extension.py``` script
  ```
cmd =['/tmp/build/php/bin/php -d extension=/tmp/build/php/lib/php/extensions/no-debug-non-zts-20151012/phar.so -d extension=/tmp/build/php/lib/php/extensions/no-debug-non-zts-20151012/json.so /tmp/build/php/bin/composer.phar']
  ``` 

# Test your buildpack
Here is an example on how to use these buildpacks
```
git clone https://github.com/deis/example-clojure-ring.git
cd example-clojure-ring
deis create test-clojure
deis config:set BUILDPACK_URL=https://github.com/<your_github_userid>/heroku-buildpack-clojure.git -a test-clojure
git push deis master
```  