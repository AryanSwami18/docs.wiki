# Building PM2

The instructions provided below specify the steps to build [PM2](https://pm2.keymetrics.io/) latest version on Linux on IBM Z for following distributions:
* RHEL (8.10, 9.4)
* SLES (15 SP6, 15.7)
* Ubuntu (22.04, 24.04, 25.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

_**Note:** PM2(v6.0.10) was verified at the time of creation of these instructions_

### 1. Install PM2
#### 1.1. Install dependencies

* RHEL (8.10, 9.4)
```bash
  sudo yum install -y wget tar xz
```

* SLES 15 SP6
```bash
  sudo zypper install -y wget tar xz npm20
```

* SLES 15 SP7
```bash
  sudo zypper install -y wget tar xz npm22
```

* Ubuntu(22.04, 24.04, 25.04)

```bash
  sudo apt-get update
  sudo apt-get install -y wget tar xz-utils
```


* Install Node.js  (For RHEL and Ubuntu)
```bash
  export SOURCE_ROOT=/<source_root>/
  cd $SOURCE_ROOT
  wget https://nodejs.org/dist/v17.5.0/node-v17.5.0-linux-s390x.tar.xz
  tar xf node-v17.5.0-linux-s390x.tar.xz
  mv node-v17.5.0-linux-s390x nodejs
  export PATH=$SOURCE_ROOT/nodejs/bin:$PATH
```

#### 1.2. Install PM2
```bash
  npm install pm2 -g           # For RHEL(8.x, 9.x) and Ubuntu(22.04, 24.04, 25.04)
  sudo npm install pm2 -g      # For SLES(15 SP6, 15 SP7)
```

### 2. Verification(Optional)

#### 2.1. Create a file `app.js`

```js
    var http = require('http');
    var server = http.createServer(function (request, response) {
    response.writeHead(200, {"Content-Type": "text/plain"});
    response.end("Welcome to pm2\n");
    });
    server.listen(8080);
    console.log("Server running at http://127.0.0.1:8080/");
```

#### 2.2. Run the application
```bash
  pm2 start app.js
```
_**Note:** The application server will be started and serving at `http://127.0.0.1:8080/`._

#### 2.3. Monitor the application

```bash
  pm2 monit
```

### References
- <http://pm2.keymetrics.io/>
