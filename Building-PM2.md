# Building PM2

The instructions provided below specify the steps to build PM2 latest version on Linux on IBM Z for following distributions:
* RHEL (6.10, 7.3, 7.4, 7.5)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Installing PM2
#### 1.1) Install dependencies
     
  * RHEL (6.10, 7.3, 7.4, 7.5)
  ```bash
    sudo yum install wget tar 
  ```

  * SLES (12 SP3, 15)
  ```bash
    sudo zypper install wget tar 
  ```
  
  * Ubuntu(16.04, 18.04)
  ```bash
    sudo apt-get update
    sudo apt-get install wget tar 
  ```

  * Build GCC 4.8.2 (RHEL 6.10 only)
  ```bash
    cd /<source_root>/
    sudo yum install -y make gcc gcc-c++ binutils-devel bzip2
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

  * Install Node.js 

     * RHEL(6.10) 
  
       ```bash
       cd /<source_root>/
	   wget https://nodejs.org/dist/v6.6.0/node-v6.6.0-linux-s390x.tar.gz 
	   tar -xvf node-v6.6.0-linux-s390x.tar.gz
       mv node-v6.6.0-linux-s390x nodejs
       export PATH=$PATH:/<source_root>/nodejs/bin
       ```

     * RHEL(7.3, 7.4, 7.5), Ubuntu(16.04, 18.04) and SLES(12 SP3, 15)
 
       ```bash
       wget https://nodejs.org/dist/v8.11.3/node-v8.11.3-linux-s390x.tar.gz
	   tar -xvf node-v8.11.3-linux-s390x.tar.gz
	   mv node-v8.11.3-linux-s390x nodejs
	   export PATH=/<source_root>/nodejs/bin:$PATH
       ```

#### 1.2) Install PM2

  ```bash
  npm install pm2 -g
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
