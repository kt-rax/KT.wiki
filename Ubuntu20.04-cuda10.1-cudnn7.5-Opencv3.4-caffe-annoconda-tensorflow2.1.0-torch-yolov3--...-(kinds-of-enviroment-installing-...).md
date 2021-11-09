# 1.依赖包  
#sudo apt-get install libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libhdf5-serial-dev protobuf-compiler   
#sudo apt-get install --no-install-recommends libboost-all-dev   
#sudo apt-get install libopenblas-dev liblapack-dev libatlas-base-dev   
#sudo apt-get install libgflags-dev libgoogle-glog-dev liblmdb-dev    
#sudo apt-get install git cmake build-essential   
# 2.查看显卡并安装驱动  　
#lspci|grep -i nvidia  
02:00.0 VGA compatible controller: NVIDIA Corporation GM200 [GeForce GTX TITAN X] (rev a1)  
02:00.1 Audio device: NVIDIA Corporation GM200 High Definition Audio (rev a1)  
#sudo apt-get install vim  
#sudo vim /etc/modprobe.d/blacklist.confg  
blacklist nouveau = 0  
#sudo update-initramfs-u  
#reboot  
下载  
https://www.nvidia.com/content/DriverDownload-March2009/confirmation.php?url=/XFree86/Linux-x86_64/470.74/NVIDIA-Linux-x86_64-470.74.run&lang=us&type=TITAN  
#sh ./NVIDIA-Linux-x86_64-470.74.run  
#nvidia-smi  
Tue Oct 12 15:47:19 2021        
+-----------------------------------------------------------------------------+  
| NVIDIA-SMI 470.74       Driver Version: 470.74       CUDA Version: 11.4     |  
|-------------------------------+----------------------+----------------------+  
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |  
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |  
|                               |                      |               MIG M. |  |===============================+======================+======================|  
|   0  NVIDIA GeForce ...  Off  | 00000000:02:00.0  On |                  N/A |  
| 24%   59C    P8    17W / 250W |    301MiB / 12211MiB |      1%      Default |  
|                               |                      |                  N/A |  
+-------------------------------+----------------------+----------------------+  
+-----------------------------------------------------------------------------+  
| Processes:                                                                  |  
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |  
|        ID   ID                                                   Usage      |  
|=============================================================================|  
|    0   N/A  N/A      1187      G   /usr/lib/xorg/Xorg                 24MiB |  
|    0   N/A  N/A      1258      G   /usr/bin/gnome-shell               49MiB |  
|    0   N/A  N/A      1450      G   /usr/lib/xorg/Xorg                135MiB |  
|    0   N/A  N/A      1591      G   /usr/bin/gnome-shell               85MiB |  
+-----------------------------------------------------------------------------+  
# 3.配置环境变量  
#sudo gedit ~/.bashrc  
export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu/:$LD_LIBRARY_PATH  
export LD_LIBRARY_PATH=/lib/x86_64-linux-gnu/:$LD_LIBRARY_PATH  
#source /etc/bash.bashrc  
# 4.下载cuda并安装  
https://developer.nvidia.com/cuda-10.1-download-archive-base?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=runfilelocal  
#sudo sh cuda_10.1.105_418.39_linux.run  
= Summary =  
Driver:   Not Selected  
Toolkit:  Installed in /usr/local/cuda-10.1/  
Samples:  Installed in /root/  
Please make sure that  
 -PATH includes /usr/local/cuda-10.1/bin  
 -LD_LIBRARY_PATH includes /usr/local/cuda-10.1/lib64, or, add /usr/local/cuda-10.1/lib64 to /etc/ld.so.conf and run ldconfig as root  
To uninstall the CUDA Toolkit, run cuda-uninstaller in /usr/local/cuda-10.1/bin  
Please see CUDA_Installation_Guide_Linux.pdf in /usr/local/cuda-10.1/doc/pdf for detailed information on setting up CUDA.  
***WARNING: Incomplete installation! This installation did not install the CUDA Driver. A driver of version at least 418.00 is required for CUDA 10.1 functionality to work.  
To install the driver using this installer, run the following command, replacing <CudaInstaller> with the name of this run file:  
    sudo <CudaInstaller>.run --silent --driver  
Logfile is /var/log/cuda-installer.log  
设置cuda环境变量  
#sudo gedit ~/.bashrc  
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda-10.1/lib64  
export PATH=$PATH:/usr/local/cuda-10.1/bin  
export CUDA_HOME=$CUDA_HOME:/usr/local/cuda-10.1  
#source ~/.bashrc  
检测确认cuda安装成功  
#nvcc -V  
nvcc: NVIDIA (R) Cuda compiler driver  
Copyright (c) 2005-2019 NVIDIA Corporation  
Built on Fri_Feb__8_19:08:17_PST_2019  
Cuda compilation tools, release 10.1, V10.1.105  
#cd /usr/local/cuda/samples/1_Utilities/deviceQuery  
#make  
/usr/local/cuda/bin/nvcc -ccbin g++ -I../../common/inc  -m64    -gencode arch=compute_30,code=sm_30 -gencode arch=compute_35,code=sm_35 -gencode arch=compute_37,code=sm_37 -gencode arch=compute_50,code=sm_50 -gencode arch=compute_52,code=sm_52 -gencode arch=compute_60,code=sm_60 -gencode arch=compute_61,code=sm_61 -gencode arch=compute_70,code=sm_70 -gencode arch=compute_75,code=sm_75 -gencode arch=compute_75,code=compute_75 -o deviceQuery.o -c deviceQuery.cpp
/usr/local/cuda/bin/nvcc -ccbin g++   -m64      -gencode arch=compute_30,code=sm_30 -gencode arch=compute_35,code=sm_35 -gencode arch=compute_37,code=sm_37 -gencode arch=compute_50,code=sm_50 -gencode arch=compute_52,code=sm_52 -gencode arch=compute_60,code=sm_60 -gencode arch=compute_61,code=sm_61 -gencode arch=compute_70,code=sm_70 -gencode arch=compute_75,code=sm_75 -gencode arch=compute_75,code=compute_75 -o deviceQuery deviceQuery.o 
mkdir -p ../../bin/x86_64/linux/release  
cp deviceQuery ../../bin/x86_64/linux/release  
#sudo ./deviceQuery  
lsl./deviceQuery Starting...
 CUDA Device Query (Runtime API) version (CUDART static linking)
Detected 1 CUDA Capable device(s)
Device 0: "NVIDIA GeForce GTX TITAN X"
  CUDA Driver Version / Runtime Version          11.4 / 10.1
  CUDA Capability Major/Minor version number:    5.2
  Total amount of global memory:                 12212 MBytes (12804751360 bytes)
  (24) Multiprocessors, (128) CUDA Cores/MP:     3072 CUDA Cores
  GPU Max Clock rate:                            1076 MHz (1.08 GHz)
  Memory Clock rate:                             3505 Mhz
  Memory Bus Width:                              384-bit
  L2 Cache Size:                                 3145728 bytes
  Maximum Texture Dimension Size (x,y,z)         1D=(65536), 2D=(65536, 65536), 3D=(4096, 4096, 4096)
  Maximum Layered 1D Texture Size, (num) layers  1D=(16384), 2048 layers
  Maximum Layered 2D Texture Size, (num) layers  2D=(16384, 16384), 2048 layers
  Total amount of constant memory:               65536 bytes
  Total amount of shared memory per block:       49152 bytes
  Total number of registers available per block: 65536
  Warp size:                                     32
  Maximum number of threads per multiprocessor:  2048
  Maximum number of threads per block:           1024
  Max dimension size of a thread block (x,y,z): (1024, 1024, 64)
  Max dimension size of a grid size    (x,y,z): (2147483647, 65535, 65535)
  Maximum memory pitch:                          2147483647 bytes
  Texture alignment:                             512 bytes
  Concurrent copy and kernel execution:          Yes with 2 copy engine(s)
  Run time limit on kernels:                     Yes
  Integrated GPU sharing Host Memory:            No
  Support host page-locked memory mapping:       Yes
  Alignment requirement for Surfaces:            Yes
  Device has ECC support:                        Disabled
  Device supports Unified Addressing (UVA):      Yes
  Device supports Compute Preemption:            No
  Supports Cooperative Kernel Launch:            No
  Supports MultiDevice Co-op Kernel Launch:      No
  Device PCI Domain ID / Bus ID / location ID:   0 / 2 / 0
  Compute Mode:
     < Default (multiple host threads can use ::cudaSetDevice() with device simultaneously) >
deviceQuery, CUDA Driver = CUDART, CUDA Driver Version = 11.4, CUDA Runtime Version = 10.1, NumDevs = 1
Result = PASS

#cat /proc/cpuinfo | grep name | cut -f2 -d: | uniq -c  
     12  Intel(R) Core(TM) i7-5930K CPU @ 3.50GHz
# 5.下载安装cudnn
https://developer.nvidia.com/rdp/cudnn-archive   
#tar -zxvf cudnn-10.1-linux-x64-v7.5.0.56.tgz  
#cd cuda  
#sudo cp -r lib64/lib* /usr/local/cuda-10.1/lib64/  
#sudo cp -r include/cudnn.h /usr/local/cuda-10.1/include/  
root@KT-C:/home/kt/Downloads/cuda/lib64# ls  
libcudnn.so  libcudnn.so.7  libcudnn.so.7.5.0  libcudnn_static.a  
#sudo cp -r lib64/lib* /usr/local/cuda-10.1/lib64/  
#cd /usr/local/cuda-10.1/lib64/  
root@KT-C:/usr/local/cuda-10.1/lib64# sudo ln -s libcudnn.so.7.5.0 libcudnn.so.7  
ln: 无法创建符号链接'libcudnn.so.7': 文件已存在  
root@KT-C:/usr/local/cuda-10.1/lib64# sudo ln -s libcudnn.so.7 libcudnn.so    
ln: 无法创建符号链接'libcudnn.so': 文件已存在    
root@KT-C:/home/kt/Downloads# sudo dpkg -i libcudnn7_7.5.0.56-1+cuda10.1_amd64.deb   
root@KT-C:/home/kt/Downloads# sudo dpkg -i libcudnn7-dev_7.5.0.56-1+cuda10.1_amd64.deb   
root@KT-C:/home/kt/Downloads# sudo dpkg -i libcudnn7-doc_7.5.0.56-1+cuda10.1_amd64.deb   
![](/home/hello/Temp/Picture3.png)  
测试cudnn  
root@KT-C:/usr/src# cd cudnn_samples_v7/  
root@KT-C:/usr/src/cudnn_samples_v7# ls  
conv_sample  mnistCUDNN  RNN  samples_common.mk  
root@KT-C:/usr/src/cudnn_samples_v7# cd mnistCUDNN/  
root@KT-C:/usr/src/cudnn_samples_v7/mnistCUDNN# ls  
data          fp16_dev.cu  fp16_emu.cpp  FreeImage  Makefile        readme.txt
error_util.h  fp16_dev.h   fp16_emu.h    gemv.h     mnistCUDNN.cpp
root@KT-C:/usr/src/cudnn_samples_v7/mnistCUDNN# make clean && make  
rm -rf *o
rm -rf mnistCUDNN
Linking agains cublasLt = true
CUDA VERSION: 10010
TARGET ARCH: x86_64
HOST_ARCH: x86_64
TARGET OS: linux
SMS: 30 35 50 53 60 61 62 70 72 75
/usr/local/cuda/bin/nvcc -ccbin g++ -I/usr/local/cuda/include -IFreeImage/include  -m64    -gencode arch=compute_30,code=sm_30 -gencode arch=compute_35,code=sm_35 -gencode arch=compute_50,code=sm_50 -gencode arch=compute_53,code=sm_53 -gencode arch=compute_60,code=sm_60 -gencode arch=compute_61,code=sm_61 -gencode arch=compute_62,code=sm_62 -gencode arch=compute_70,code=sm_70 -gencode arch=compute_72,code=sm_72 -gencode arch=compute_75,code=sm_75 -gencode arch=compute_75,code=compute_75 -o fp16_dev.o -c fp16_dev.cu
g++ -I/usr/local/cuda/include -IFreeImage/include   -o fp16_emu.o -c fp16_emu.cpp
g++ -I/usr/local/cuda/include -IFreeImage/include   -o mnistCUDNN.o -c mnistCUDNN.cpp
/usr/local/cuda/bin/nvcc -ccbin g++   -m64      -gencode arch=compute_30,code=sm_30 -gencode arch=compute_35,code=sm_35 -gencode arch=compute_50,code=sm_50 -gencode arch=compute_53,code=sm_53 -gencode arch=compute_60,code=sm_60 -gencode arch=compute_61,code=sm_61 -gencode arch=compute_62,code=sm_62 -gencode arch=compute_70,code=sm_70 -gencode arch=compute_72,code=sm_72 -gencode arch=compute_75,code=sm_75 -gencode arch=compute_75,code=compute_75 -o mnistCUDNN fp16_dev.o fp16_emu.o mnistCUDNN.o -I/usr/local/cuda/include -IFreeImage/include  -lcublasLt -LFreeImage/lib/linux/x86_64 -LFreeImage/lib/linux -lcudart -lcublas -lcudnn -lfreeimage -lstdc++ -lm
root@KT-C:/usr/src/cudnn_samples_v7/mnistCUDNN# ./mnistCUDNN   
cudnnGetVersion() : 7500 , CUDNN_VERSION from cudnn.h : 7500 (7.5.0)
Host compiler version : GCC 7.5.0
There are 1 CUDA capable devices on your machine :
device 0 : sms 24  Capabilities 5.2, SmClock 1076.0 Mhz, MemSize (Mb) 12211, MemClock 3505.0 Mhz, Ecc=0, boardGroupID=0
Using device 0

Testing single precision
Loading image data/one_28x28.pgm
Performing forward propagation ...
Testing cudnnGetConvolutionForwardAlgorithm ...
Fastest algorithm is Algo 1
Testing cudnnFindConvolutionForwardAlgorithm ...
^^^^ CUDNN_STATUS_SUCCESS for Algo 0: 0.020352 time requiring 0 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 1: 0.039776 time requiring 3464 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 2: 0.041120 time requiring 57600 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 5: 0.066240 time requiring 203008 memory
^^^^ CUDNN_STATUS_SUCCESS for Algo 4: 0.090080 time requiring 207360 memory
Resulting weights from Softmax:
0.0000000 0.9999399 0.0000000 0.0000000 0.0000561 0.0000000 0.0000012 0.0000017 0.0000010 0.0000000 
Loading image data/three_28x28.pgm
Performing forward propagation ...
Resulting weights from Softmax:
0.0000000 0.0000000 0.0000000 0.9999288 0.0000000 0.0000711 0.0000000 0.0000000 0.0000000 0.0000000 
Loading image data/five_28x28.pgm
Performing forward propagation ...
Resulting weights from Softmax:
0.0000000 0.0000008 0.0000000 0.0000002 0.0000000 0.9999820 0.0000154 0.0000000 0.0000012 0.0000006   

Result of classification: 1 3 5  

Test passed!  

# 6.下载安装opencv  
https://github.com/opencv/opencv/releases/tag/3.4.0  
#tar -xzvf opencv-3.4.0.tar.gz  
#sudo apt-get install git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev       
#sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libjasper-dev libdc1394-22-dev  
#sudo apt-get install libgtk2.0-dev  
将cudacodec关闭继续make（https://github.com/opencv/opencv_contrib/issues/1786）   
#make clean  
#cd ..  
#rm -rf build  
#mkdir build  
#mkdir install  
#sudo uninstall opencv  
#cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local/opencv-3.4.0/install -DBUILD_opencv_cudacodec=OFF ..  

#cd /usr/local/opencv-3.4.0/install  
#sudo cp -r include /usr/include/opencv3.4.0  
#sudo cp -r lib /usr/lib/opencv3.4.0  
#sudo cp -r bin /usr/bin/opencv3.4.0  

#sudo gedit /etc/ld.so.conf  
/usr/lib/opencv3.4.0  
#sudo ldconfig  
#sudo gedit /etc/bash.bashrc  
PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/lib/opencv3.4.0/pkgconfig  
export PKG_CONFIG_PATH  
#source /etc/bash.bashrc   
#pkg-config --modversion opencv  
3.4.0  
测试成功  
# 7.caffe
root@KT-C:/usr/local# git clone https://github.com/BVLC/caffe.git    
#sudo cp Makefile.config.example Makefile.config  
https://github.com/IraAI/caffe-gpu-installation  
再创建一个环境  
#conda create -n caffe37 python=3.7 anaconda(未启用，在root下build)  

root@KT-C:/usr/local/caffe# make runtest  
.build_release/tools/caffe  
.build_release/tools/caffe: symbol lookup error: .build_release/tools/caffe: undefined symbol: _ZN5caffe3NetIfE21CopyTrainedLayersFromERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEE  

该问题是来链接库的访问权限问题，你的账户权限不够，有两种方法，第一种用sudo make runtest，第二种删除usr/lib/x86-64gxln下的libcaffe.so.1.0.0文件  
[ RUN      ] PowerLayerTest/3.TestPower  
[       OK ] PowerLayerTest/3.TestPower (1 ms)  
[ RUN      ] PowerLayerTest/3.TestPowerTwoGradient  
[       OK ] PowerLayerTest/3.TestPowerTwoGradient (18 ms)  
[ RUN      ] PowerLayerTest/3.TestPowerZeroGradient  
[       OK ] PowerLayerTest/3.TestPowerZeroGradient (13 ms)  
[----------] 10 tests from PowerLayerTest/3 (110 ms total)  

[----------] Global test environment tear-down  
[==========] 2207 tests from 285 test cases ran. (405584 ms total)  
[  PASSED  ] 2207 tests.  

caffe已经可以用  
pyhon import caffe需要编译pycaffe  

# 8.annoconda  
#sh Anaconda3-2021.05-Linux-x86_64.sh  
使用默认的镜像，必须VPN才可以使用创建的功能  
#gedit ~/.condarc  
channels:  
  - defaults  
创建一个3.7的环境  
(base) root@KT-C:/home/kt#conda create -n tf37 python=3.7 anaconda  
# 9.tensorflow2.1.0(tf37)  
tensorflow cuda python version combinations https://stackoverflow.com/questions/50622525/which-tensorflow-and-cuda-version-combinations-are-compatible   
https://www.tensorflow.org/install/source#linux   

resource: https://pypi.org/project/tensorflow/2.0.0/#files   
import tensorflow.compat.v1 as tf  
tf.disable_v2_behavior()   

(tf37)#pip install tensorflow-gpu==2.1.0  
(tensorflow_gpu-2.1.0-cp37-cp37m-manylinux2010_x86_64.whl (421.8 MB))  
import tensorflow as tf  
2021-10-13 19:22:22.572304: W tensorflow/stream_executor/platform/default/dso_loader.cc:55] Could not load dynamic library 'libnvinfer.so.6'; dlerror: libnvinfer.so.6: cannot open shared object file: No such file or directory; LD_LIBRARY_PATH: /lib/x86_64-linux-gnu/:/usr/lib/x86_64-linux-gnu/::/usr/local/cuda-10.1/lib64  
2021-10-13 19:22:22.572415: W tensorflow/stream_executor/platform/default/dso_loader.cc:55] Could not load dynamic library   'libnvinfer_plugin.so.6'; dlerror: libnvinfer_plugin.so.6: cannot open shared object file: No such file or directory; LD_LIBRARY_PATH: /lib/x86_64-linux-gnu/:/usr/lib/x86_64-linux-gnu/::/usr/local/cuda-10.1/lib64  
2021-10-13 19:22:22.572425: W tensorflow/compiler/tf2tensorrt/utils/py_utils.cc:30] Cannot dlopen some TensorRT libraries. If you would like to use Nvidia GPU with TensorRT, please make sure the missing libraries mentioned above are installed properly.  
physical_devices = tf.config.list_physical_devices('GPU')  
2021-10-13 19:22:28.100773: I tensorflow/stream_executor/platform/default/dso_loader.cc:44] Successfully opened dynamic library libcuda.so.1
2021-10-13 19:22:28.138065: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1555] Found device 0 with properties: 
pciBusID: 0000:02:00.0 name: NVIDIA GeForce GTX TITAN X computeCapability: 5.2  
coreClock: 1.076GHz coreCount: 24 deviceMemorySize: 11.92GiB deviceMemoryBandwidth: 313.37GiB/s  
2021-10-13 19:22:28.138288: I tensorflow/stream_executor/platform/default/dso_loader.cc:44] Successfully opened dynamic library libcudart.so.10.1  
2021-10-13 19:22:28.224620: I tensorflow/stream_executor/platform/default/dso_loader.cc:44] Successfully opened dynamic library libcublas.so.10  
2021-10-13 19:22:28.307716: I tensorflow/stream_executor/platform/default/dso_loader.cc:44] Successfully opened dynamic library libcufft.so.10  
2021-10-13 19:22:28.318510: I tensorflow/stream_executor/platform/default/dso_loader.cc:44] Successfully opened dynamic library libcurand.so.10  
2021-10-13 19:22:28.579206: I tensorflow/stream_executor/platform/default/dso_loader.cc:44] Successfully opened dynamic library libcusolver.so.10  
2021-10-13 19:22:28.694167: I tensorflow/stream_executor/platform/default/dso_loader.cc:44] Successfully opened dynamic library libcusparse.so.10  
2021-10-13 19:22:28.701847: I tensorflow/stream_executor/platform/default/dso_loader.cc:44] Successfully opened dynamic library libcudnn.so.7
2021-10-13 19:22:28.705012: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1697] Adding visible gpu devices: 0  
print("Num GPUs:", len(physical_devices))  
Num GPUs: 1  

# 10.keras(tf37)  
from tensorflow import keras  

# 11.torch --GPU (base)  
#pip install --pre torch torchvision -f https://download.pytorch.org/whl/nightly/cu110/torch_nightly.html  
#pip install -U cython  
#pip install pycocotools==2.0.1  
GPU test   
Python 3.8.8 (default, Apr 13 2021, 19:58:26)   
Type "copyright", "credits" or "license" for more information.  
IPython 7.22.0 -- An enhanced Interactive Python.  
import torch  
torch.cuda.is_available()  
Out[2]: True  
torch.cuda.current_device()  
Out[3]: 0  
torch.cuda.device_count()  
Out[4]: 1  
torch.cuda.get_device_name(0)  
Out[5]: 'NVIDIA GeForce GTX TITAN X'  

# 12.yolov3  
#git clone http://github.com/pjreddie/darknet  
#cd darknet/  
#gedit Makefile  
GPU=1  
CUDNN=1  
OPENCV=1  
OPENMP=0  
DEBUG=0  
wget https://pjreddie.com/media/files/yolov3.weights  
(base) root@KT-C:/usr/local/darknet# ./darknet detect cfg/yolov3.cfg yolov3.weights  data/dog.jpg  
Loading weights from yolov3.weights...Done!  
data/dog.jpg: Predicted in 0.060082 seconds.  

Loading weights from yolov3.weights...Done! 
data/dog.jpg: Predicted in 0.061699 seconds.  
Gtk-Message: 12:04:57.733: Failed to load module "canberra-gtk-module"  
(base) root@KT-C:/usr/local/darknet# sudo apt-get install libcanberra-gtk-module  

# 13.dlib
#pip install dlib