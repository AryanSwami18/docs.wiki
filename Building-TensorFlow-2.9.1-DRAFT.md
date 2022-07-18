# Building TensorFlow

The DRAFT instructions provided below specify the steps to build TensorFlow version 2.9.1 on Linux on IBM Z for the following distributions:

* Ubuntu (18.04, 20.04)

### _**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Build and Install TensorFlow v2.9.1

#### 1.1) Install the dependencies

```shell
export SOURCE_ROOT=/<source_root>/
```

  * Ubuntu 18.04
 ```shell
  sudo apt-get update
  sudo apt-get install sudo wget git unzip zip python3-dev python3-pip openjdk-11-jdk pkg-config libhdf5-dev libssl-dev libblas-dev liblapack-dev gfortran curl -y
  wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python3/3.10.4/build_python3.sh
  bash build_python3.sh -y
  sudo update-alternatives --install /usr/bin/python python /usr/local/bin/python3 40
  sudo update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3 40
  sudo ldconfig
  sudo pip3 install --upgrade pip
  sudo pip3 install --no-cache-dir numpy==1.22.3 wheel scipy portpicker protobuf==3.13.0 packaging
  sudo pip3 install keras_preprocessing --no-deps
 ```

  * Ubuntu 20.04
 ```shell
  sudo apt-get update
  sudo apt-get install sudo wget git unzip zip python3-dev python3-pip openjdk-11-jdk pkg-config libhdf5-dev libssl-dev libblas-dev liblapack-dev gfortran gcc-7* g++-7* curl -y
  sudo ldconfig
  sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 60 --slave /usr/bin/g++ g++ /usr/bin/g++-7
  sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 40 --slave /usr/bin/g++ g++ /usr/bin/g++-9
  sudo update-alternatives --auto gcc
  sudo pip3 install --upgrade pip
  sudo pip3 install --no-cache-dir numpy==1.22.3 wheel scipy==1.6.3 portpicker protobuf==3.13.0 packaging
  sudo pip3 install keras_preprocessing --no-deps
 ```

  * Ensure `/usr/bin/python` points to Python3 to build TensorFlow in a Python3 environment
 ```shell
   sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 40
 ```

  * Install grpcio
 ```shell
  export GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=True
  sudo -E pip3 install grpcio
  ```

  * Build Bazel v5.1.1 
   ```shell
      wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/5.1.1/build_bazel.sh 
      bash build_bazel.sh -y
   ```
  
  _**Note:** Bazel community does not support Ubuntu 20.04 officially but build_bazel.sh script can still be used to build Bazel on Ubuntu 20.04._

#### 1.2)  Build TensorFlow

* Download source code
  ```shell
  cd $SOURCE_ROOT
  git clone https://github.com/tensorflow/tensorflow.git
  cd tensorflow
  git checkout v2.9.1
  curl -o patch.diff https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Tensorflow/2.9.1/patch/patch.diff
  git apply --ignore-whitespace patch.diff 
  ```

* Configure
  ```shell
	yes "" | ./configure || true
  ```

* Build TensorFlow 
  ```shell
	bazel --host_jvm_args="-Xms1024m" --host_jvm_args="-Xmx2048m" build  --define=tensorflow_mkldnn_contraction_kernel=0 --define tflite_with_xnnpack=false //tensorflow/tools/pip_package:build_pip_package
  ```

  _**Note:** TensorFlow build is resource intensive operation. If build continues to fail try increasing the swap space and reduce the number of concurrent jobs by specifying `--jobs=n` in the build command above, where `n` is the number of concurrent jobs._  
  _**Note:** Building TensorFlow from source can use a lot of RAM. If your system is memory-constrained, limit Bazel's RAM usage with: --local_ram_resources=2048._


#### 1.3)  Build tensorflow_io_gcs_filesystem and libclang wheel 

* Build tensorflow_io_gcs_filesystem wheel

```shell
sudo pip install --upgrade pip
cd $SOURCE_ROOT
git clone https://github.com/tensorflow/io.git
cd io/
git checkout v0.23.1
python3 setup.py -q bdist_wheel --project tensorflow_io_gcs_filesystem          
cd dist
sudo pip3 install ./tensorflow_io_gcs_filesystem-0.23.1-cp38-cp38-linux_s390x.whl
```
* Build libclang wheel
```shell
cd $SOURCE_ROOT
sudo apt-get install -y cmake
git clone https://github.com/llvm/llvm-project
cd llvm-project
git checkout llvmorg-9.0.1
mkdir -p build
cd build
cmake ../llvm -DLLVM_ENABLE_PROJECTS=clang -DBUILD_SHARED_LIBS=OFF -DLLVM_ENABLE_TERMINFO=OFF -DLLVM_TARGETS_TO_BUILD=SystemZ -DCMAKE_BUILD_TYPE=MinSizeRel -DCMAKE_CXX_FLAGS_MINSIZEREL="-Os -DNDEBUG -static-libgcc -static-libstdc++ -s"
make libclang -j$(nproc)
cd $SOURCE_ROOT
git clone https://github.com/sighingnow/libclang.git
cd libclang
cp $SOURCE_ROOT/llvm-project/build/lib/libclang.so.9 native/
cp $SOURCE_ROOT/llvm-project/build/lib/libclang.so native/
python3 setup.py -q bdist_wheel 
cd dist
sudo pip3 install libclang-14.0.1-py2.py3-none-any.whl
```
#### 1.4)  Build and Install TensorFlow wheel 

```shell
cd $SOURCE_ROOT/tensorflow
bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_wheel

sudo ln -s /usr/include/locale.h /usr/include/xlocale.h (On Ubuntu 18.04 only)

sudo pip3 install /tmp/tensorflow_wheel/tensorflow-2.9.1-cp*-linux_s390x.whl
```

## Step 2: Verify TensorFlow (Optional)
* Run TensorFlow from command Line and check the installed version
  ```shell
   $ cd $SOURCE_ROOT
   $ python -c "import tensorflow as tf; print(tf.__version__)"
     2.9.1

   $ /usr/bin/python3
    >>> import tensorflow as tf
    >>> tf.add(1, 2).numpy()
    3
    >>> hello = tf.constant('Hello, TensorFlow!')
    >>> hello.numpy()
    b'Hello, TensorFlow!'
    >>>
  ```

## Step 3: Execute Test Suite (Optional)

* Run complete testsuite
  ```shell
  cd $SOURCE_ROOT/tensorflow
  bazel --host_jvm_args="-Xms1024m" --host_jvm_args="-Xmx2048m" test --test_tag_filters=-gpu,-benchmark-test,-v1only,-no_oss,-oss_serial -k --test_timeout 300,450,1200,3600 --build_tests_only --test_output=errors -- //tensorflow/... -//tensorflow/compiler/... -//tensorflow/lite/... -//tensorflow/core/platform/cloud/...
  ```

  _**Note:** `//tensorflow/core/platform/cloud` skipped due to BoringSSL, refer [#14039](https://github.com/tensorflow/tensorflow/issues/14039) for details._

* Run individual test
  ```shell
  bazel --host_jvm_args="-Xms1024m" --host_jvm_args="-Xmx2048m" test //tensorflow/<module_name>:<testcase_name>
  ```

  For example,
  ```shell
  bazel --host_jvm_args="-Xms1024m" --host_jvm_args="-Xmx2048m" test //tensorflow/python/kernel_tests:topk_op_test
  ```

  _**Note:**_
  
  _1. There is a known issue with TensorFlow Lite while reading FlatBuffers tflite model file on s390x. This occurs as FlatBuffers assume data is little-endian. Refer [this]( https://github.com/tensorflow/tensorflow/issues/45009) for more details._
  
  
  _2. Following tests are failing on s390x and x86:_
    `//tensorflow/python/distribute:checkpointing_test_tpu`
    `//tensorflow/python/distribute:custom_training_loop_gradient_test_tpu`
    `//tensorflow/python/distribute:metrics_v1_test_tpu`
    `//tensorflow/python/distribute:moving_averages_test_tpu`
    `//tensorflow/python/distribute:strategy_combinations_test_tpu`
    `//tensorflow/python/distribute:tf_function_test_tpu`
    `//tensorflow/python/distribute/integration_test:saved_model_test_tpu`
    `//tensorflow/python/eager:remote_cloud_tpu_pod_test`
    `//tensorflow/python/eager:remote_cloud_tpu_test`
    `//tensorflow/python/keras/distribute:checkpointing_test_tpu`
    `//tensorflow/python/keras/distribute:custom_training_loop_metrics_test_tpu`
    `//tensorflow/python/keras/distribute:custom_training_loop_optimizer_test_tpu`
    `//tensorflow/python/keras/distribute:keras_metrics_test_tpu`
    `//tensorflow/python/keras/distribute:keras_models_test_tpu`
    `//tensorflow/python/keras/layers/preprocessing:discretization_distribution_test_tpu`
    `//tensorflow/python/keras/layers/preprocessing:hashing_distribution_test_tpu`
    `//tensorflow/python/tpu:async_checkpoint_test`
    `//tensorflow/python/distribute:strategy_common_test_tpu`
    `//tensorflow/python/distribute:strategy_gather_test_tpu`
    `//tensorflow/python/keras/distribute:keras_stateful_lstm_model_correctness_test_tpu`
    `//tensorflow/python/keras/distribute:keras_utils_test_tpu`
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_correctness_dense_lookup_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_correctness_hd_ragged_forward_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_correctness_hd_ragged_training_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_correctness_hd_sparse_forward_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_correctness_ragged_forward_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_correctness_ragged_training_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_correctness_sequence_feature_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_correctness_hd_sparse_training_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_correctness_sparse_forward_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_correctness_sparse_training_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_enqueue_mode_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_hd_invalid_input_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_hd_valid_input_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_invalid_input_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_optimizer_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_checkpoint_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_sequence_feature_test`  
    `//tensorflow/python/tpu/tests:tpu_embedding_v2_valid_input_test`  
    `//tensorflow/python/ops/memory_tests:custom_gradient_memory_test_cpu`  
    `//tensorflow/python/ops/memory_tests:custom_gradient_memory_test_tpu`  
    `//tensorflow/python/keras/distribute:keras_save_load_test_tpu`
    `//tensorflow/python/keras/distribute:saved_model_mixed_api_test_tpu`
    `//tensorflow/python/keras/distribute:saved_model_save_load_test_tpu`
    `//tensorflow/python/distribute:input_lib_type_spec_test_tpu`
    `//tensorflow/python/keras/distribute:keras_embedding_model_correctness_test_tpu`
    `//tensorflow/python/distribute:input_lib_test_tpu`
    `//tensorflow/python/keras/distribute:ctl_correctness_test_tpu`
    `//tensorflow/python/keras/distribute:keras_image_model_correctness_test_tpu`

  _3. Following tests are failing due to lack of certain CPU operations in SystemZ LLVM backend._
    `//tensorflow/python/keras/optimizer_v2:adam_test`
    `//tensorflow/core/kernels/mlir_generated:abs_cpu_f16_f16_gen_test`
    `//tensorflow/core/kernels/mlir_generated:abs_cpu_f32_f32_gen_test`
    `//tensorflow/core/kernels/mlir_generated:abs_cpu_f64_f64_gen_test`
    `//tensorflow/core/kernels/mlir_generated:abs_cpu_i16_i16_gen_test`
    `//tensorflow/core/kernels/mlir_generated:abs_cpu_i32_i32_gen_test`
    `//tensorflow/core/kernels/mlir_generated:abs_cpu_i64_i64_gen_test`
    `//tensorflow/core/kernels/mlir_generated:abs_cpu_i8_i8_gen_test`
    `//tensorflow/core/kernels/mlir_generated:add_v2_cpu_f16_f16_gen_test`
    `//tensorflow/core/kernels/mlir_generated:add_v2_cpu_f32_f32_gen_test`
    `//tensorflow/core/kernels/mlir_generated:add_v2_cpu_f64_f64_gen_test`
    `//tensorflow/core/kernels/mlir_generated:add_v2_cpu_i32_i32_gen_test`
    `//tensorflow/core/kernels/mlir_generated:add_v2_cpu_i64_i64_gen_test`
    `//tensorflow/core/kernels/mlir_generated:cos_cpu_f16_f16_gen_test`
    `//tensorflow/core/kernels/mlir_generated:cos_cpu_f32_f32_gen_test`
    `//tensorflow/core/kernels/mlir_generated:cos_cpu_f64_f64_gen_test`
    `//tensorflow/core/kernels/mlir_generated:rsqrt_cpu_f16_f16_gen_test`
    `//tensorflow/core/kernels/mlir_generated:rsqrt_cpu_f32_f32_gen_test`
    `//tensorflow/core/kernels/mlir_generated:rsqrt_cpu_f64_f64_gen_test`
    `//tensorflow/core/kernels/mlir_generated:sin_cpu_f16_f16_gen_test`
    `//tensorflow/core/kernels/mlir_generated:sin_cpu_f32_f32_gen_test`
    `//tensorflow/core/kernels/mlir_generated:sin_cpu_f64_f64_gen_test`
    `//tensorflow/core/kernels/mlir_generated:sqrt_cpu_f16_f16_gen_test`
    `//tensorflow/core/kernels/mlir_generated:sqrt_cpu_f32_f32_gen_test`
    `//tensorflow/core/kernels/mlir_generated:sqrt_cpu_f64_f64_gen_test`
    `//tensorflow/core/kernels/mlir_generated:square_cpu_c128_c128_gen_test`
    `//tensorflow/core/kernels/mlir_generated:square_cpu_c64_c64_gen_test`
    `//tensorflow/core/kernels/mlir_generated:square_cpu_f16_f16_gen_test`
    `//tensorflow/core/kernels/mlir_generated:square_cpu_f32_f32_gen_test`
    `//tensorflow/core/kernels/mlir_generated:square_cpu_f64_f64_gen_test`
    `//tensorflow/core/kernels/mlir_generated:square_cpu_i32_i32_gen_test`
    `//tensorflow/core/kernels/mlir_generated:square_cpu_i64_i64_gen_test`
    `//tensorflow/core/kernels/mlir_generated:tan_cpu_f16_f16_gen_test`
    `//tensorflow/core/kernels/mlir_generated:tan_cpu_f32_f32_gen_test`
    `//tensorflow/core/kernels/mlir_generated:tan_cpu_f64_f64_gen_test`

  _4. Below mentioned test cases expect ICU encoding data to be present for big endian format. If needed, this data can be manually generated on s390x for test cases to pass._
    `//tensorflow/python/kernel_tests:unicode_decode_op_test`
    `//tensorflow/python/kernel_tests:unicode_transcode_op_test`
  
  _5. Investigation of below test failures is in progress_  
    `//tensorflow/core/platform:ctstring_test`  
    `//tensorflow/core/ir/importexport/tests/roundtrip:test20.pbtxt`  
    `//tensorflow/python/lib/core:bfloat16_test`  
    `//tensorflow/python/tools:saved_model_cli_test`  
    `//tensorflow/python/ops/ragged:ragged_bitcast_op_test`    
    `//tensorflow/tools/docs:tf_doctest`  
  

## References:
   * https://www.tensorflow.org/ 
   * https://github.com/tensorflow/tensorflow 
   * http://bazel.io/
