# Building TensorFlow

The instructions provided below specify the steps to build TensorFlow version 1.12.0 on Linux on IBM Z for the following distributions:

* Ubuntu (16.04, 18.04)

### _**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing TensorFlow v1.12.0

#### 1.1) Build using script

If you want to build Tensorflow using manual steps, go to STEP 1.2.

Use the following commands to build Tensorflow using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Tensorflow). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Tensorflow/1.12.0/build_tensorflow.sh

# Build Tensorflow
bash build_tensorflow.sh    [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.
 
#### 1.2) Install the dependencies

  * Ubuntu 16.04
 ```shell
  sudo apt-get update  
  sudo apt-get install -y pkg-config zip g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven openjdk-8-jdk python-pip python-virtualenv swig python-dev libcurl3-dev python-mock python-scipy bzip2 glibc* python-sklearn python-numpy patch libhdf5-dev libssl-dev golang
  sudo pip install wheel backports.weakref portpicker futures grpc enum34 
  sudo pip install keras_applications==1.0.5 --no-deps
  sudo pip install keras_preprocessing==1.0.3 --no-deps
  sudo pip install numpy==1.13.3 keras
 ```
 
   * Ubuntu 18.04
 ```shell  
  sudo apt-get update  
  sudo apt-get install -y pkg-config zip g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven openjdk-8-jdk python-pip python-virtualenv python-numpy swig python-dev libcurl3-dev python-mock python-scipy bzip2 glibc* python-sklearn patch libhdf5-dev libssl-dev golang
  sudo pip install wheel backports.weakref portpicker futures grpc enum34
  sudo pip install keras_applications==1.0.5 --no-deps
  sudo pip install keras_preprocessing==1.0.3 --no-deps
 ```  

  * Install grpcio   
 ```shell  
  export GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=True
  sudo -E pip install grpcio  
 ```  
  
#### 1.3)  Build Bazel

* Download Bazel  
  ```shell  
   cd /<source_root>/  
   mkdir bazel && cd bazel  
   wget https://github.com/bazelbuild/bazel/releases/download/0.15.0/bazel-0.15.0-dist.zip
   unzip bazel-0.15.0-dist.zip
   chmod -R +w .  
  ```  

* Build Bazel  

  ```shell  
  bash ./compile.sh  
  export PATH=$PATH:/<source_root>/bazel/output/  
  ```  
  
  _**Note:** While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space`, apply below patch and rebuild Bazel._  
  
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

  * Rebuild 
     ```shell  
     cd /<source_root>/bazel/
     bash ./compile.sh 
     ```   

#### 1.4)  Build TensorFlow

* Download source code
  ```shell
  cd /<source_root>/
  git clone https://github.com/linux-on-ibm-z/tensorflow.git
  cd tensorflow
  git checkout v1.12.0-s390x
  ```  

* Configure    

  ```shell
  ./configure  
  Extracting Bazel installation...
  You have bazel 0.15.0- (@non-git) installed.
  Please specify the location of python. [Default is /usr/bin/python]:

  Found possible Python library paths:
    /usr/local/lib/python2.7/dist-packages
    /usr/lib/python2.7/dist-packages
  Please input the desired Python library path to use.  Default is [/usr/local/lib/python2.7/dist-packages]

  Do you wish to build TensorFlow with Apache Ignite support? [Y/n]: N
  No Apache Ignite support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with XLA JIT support? [Y/n]: N
  No XLA JIT support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with OpenCL SYCL support? [y/N]: N
  No OpenCL SYCL support will be enabled for TensorFlow.

  Do you wish to build TensorFlow with ROCm support? [y/N]: N
  No ROCm support will be enabled for TensorFlow.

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
    --config=mkl          # Build with MKL support.
    --config=monolithic   # Config for mostly static monolithic build.
    --config=gdr          # Build with GDR support.
    --config=verbs        # Build with libverbs support.
    --config=ngraph       # Build with Intel nGraph support.
  Configuration finished
  ```  

* Build      
  ```shell
  bazel --host_jvm_args="-Xms512m" --host_jvm_args="-Xmx1024m" build -c opt //tensorflow/tools/pip_package:build_pip_package
  ``` 
         

#### 1.5)  Build and install TensorFlow wheel

  ```shell  
  cd /<source_root>/tensorflow
  bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_wheel
  sudo pip install /tmp/tensorflow_wheel/tensorflow-1.12.0-cp27-cp27mu-linux_s390x.whl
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
  _**Note:**_ Skipping some test modules due to an issue related to boringssl : `#error Unknown target CPU` [#14039](https://github.com/tensorflow/tensorflow/issues/14039) as well as an issue related to java : `Building Java resource jar failed `[#19770](https://github.com/tensorflow/tensorflow/issues/19770).
  
* Run individual test 
  ```shell
  bazel --host_jvm_args="-Xms512m" --host_jvm_args="-Xmx1024m" test --test_timeout 300,450,1200,3600 --build_tests_only  //tensorflow/<module_name>:<testcase_name>
  ```  
    For example,   
    ```shell
    bazel --host_jvm_args="-Xms512m" --host_jvm_args="-Xmx1024m" test --test_timeout 300,450,1200,3600 --build_tests_only //tensorflow/python/kernel_tests:topk_op_test
    ```  
 
  _**Note:**_       
  _1. Below tests fail on s390x as they import saved data which was generated for Little Endian. Hence these failures can be ignored:_   
     `//tensorflow/c:c_api_test_gpu`  
     `//tensorflow/cc/saved_model:loader_test`   
     `//tensorflow/contrib/data/python/kernel_tests:lmdb_dataset_op_test`   
     `//tensorflow/contrib/predictor:saved_model_predictor_test`  
     `//tensorflow/contrib/predictor:predictor_factories_test`  
     `//tensorflow/contrib/session_bundle:bundle_shim_py_test`  
     `//tensorflow/contrib/session_bundle:bundle_shim_test`  
     `//tensorflow/contrib/session_bundle:session_bundle_py_test`  
     `//tensorflow/contrib/session_bundle:session_bundle_test`   
     `//tensorflow/core/grappler/costs:graph_properties_test`    
     `//tensorflow/core/profiler/internal:tfprof_show_test`  
     `//tensorflow/core/profiler/internal:tfprof_stats_test`  
     `//tensorflow/core/profiler/internal:tfprof_tensor_test`    
     `//tensorflow/go:test`  
     `//tensorflow/python/feature_column:feature_column_test`  
     `//tensorflow/python/feature_column:feature_column_v2_test`  
     `//tensorflow/python/kernel_tests:reader_ops_test`   

 	 
  _2. Below tests are failing on s390x and investigation is in progress:_   
     `//tensorflow/contrib/metrics:metric_ops_test`  
     `//tensorflow/contrib/distributions:independent_test`  
     `//tensorflow/contrib/layers:normalization_test`  
     `//tensorflow/contrib/slim/python/slim/data:tfexample_decoder_test`  
     `//tensorflow/core/util/tensor_bundle:tensor_bundle_test`  
     `//tensorflow/python/kernel_tests:concat_op_test`  
     `//tensorflow/python/kernel_tests:fft_ops_test`  
     `//tensorflow/python/kernel_tests:segment_reduction_ops_test`  
     `//tensorflow/python:cluster_test`  
     `//tensorflow/python:nn_test`   
     `//tensorflow/python:cost_analyzer_test`  
	 `//tensorflow/contrib/image:image_ops_test (Ubuntu 16.04 only)`  	 
	 


## References:
   https://www.tensorflow.org/  
   https://github.com/tensorflow/tensorflow   
   http://bazel.io/  
   

