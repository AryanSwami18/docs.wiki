# Building Kibana

The instructions provided below specify the steps to install [Kibana](https://www.elastic.co/products/kibana) 7.5.1 on Linux on IBM Z for following distributions:

* RHEL (7.5, 7.6, 7.7)
* SLES 12 SP4
* Ubuntu (16.04, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing Kibana

### 1) Build using script

If you want to build Kibana using manual steps, go to STEP 2.

Use the following commands to build Kibana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Kibana). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/7.5.1/build_kibana.sh

# Build Kibana
bash build_kibana.sh
```

If the build completes successfully, go to STEP 7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2) Install build dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.5, 7.6, 7.7)

  ```bash
  sudo yum install -y autoconf automake bzip2 gcc-c++ git gzip libtool make openssl-devel python tar wget zlib-devel patch
  ```

  * Install GCC 4.9.4 for Node.js

    ```bash
    cd $SOURCE_ROOT
    wget http://ftp.gnu.org/gnu/gcc/gcc-4.9.4/gcc-4.9.4.tar.gz
    tar xzf gcc-4.9.4.tar.gz
    cd gcc-4.9.4/
    ./contrib/download_prerequisites
    mkdir build
    cd build/
    ../configure --enable-shared --disable-multilib --enable-threads=posix --with-system-zlib --enable-languages=c,c++
    make
    sudo make install
    export PATH=/usr/local/bin:$PATH
    export LD_LIBRARY_PATH=/usr/local/lib64:$LD_LIBRARY_PATH
    rm -rf $SOURCE_ROOT/gcc-4.9.4
    ```

* SLES 12 SP4

  ```bash
  sudo zypper install -y curl git gcc-c++ gzip libopenssl-devel make python tar wget patch
  ```

* Ubuntu (16.04, 18.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y curl git g++ gzip libssl-dev make python tar wget patch
  ```

#### 3) Install Node.js 10.15.2

```bash
cd $SOURCE_ROOT
sudo mkdir -p /usr/local/lib/nodejs
wget https://nodejs.org/dist/v10.15.2/node-v10.15.2-linux-s390x.tar.gz
sudo tar xzvf node-v10.15.2-linux-s390x.tar.gz -C /usr/local/lib/nodejs
sudo ln -s /usr/local/lib/nodejs/node-v10.15.2-linux-s390x/bin/* /usr/bin/
```

#### 4) Install Yarn

```bash
cd $SOURCE_ROOT
curl -o- -L https://yarnpkg.com/install.sh | bash
export PATH="$HOME/.yarn/bin:$HOME/.config/yarn/global/node_modules/.bin:$PATH"
```

#### 5) Installing Kibana

* Download Kibana

  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/elastic/kibana.git
  cd kibana
  git checkout v7.5.1
  ```

* Create patch file `kibana_patch.diff`:

 ```diff
 diff --git a/bin/kibana b/bin/kibana
 index 558facb9da..8da4393438 100755
 --- a/bin/kibana
 +++ b/bin/kibana
 @@ -14,7 +14,7 @@ while [ -h "$SCRIPT" ] ; do
  done

  DIR="$(dirname "${SCRIPT}")/.."
 -NODE="${DIR}/node/bin/node"
 +NODE="/usr/bin/node"
  test -x "$NODE"
  if [ ! -x "$NODE" ]; then
    echo "unable to find usable node.js executable."
 diff --git a/package.json b/package.json
 index 6e8c604..b26782d 100644
 --- a/package.json
 +++ b/package.json
 @@ -292,7 +292,7 @@
      "@types/boom": "^7.2.0",
      "@types/chance": "^1.0.0",
      "@types/cheerio": "^0.22.10",
 -    "@types/chromedriver": "^2.38.0",
 +    "@types/chromedriver": "^2.33.2",
      "@types/classnames": "^2.2.9",
      "@types/d3": "^3.5.43",
      "@types/dedent": "^0.7.0",
 @@ -363,7 +363,7 @@
      "chance": "1.0.18",
      "cheerio": "0.22.0",
      "chokidar": "3.2.1",
 -    "chromedriver": "79.0.0",
 +    "chromedriver": "2.33.2",
      "classnames": "2.2.6",
      "dedent": "^0.7.0",
      "delete-empty": "^2.0.0",
 ```

  ```bash
  git apply kibana_patch.diff
  ```

* Create patch file `register_git_hook.diff` (Only for RHEL)
```diff
diff --git a/src/dev/register_git_hook/register_git_hook.js b/src/dev/register_git_hook/register_git_hook.js
index a619220..bdb3e2d 100644
--- a/src/dev/register_git_hook/register_git_hook.js
+++ b/src/dev/register_git_hook/register_git_hook.js
@@ -37,7 +37,7 @@ const writeFileAsync = promisify(writeFile);
 async function getPrecommitGitHookScriptPath(rootPath) {
   // Retrieves the correct location for the .git dir for
   // every git setup (including git worktree)
-  const gitDirPath = (await gitRevParseAsync(['--git-common-dir'])).trim();
+  const gitDirPath = (await gitRevParseAsync(['--git-dir'])).trim();

   return resolve(rootPath, gitDirPath, 'hooks/pre-commit');
 }
```

 ```bash
  git apply register_git_hook.diff
  ```

* Bootstrap Kibana

  ```bash
  yarn kbn bootstrap --oss
  ```

* Build Kibana

  ```bash
  cd $SOURCE_ROOT/kibana
  yarn build --skip-os-packages --oss
  ```

#### 6) Install Kibana

```bash
cd $SOURCE_ROOT/kibana
sudo mkdir /usr/share/kibana/
sudo tar -xzf target/kibana-oss-7.5.1-SNAPSHOT-linux-x86_64.tar.gz -C /usr/share/kibana --strip-components 1
sudo ln -sf /usr/share/kibana/bin/* /usr/bin/

sudo groupadd [username]
sudo chown [username]:[username] -R /usr/share/kibana/
```

#### 7) Start Kibana

Kibana requires an Elasticsearch instance to be running.

Set Kibana home directory `export KIBANA_HOME=/usr/share/kibana/`. You may start Kibana and also update the Kibana configuration file `$KIBANA_HOME/config/kibana.yml`.

```bash
kibana
```

Open your browser and go to `https://<HOST_IP>:5601` to make sure the Kibana installation works.

**Note:** For more information regarding configuring Kibana, please visit [here](https://www.elastic.co/guide/en/kibana/7.5/settings.html).

## References

<https://www.elastic.co/products/kibana>  
