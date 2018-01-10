# Building PM2

The instructions provided below specify the steps to build PM2 version 2.9.1 on Linux on IBM Z for following distributions:
* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
* SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.04, 17.10)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _At the time of creation of these installation steps, latest version was `2.9.1`, you can also use `npm install pm2 -g` to install latest version of PM2._

## Step 1: Installing PM2
#### 1.1) Build GCC 4.8.2 (RHEL 6.9 only)
     
```bash
   cd /<source_root>/
   sudo yum install -y wget tar make gcc gcc-c++ binutils-devel bzip2
   wget http://ftp.gnu.org/gnu/gcc/gcc-4.8.2/gcc-4.8.2.tar.bz2
   bunzip2 gcc-4.8.2.tar.bz2
   tar xvf gcc-4.8.2.tar
   cd gcc-4.8.2/   
   ./contrib/download_prerequisites
   cd /<source_root>/
   mkdir gccbuild
   cd gccbuild/
   ../gcc-4.8.2/configure --prefix=$HOME/install/gcc-4.8.2 --enable-shared --disable-multilib --enable-threads=posix --with-system-zlib --enable-languages=c,c++
   make
   sudo make install
   export PATH=$HOME/install/gcc-4.8.2/bin:$PATH
   export LD_LIBRARY_PATH=$HOME/install/gcc-4.8.2/lib64:$LD_LIBRARY_PATH   
```

#### 1.2) Install Node.js

* RHEL (6.9, 7.1, 7.2, 7.3, 7.4), SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)

  Download the IBM Node.js SDK for Linux on System Z 64-bit binary from [here](https://developer.ibm.com/node/sdk/) and use the command below to install Node.js
  ```bash
  chmod +x ibm-6.12.2.0-node-v6.12.2-linux-s390x.bin
  ./ibm-6.12.2.0-node-v6.12.2-linux-s390x.bin
  ```
  _**Note:**_
  * _Node.js requires [Java IBM SDK](https://developer.ibm.com/javasdk/downloads/sdk8/) to be installed._
  
Follow screen instruction to install `Node.js` to a folder (for example, `IBM_NODE_HOME`) and set PATH
  ```bash
  export PATH=$PATH:<IBM_NODE_HOME>/ibm/node/bin
  ```

* Ubuntu (16.04, 17.04, 17.10)
 
 ```bash
 sudo apt-get install nodejs npm
 sudo ln -s `which nodejs` /usr/local/bin/node
 ```

#### 1.3) Install PM2

* RHEL (6.9, 7.1, 7.2, 7.3, 7.4), SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
  ```bash
  npm install pm2@2.9.1 -g
  ```

* Ubuntu (16.04, 17.04, 17.10)
  ```bash
  sudo npm install pm2@2.9.1 -g
  ```

## Step 2: Verification(Optional)

#### 2.1) Create a file `app.js`

  ```js
  var http = require('http');
  var server = http.createServer(function (request, response) {
  response.writeHead(200, {"Content-Type": "text/plain"});
  response.end("Welcome to pm2\n");
  });
  server.listen(8080);
  console.log("Server running at http://127.0.0.1:8080/");
  ```           

#### 2.2) Run the application 

  ```bash     
  pm2 start app.js
  ```

  _**Note:** The application server will be started and serving at `http://127.0.0.1:8080/`._
    
#### 2.3) Monitor the application

  ```bash
  pm2 monit
  ```
      
### References:
 http://pm2.keymetrics.io/

