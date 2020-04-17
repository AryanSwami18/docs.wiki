# Building V8 6.0

The instructions provided below specify the steps to build V8 JavaScript engine version 6.0 on Linux on IBM Z for following distributions:
*	Ubuntu (16.04)

More information on the V8 JavaScript engine is available at [the V8 website](https://developers.google.com/v8/intro)

_**General Notes:**_

 * When following the steps below, please use a standard permission user unless otherwise specified.

 * A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you would like to place it.


## Step 1: Installing Pre-requisties

#### 1.1) Issue the following commands to install pre-built dependencies

  * Ubuntu (16.04)
    ```shell
    sudo apt-get update
    sudo apt-get install -y git subversion make tar wget gcc g++ python python3
    ```    

#### 1.2) Create a temporary installation directory

  ```shell
  mkdir /<source_root>
  ```

#### 1.3)  Clone depot_tools from the Chromium project, as it contains a number of tools needed to build V8 6.0

  ```shell
  cd /<source_root>/
  git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
  export PATH=$(pwd)/depot_tools:$PATH
  export VPYTHON_BYPASS="manually managed python not supported by chrome operations"
  ```

#### 1.4) Create and apply patch for `depot_tools/fetch.py`

  ```shell
  cd /<source_root>/
  ```
  ``` diff
diff --git a/fetch.py b/fetch.py
index 285015e..9929d5e 100755
--- a/fetch.py
+++ b/fetch.py
@@ -255,6 +255,19 @@ def handle_args(argv):
       props)


+def to_str(bytes_or_str):
+  """ convert bytes_or_str to str so that it can be
+  used by json.load which expects str"""
+  if sys.version_info[:3] < (3,0):
+    val = bytes_or_str
+  else:
+    if isinstance(bytes_or_str, bytes):
+      val = bytes_or_str.decode('utf-8')
+    else:
+      val = bytes_or_str
+  return val
+
+
 def run_config_fetch(config, props, aliased=False):
   """Invoke a config's fetch method with the passed-through args
   and return its json output as a python object."""
@@ -267,14 +280,14 @@ def run_config_fetch(config, props, aliased=False):
   cmd = [sys.executable, config_path + '.py', 'fetch'] + props
   result = subprocess.Popen(cmd, stdout=subprocess.PIPE).communicate()[0]

-  spec = json.loads(result)
+  spec = json.loads(to_str(result))
   if 'alias' in spec:
     assert not aliased
     return run_config_fetch(
         spec['alias']['config'], spec['alias']['props'] + props, aliased=True)
   cmd = [sys.executable, config_path + '.py', 'root']
   result = subprocess.Popen(cmd, stdout=subprocess.PIPE).communicate()[0]
-  root = json.loads(result)
+  root = json.loads(to_str(result))
   return spec, root



  ```
  ``` shell
  patch -p1 < patch -d depot_tools
  ```
## Step 2: Building and Installing V8

#### 2.1) Obtain the V8 source code

  ```shell
  cd /<source_root>/
  fetch v8
  cd v8/
  ```
	
_**Note:** If you get the below error while running 'fetch v8'. Ignore it and continue with the recipe if a folder 'v8' already exists._
	
  ```
  Error: Command 'download_from_google_storage --no_resume --platform=linux* --no_auth --bucket chromium-clang-format -s v8/buildtools/linux64/clang-format.sha1'
  ```
#### 2.2) Select the version to be built

  ```shell
  git checkout 6.0.318
  ```
  _**Note:**_ If the above git checkout aborts due to file overwriting error,re-run git checkout with -f flag.

#### 2.3) Fetch source code for dependent libraries

  ```shell
  gclient sync
  ```
_**Note:**_ If the above step ends prompts you to run 'python gypfiles/gyp_v8', please go ahead and execute the same.


#### 2.4) Build V8 Library

  ```shell
  make s390x -j4 werror=no
  ```
#### 2.5) Build V8 shared library

  ```shell
  make s390x -j4 library=shared werror=no
  ```

 The 64-bit shared library will be output as `v8/out/s390x.release/lib.target/libv8.so`.

#### 2.6) V8 header files will be required to build products invoking the V8 APIs. Issue the following commands to install the header files

  ```shell
  cd /<source_root>/v8
  sudo cp -vR include/* /usr/include/
  ``` 

  Change the file permissions of the following files to 644

  *  `sudo chmod 644 /usr/include/libplatform/libplatform.h`
  *  `sudo chmod 644 /usr/include/v8*h`

#### 2.7) Install the V8 libraries into `/usr/local/lib/` for Ubuntu (16.04)

  ```shell
  cd /<source_root>/v8
  sudo cp -v out/s390x.release/lib.target/lib*.so /usr/local/lib/
  sudo chmod -f 755 /usr/local/lib/libv8.so
  sudo cp -v out/s390x.release/obj.target/src/lib*.a /usr/local/lib/
  ```
  Follow below Instructions 

  ```shell
  sudo cp -v out/s390x.release/obj.target/third_party/icu/lib*.a /usr/local/lib/
  sudo chmod -f 755 /usr/local/lib/libicu*.so
  sudo chmod -f 644 /usr/local/lib/libv8*.a
  ```

#### 2.8) List shared libraries
    
  ```shell
  sudo /sbin/ldconfig -v
  ```

#### 2.9) Check that the sample shell can be invoked and that it displays the expected V8 version. To exit from the shell, enter `quit()`

  ```shell
  /<source_root>/v8/out/s390x.release/v8_shell
  ```

#### 2.10)**(Optional)** Once you have installed the V8 libraries and header files outside `/<source_root>/` then `/<source_root>/` may be deleted

## References

- [Official website for the V8 JavaScript engine](https://developers.google.com/v8/intro)
