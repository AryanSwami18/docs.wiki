# Building Theia

The DRAFT instructions provided below specify the steps to build [Theia](https://github.com/theia-ide/theia) version 0.3.10 on Linux on IBM Z for following distributions:  

*    RHEL (7.4, 7.5)
*    SLES (12 SP3)
*    Ubuntu (16.04, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


### Step 1: Install dependencies

*    RHEL (7.4, 7.5)

     ```
     sudo yum install -y make tar wget git unzip curl expat-devel zlib-devel libcurl-devel file hostname perl-Digest-SHA.s390x xz-lzma-compat
     ```

*    SLES (12 SP3)

     ```
     sudo zypper install -y git curl make wget tar unzip zlib-devel libexpat-devel libcurl-devel
     ```
    
*    Ubuntu (16.04, 18.04)

     ```
     sudo apt-get update
     sudo apt-get install make golang-1.10 curl tar wget git unzip phantomjs build-essential libexpat-dev libcurl4-openssl-dev zlib1g-dev python
     export PATH=/usr/lib/go-1.10/bin:$PATH
     export QT_QPA_PLATFORM=offscreen
     ```

*    Install Nodejs v8+
     ```
     cd /<source_root>/
     wget https://nodejs.org/dist/v8.9.4/node-v8.9.4-linux-s390x.tar.gz
     tar xzf node-v8.9.4-linux-s390x.tar.gz
     export PATH=/<source_root>/node-v8.9.4-linux-s390x/bin:$PATH
     ```

*    Install Yarn
     ```
     npm install -g yarn@1.2.1
     ```

*    Other dependencies ( Only for RHEL and SLES )

      * Install Go -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) .

      * Install PhantomJS -- Instructions for building PhantomJS can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-PhantomJS) .  
Make sure PhantomJS is available in PATH environment variable.


### Step 2: Download Theia source code
```bash
  cd /<source_root>/
  git clone https://github.com/theia-ide/theia
  cd theia/
  git checkout v0.3.10
```
	
### Step 3: Build the package
```bash
  cd /<source_root>/theia
  yarn
```
Above command will fail with the following error as Electron is not supported on s390x. Please ignore the same as browser version does not require Electron and continue with next command.
```
Error: Failed to find Electron v1.8.2-beta.5 for linux-s390x at https://github.com/electron/electron/releases/download/v1.8.2-beta.5/electron-v1.8.2-beta.5-linux-s390x.zip
```
```bash
  yarn run build
```

### Step 4: Build vscode-ripgrep and dugite-native

*  Install vscode-ripgrep
   ```bash
   cd /<source_root>/
   wget https://static.rust-lang.org/dist/rust-1.29.0-s390x-unknown-linux-gnu.tar.gz
   tar -xzf rust-1.29.0-s390x-unknown-linux-gnu.tar.gz
   cd rust-1.29.0-s390x-unknown-linux-gnu
   sudo ./install.sh
   cargo install ripgrep --version 0.9.0
   export PATH=$HOME/.cargo/bin:$PATH
   cp -a $HOME/.cargo/bin /<sorce_root>/theia/node_modules/vscode-ripgrep/
   ```

*  Install dugite-native
   ```bash
   cd /<source_root>/
   git clone https://github.com/desktop/dugite-native.git
   cd dugite-native/
   git checkout v2.17.0
   cp ./script/build-arm64.sh ./script/build-s390x.sh
   git submodule update --init --recursive
   ```
    * Make changes to `/<source_root>/dugite-native/script/build-s390x.sh`
      ```diff
      @@ -6,27 +6,44 @@
       SOURCE=$1
       DESTINATION=$2
       BASEDIR=$3
      -
      +GIT_LFS_VERSION=2.4.0
       mkdir -p $DESTINATION
      
      -docker run --rm --privileged multiarch/qemu-user-static:register --reset
      -docker run -it \
      ---mount type=bind,source=$BASEDIR,target=$BASEDIR \
      ---mount type=bind,source=$DESTINATION,target=$DESTINATION \
      --e "SOURCE=$SOURCE" \
      --e "DESTINATION=$DESTINATION" \
      --w=$BASEDIR \
      ---rm multiarch/debian-debootstrap:arm64-jessie sh $BASEDIR/script/build-arm64-git.sh
      -cd - > /dev/null
      +echo " -- Building git at $SOURCE to $DESTINATION"
      +
      +cd $SOURCE
      +make clean
      +DESTDIR="$DESTINATION" make strip install prefix=/ \
      +    NO_PERL=1 \
      +    NO_TCLTK=1 \
      +    NO_GETTEXT=1 \
      +    NO_OPENSSL=1 \
      +    NO_INSTALL_HARDLINKS=1 \
      +    CC='gcc' \
      +    CFLAGS='-Wall -g -O2 -fstack-protector --param=ssp-buffer-size=4 -Wformat -Werror=format-security -U_FORTIFY_SOURCE' \
      +    LDFLAGS='-Wl,-Bsymbolic-functions -Wl,-z,relro'
      +
      +echo "-- Removing server-side programs"
      +rm "$DESTINATION/bin/git-cvsserver"
      +rm "$DESTINATION/bin/git-receive-pack"
      +rm "$DESTINATION/bin/git-upload-archive"
      +rm "$DESTINATION/bin/git-upload-pack"
      +rm "$DESTINATION/bin/git-shell"
      +
      +echo "-- Removing unsupported features"
      +rm "$DESTINATION/libexec/git-core/git-svn"
      +rm "$DESTINATION/libexec/git-core/git-remote-testsvn"
      +rm "$DESTINATION/libexec/git-core/git-p4"
      +chmod 777 "$DESTINATION/libexec/git-core"
      
       echo "-- Building Git LFS"
       go get github.com/git-lfs/git-lfs
       GOPATH=`go env GOPATH`
       cd $GOPATH/src/github.com/git-lfs/git-lfs
       git checkout "v${GIT_LFS_VERSION}"
      -$GOPATH/src/github.com/git-lfs/git-lfs/script/bootstrap -arch arm64 -os linux
      +$GOPATH/src/github.com/git-lfs/git-lfs/script/bootstrap -arch s390x -os linux
       echo "-- Bundling Git LFS"
      -GIT_LFS_FILE=$GOPATH/src/github.com/git-lfs/git-lfs/bin/releases/linux-arm64/git-lfs-$GIT_LFS_VERSION/git-lfs
      +GIT_LFS_FILE=$GOPATH/src/github.com/git-lfs/git-lfs/bin/releases/linux-s390x/git-lfs-$GIT_LFS_VERSION/git-lfs
       SUBFOLDER="$DESTINATION/libexec/git-core"
       cp $GIT_LFS_FILE $SUBFOLDER
      ```
    * Make changes to `/<source_root>/dugite-native/script/build.sh`

      ```diff
      @@ -19,5 +19,5 @@ elif [ "$TARGET_PLATFORM" == "arm64" ]; then
         bash "$DIR/build-arm64.sh" $SOURCE $DESTINATION $BASEDIR
       else
         echo "Unable to build Git for platform $TARGET_PLATFORM"
      -  exit 1
      +  bash "$DIR/build-s390x.sh" $SOURCE $DESTINATION $BASEDIR
       fi
      ```

    * Make changes to `/<source_root>/dugite-native/script/package.sh`
      ```diff
      @@ -39,7 +39,8 @@ elif [ "$TARGET_PLATFORM" == "arm64" ]; then
         LZMA_FILE="dugite-native-$VERSION-arm64.lzma"
       else
         echo "Unable to package Git for platform $TARGET_PLATFORM"
      -  exit 1
      +  GZIP_FILE="dugite-native-$VERSION-s390x.tar.gz"
      +  LZMA_FILE="dugite-native-$VERSION-s390x.lzma"
       fi
      ```
    * Build dugite-native 
      ```
      cd /<source_root>/dugite-native
      bash ./script/build.sh
      bash ./script/package.sh
      ```

    * Replace dugite-native binary
      ```
      rm -rf /<source_root>/theia/node_modules/dugite/git/*
      cp /<source_root>/dugite-native/output/dugite-native-v2.17.0-s390x.tar.gz /<source_root>/theia/node_modules/dugite/git
      cd /<source_root>/theia/node_modules/dugite/git
      tar -xzf dugite-native-v2.17.0-s390x.tar.gz
      ```

### Step 5: Testing(Optional)

* Make changes to `/<source_root>/theia/package.json`

```diff
@@ -47,7 +47,7 @@
     "build:clean": "run prepare",
     "docs": "run docs \"@theia/!(example-)*\"",
     "test": "yarn test:theia && yarn test:electron && yarn test:browser",
-    "test:theia": "run test \"@theia/!(example-)*\" --stream --concurrency 1",
+    "test:theia": "run test \"@theia/!(example-)*\" --parallel",
     "test:browser": "yarn rebuild:browser && run test \"@theia/example-browser\"",
     "test:electron": "yarn rebuild:electron && run test \"@theia/example-electron\"",
     "rebuild:clean": "rimraf .browser_modules",
```

* Run test cases

```
cd /<source_root>/theia
yarn test
```
**Note:** 
1. Test failures due to timeout, can be resolved by re-running particular test.
2. Tests `@theia/git` and `@theia/extension-manager` are failing on s390x and Intel x86.

### Step 6: Verification      

* Run the browser-based example application

```bash    
cd /<source_root>/theia/examples/browser
yarn run start --hostname 0.0.0.0
```
_**Note:** You can view the Theia console at `http://<HOST_IP>:<PORT>/`._ 

    
## References:
https://github.com/theia-ide/theia