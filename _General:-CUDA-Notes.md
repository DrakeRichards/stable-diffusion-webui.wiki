# nVidia CUDA

## Windows WSL2

Requirements:
- Latest versions of Windows: not included in RTM  
  Note: Insider builds are no longer required as CUDA support is present in Beta builds  
- Updated WSL kernel: `wsl --update`, minimum **4.19.121** recommended **5.15.74**  
- Updated nVidia drivers: minimum **460** recommended **510**  

Links:
- [nVidia install docs](https://docs.nvidia.com/cuda/wsl-user-guide/index.html)
- [Ubuntu install docs](https://ubuntu.com/blog/getting-started-with-cuda-on-ubuntu-on-wsl-2)
- [CUDA download](https://developer.nvidia.com/cuda-downloads)

## Install

Install both `CUDA` and `cuDNN`  
- Note: Do not install drivers if running in VM, let host drivers be as-is  

Driver can be higher than runtime, but not opposite  
- Example: driver 510 supports Cuda 12 and is compatible with Cuda 11.6)

Install using either:
- Add nVidia repository and install using `apt`
- Download installer and install manually  

## Check

Is CUDA detected and versions:

> apt list cuda*

List is long, but minimum packages are:

    cuda/now 11.6.1-1
    cuda-11-6/now 11.6.1-1
    cuda-cccl-11-6/now 11.6.55-1
    cuda-command-line-tools-11-6/now 11.6.1-1
    cuda-compiler-11-6/now 11.6.1-1
    cuda-cudart-11-6/now 11.6.55-1
    cuda-cupti-11-6/now 11.6.112-1
    cuda-libraries-11-6/now 11.6.1-1
    cuda-nvcc-11-6/now 11.6.112-1
    cuda-runtime-11-6/now 11.6.1-1
    cuda-toolkit-11-6/now 11.6.1-1
    cuda-tools-11-6/now 11.6.1-1

> apt list libcudnn*

    libcudnn8/now 8.3.2.44-1+cuda11.5

> nvidia-smi  

    NVIDIA-SMI 510.85.02 Driver Version: 526.98 CUDA Version: 12.0

> head /usr/local/cuda/version.json  

    "cuda" : {
      "name" : "CUDA SDK",
      "version" : "11.6.1"
    },

## NVCC

Test:

> git clone https://github.com/NVIDIA/cuda-samples

Edit `Makefile` as needed to specify compute level and run `make`

> Samples/1_Utilities/deviceQuery

    Device 0: "NVIDIA GeForce RTX 3060"
      CUDA Driver Version / Runtime Version          12.0 / 11.6
      CUDA Capability Major/Minor version number:    8.6
      Total amount of global memory:                 12288 MBytes (12884377600 bytes)
      (028) Multiprocessors, (128) CUDA Cores/MP:    3584 CUDA Cores
      GPU Max Clock rate:                            1777 MHz (1.78 GHz)
      Memory Clock rate:                             7501 Mhz
      Memory Bus Width:                              192-bit
      ...

## Stable Diffusion

Stable-Diffusion requires `CUDA` level **SM86** so version older than 11 are insufficient

## TensorFlow

Install:

> pip3 install tensorflow  

Tensorflow dynamically links to CUDA libraries, so as long as major version matches, it should work (e.g. Tensorflow 2.10 uses CUDA 11.x).
But mixing different major versions between Tensorflow and CUDA does not work

Check:  

> wget https://raw.githubusercontent.com/vladmandic/tfjs-utils/main/src/tfinfo.py  
> python src/tfinfo.py

    sysconfig: [
      ('cpu_compiler', '/dt9/usr/bin/gcc'),
      ('cuda_compute_capabilities', ['sm_35', 'sm_50', 'sm_60', 'sm_70', 'sm_75', 'compute_80']),
      ('cuda_version', '11.2'),
      ('cudnn_version', '8'),
      ('is_cuda_build', True),
      ('is_rocm_build', False),
      ('is_tensorrt_build', True)
    ]
    gpu device: PhysicalDevice(name='/physical_device:GPU:0', device_type='GPU') {
      'compute_capability': (8, 6),
      'device_name': 'NVIDIA GeForce RTX 3060'
    }
    logical device: LogicalDevice(name='/device:GPU:0', device_type='GPU')

## PyTorch

Install **PyTorch** linked to *exact* major/minor version of **CUDA**:

> pip3 uninstall torch torchvision torchaudio  
> pip3 install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu116  

Note that `cu116` at the end refers to `CUDA` **11.6** which should match `CUDA` installation on your system  

Check:  

> wget https://raw.githubusercontent.com/vladmandic/tfjs-utils/main/src/torchinfo.py
> python torchinfo.py  

    torch version: 1.12.1+cu116
    cuda available: True
    cuda version: 11.6
    cuda arch list: ['sm_37', 'sm_50', 'sm_60', 'sm_70', 'sm_75', 'sm_80', 'sm_86']
    device: NVIDIA GeForce RTX 3060

## XFormers

Download

> git clone https://github.com/facebookresearch/xformers.git
> cd xformers
> git submodule update --init --recursive

Compile

> export FORCE_CUDA="1"
> export TORCH_CUDA_ARCH_LIST=8.6
> pip install ninja pyre-extensions einops
> python setup.py build develop
> python setup.py bdist_wheel

Install

> pip install dist/*
> python -m xformers.info
