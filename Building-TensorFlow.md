# Building TensorFlow

The instructions provided below specify the steps to build TensorFlow version 1.8.0 on Linux on IBM Z for the following distributions:  

* Ubuntu (16.04, 18.04)

### _**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing TensorFlow v1.8.0
 
#### 1.1) Install the dependencies

  * Ubuntu 16.04
 ```shell
  sudo apt-get update  
  sudo apt-get install -y pkg-config zip g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven openjdk-8-jdk python-pip python-virtualenv swig python-dev libcurl3-dev python-mock python-scipy bzip2 glibc* python-sklearn python-numpy patch 
  sudo easy_install pip==18.0  
  sudo pip install wheel backports.weakref portpicker futures grpc enum34  
  sudo pip install numpy==1.13.3  
 ```
 
   * Ubuntu 18.04
 ```shell  
  sudo apt-get update  
  sudo apt-get install -y pkg-config zip g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven openjdk-8-jdk python-pip python-virtualenv python-numpy swig python-dev libcurl3-dev python-mock python-scipy bzip2 glibc* python-sklearn patch  
  sudo pip install wheel backports.weakref portpicker futures grpc enum34  
 ```  

#### 1.2)  Build Bazel

* Download Bazel  
  ```shell  
   cd /<source_root>/  
   mkdir bazel && cd bazel  
   wget https://github.com/bazelbuild/bazel/releases/download/0.12.0/bazel-0.12.0-dist.zip  
   unzip bazel-0.12.0-dist.zip  
   chmod -R +w .  
  ```  

* Build Bazel  

  ```shell  
  bash ./compile.sh  
  export PATH=$PATH:/<source_root>/bazel/output/  
  ```  
  
  _**Note:** While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space`, apply below patch._  
  
  * Create a patch file `/<source_root>/bazel/scripts/bootstrap/patch_compile.diff` with the following contents:
  ```diff  
  @@ -114,7 +114,7 @@ function java_compilation() {
       cat "$paramfile" >&2
     fi
  
  -  run "${JAVAC}" -classpath "${classpath}" -sourcepath "${sourcepath}" \
  +  run "${JAVAC}" -J-Xms1g -J-Xmx1g -classpath "${classpath}" -sourcepath "${sourcepath}" \
         -d "${output}/classes" -source "$JAVA_VERSION" -target "$JAVA_VERSION" \
         -encoding UTF-8 "@${paramfile}"
  ```  

  * Apply the patch file  
  ```shell  
  cd /<source_root>/bazel/scripts/bootstrap/
  patch compile.sh < patch_compile.diff
  ```  

#### 1.3)  Build TensorFlow

* Download source code
  ```shell
  cd /<source_root>/
  git clone https://github.com/linux-on-ibm-z/tensorflow.git
  cd tensorflow
  git checkout v1.8.0-s390x
  ```  

* Configure    

  ```shell
  ./configure  
  Extracting Bazel installation...
  You have bazel 0.12.0- (@non-git) installed.
  Please specify the location of python. [Default is /usr/bin/python]:


  Found possible Python library paths:
    /usr/local/lib/python2.7/dist-packages
    /usr/lib/python2.7/dist-packages
  Please input the desired Python library path to use.  Default is [/usr/local/lib/python2.7/dist-packages]

  Do you wish to build TensorFlow with jemalloc as malloc support? [Y/n]: Y
  jemalloc as malloc support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with Google Cloud Platform support? [Y/n]: N
  No Google Cloud Platform support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with Hadoop File System support? [Y/n]: N
  No Hadoop File System support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with Amazon S3 File System support? [Y/n]: N
  No Amazon S3 File System support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with Apache Kafka Platform support? [Y/n]: N
  No Apache Kafka Platform support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with XLA JIT support? [y/N]: N
  No XLA JIT support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with GDR support? [y/N]: N
  No GDR support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with VERBS support? [y/N]: N
  No VERBS support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with OpenCL SYCL support? [y/N]: N
  No OpenCL SYCL support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with CUDA support? [y/N]: N
  No CUDA support will be enabled for TensorFlow.

  Do you wish to download a fresh release of clang? (Experimental) [y/N]: N
  Clang will not be downloaded.

  Do you wish to build TensorFlow with MPI support? [y/N]: N
  No MPI support will be enabled for TensorFlow.

  Please specify optimization flags to use during compilation when bazel option "--config=opt" is specified [Default is -march=native]:


  Would you like to interactively configure ./WORKSPACE for Android builds? [y/N]: N
  Not configuring the WORKSPACE for Android builds.

  Preconfigured Bazel build configs. You can use any of the below by adding "--config=<>" to your build command. See tools/bazel.rc for more details.
        --config=mkl            # Build with MKL support.
        --config=monolithic     # Config for mostly static monolithic build.
  Configuration finished
  ```  

##### 1.3.1)  Build without vectorization   
    
     bazel --host_jvm_args="-Xms512m" --host_jvm_args="-Xmx1024m" build -c opt //tensorflow/tools/pip_package:build_pip_package
         

#### 1.4)  Build TensorFlow wheel and install TensorFlow  

  ```shell
   cd /<source_root>/tensorflow
   bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_wheel
   sudo pip install /tmp/tensorflow_wheel/tensorflow-1.8.0-cp27-cp27mu-linux_s390x.whl
  ```  

## Step 2: Verify TensorFlow (Optional)  
* Run TensorFlow from command Line   

  ```shell
   $ cd /<source_root>/
   $ python
    >>> import tensorflow as tf
    >>> hello = tf.constant('Hello, TensorFlow!')
    >>> sess = tf.Session()
    >>> print(sess.run(hello))
        Hello, TensorFlow!
    >>> a = tf.constant(10)
    >>> b = tf.constant(32)
    >>> print(sess.run(a + b))
       42
    >>>  
  ```  

## Step 3: Execute Test Suite (Optional)  

* Run complete testsuite  

  ```shell
  bazel --host_jvm_args="-Xms512m" --host_jvm_args="-Xmx1024m" test --test_timeout 300,450,1200,3600 --build_tests_only -- //tensorflow/... -//tensorflow/compiler/... -//tensorflow/core/platform/cloud/... -//tensorflow/contrib/lite/... -//tensorflow/contrib/cloud/... -//tensorflow/java/...
  ```
  _**Note:**_ We are skipping some test-modules due to an issue related to boringssl : `#error Unknown target CPU` [#14039](https://github.com/tensorflow/tensorflow/issues/14039) as well as an issue related to java : `Building Java resource jar failed `[#19770](https://github.com/tensorflow/tensorflow/issues/19770).
  
* Run individual test 
  ```shell
  bazel test  -c opt  --incompatible_load_argument_is_label=false --incompatible_disallow_uncalled_set_constructor=false  //tensorflow/<module_name>:<testcase_name>
  ```  
    For example,   
    ```shell
    bazel test  -c opt  --incompatible_load_argument_is_label=false --incompatible_disallow_uncalled_set_constructor=false  //tensorflow/python/kernel_tests:topk_op_test
    ```  
 
  _**Note:**_       
  _1. Below tests fail on s390x as they import saved data which was generated for Little Endian. Hence these failures can be ignored:_   
     `//tensorflow/c:c_api_test`  
     `//tensorflow/cc/saved_model:loader_test`   
     `//tensorflow/contrib/predictor:saved_model_predictor_test`  
     `//tensorflow/contrib/session_bundle:bundle_shim_py_test`  
     `//tensorflow/contrib/session_bundle:bundle_shim_test`  
     `//tensorflow/contrib/session_bundle:session_bundle_py_test`  
     `//tensorflow/contrib/session_bundle:session_bundle_test`  
     `//tensorflow/contrib/predictor:predictor_factories_test`  
     `//tensorflow/python/feature_column:feature_column_test`  
     `//tensorflow/core/grappler/costs:graph_properties_test`    
     `//tensorflow/core/profiler/internal:tfprof_show_test`  
     `//tensorflow/core/profiler/internal:tfprof_stats_test`  
     `//tensorflow/core/profiler/internal:tfprof_tensor_test`    
     `//tensorflow/go:test`  
     `//tensorflow/python/kernel_tests:reader_ops_test`   

  _2. Below tests are failing on x86 as well:_     
     `//tensorflow/python/debug:dist_session_debug_grpc_test`  
     `//tensorflow/python/debug:session_debug_grpc_test`  
     `//tensorflow/python/debug:grpc_large_data_test`  
     `//tensorflow/python/debug:source_remote_test`  
     `//tensorflow/contrib/rpc/python/kernel_tests:rpc_op_test`

  _3. Below tests are failing on Ubuntu 18.04 on s390x and x86 as well:_   
     `//tensorflow/core:util_tensor_slice_set_test`  
     `//tensorflow/contrib/lookup:lookup_ops_test`  

  _4. Below tests are failing on s390x and investigation is in progress:_   
     `//tensorflow/contrib/metrics:metric_ops_test`  
     `//tensorflow/core/util/tensor_bundle:tensor_bundle_test`  
     `//tensorflow/python/kernel_tests:concat_op_test`  
     `//tensorflow/python/kernel_tests:fft_ops_test`  
     `//tensorflow/python/kernel_tests:segment_reduction_ops_test`  
     `//tensorflow/python:cluster_test`  
     `//tensorflow/python:nn_test`   
     `//tensorflow/python:cost_analyzer_test`  
     `//tensorflow/contrib/layers:normalization_test`  
     `//tensorflow/contrib/distributions:independent_test`  	 


## References:
   https://www.tensorflow.org/  
   http://bazel.io/  
   https://github.com/tensorflow/tensorflow   