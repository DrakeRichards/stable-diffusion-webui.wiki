# CUDA

Install latest version of **CUDA** that matches major version of your **PyTorch**  
For example, CUDA 11.8 can be used with PyTorch compiled for CUDA 11.7, but CUDA 12.0 *cannot*

- <https://developer.nvidia.com/cuda-downloads>

Install latest version of **cuDNN** compatible with chosen CUDA version

- <https://developer.nvidia.com/rdp/cudnn-download>

Currently best options are **CUDA 11.8** with **cuDNN 8.7**  
Note that **CUDA 12** is not yet supported by PyTorch  

## PyTorch

*Note*: Uninstall `torch` and `triton` before attempting any new installs

> pip uninstall torch torchvision torchaudio triton -y

### Stable

**PyTorch 2.0.0** compiled with **CUDA 11.8**:

> pip install torch torchaudio torchvision triton --force --extra-index-url https://download.pytorch.org/whl/cu118  
> pip show torch  
> 1.13.1

### Nighly

**PyTorch 2.1-nightly** compiled with **CUDA 11.8**:

> pip install --pre torch triton torchvision torchaudio --force --extra-index-url https://download.pytorch.org/whl/nightly/cu118  
> pip show torch  
> 2.1.0.dev20230305+cu118

### From source

Read <https://github.com/pytorch/pytorch#from-source>  
Note: **PyTorch** heavily relies on **Anaconda** for its build process

### Monkey-patching

Torch comes with its own version of `cuDNN` which is great for simplicity,  
but not so great if your performance is 50% of what's expected  

First make sure that your `cuDNN` is installed correctly and in `ldconfig` can find it  
Then, remove `cuDNN` from `torch` package:

> rm ~/.local/lib/python3.10/site-packages/torch/lib/libcudnn*

Now check if correct `cuDNN` libraries are found
> sudo ldconfig
> ldconfig -p | grep cudnn

And if not, modify `LD_LIBRARY_PATH` to include `cuDNN` libraries and repeat `ldconfig` command

> export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64

## SDP cross-attention optimization  

Recommended if you are using **PyTorch 2.0**  

## Xformers cross-attention optimization

`xformers` is a library of optimized attention kernels for PyTorch  
Highly recommended for significant performance boost when using `Pytorch` **1.x**  
Not required when using `Pytorch` **2.0**  

### Stable

When using release version of **PyTorch 1.13.1**, simply install `xformers` from `PyPI`:

> pip install -U xformers

### From Source

Otherwise, build process takes a bit longer...

Set your environment so `xformers` can be optimized for *your* GPU

> python -c 'import torch; print(torch.cuda.get_device_capability())'
> (8, 6)
> export TORCH_CUDA_ARCH_LIST="8.6"

Rebuild `xformers`

> sudo apt install pybind11-dev
> pip install ninja setuptools pybind11 
> pip install -v -U git+https://github.com/facebookresearch/xformers.git@main#egg=xformers  

This will compile `xformers` for your system which is preferred over using pre-built wheel

Check functionality using:

> python -m xformers.info

Make sure that all fields marked with `memory_efficient` are set to `available`  

## Triton

### Stable

There are separate `torchtriton` and `triton` packages as well as different sources for `triton`
To avoid confusion, uninstall any existing `triton` packages before installing `torch` and install `triton` in the same install command as `torch`

### From Source

Default version of `triton` package is good-enough for a fully functional system  
unless you want to further experiment with torch `dynamo` just-in-time compiler,  
in which case you may need to build & install <https://github.com/openai/triton> package from source

## Accelerate

Recommended to run in **FP16** mode with **Dynamo** accelerators  
But...**Dynamo** is only supported with **Torch 2.0**!
Otherwise, run without **Dynamo**

> pip install accelerate
> accelerate config

    In which compute environment are you running? This machine
    Which type of machine are you using? No distributed training
    Do you want to run your training on CPU only (even if a GPU is available)? [yes/NO]: no
    Do you wish to optimize your script with torch dynamo?[yes/NO]: yes
    Which dynamo backend would you like to use? inductor <- only if using torch 2.0+, otherwise no
    Do you want to use DeepSpeed? [yes/NO]: no
    What GPU(s) (by id) should be used for training on this machine as a comma-seperated list? [all]: all
    Do you wish to use FP16 or BF16 (mixed precision)? fp16

> accelerate test

## Python

PyTorch is **NOT** compatible with Python 3.11, use 3.10 instead

Just install as usual, but also possible to build from sources

### Build

You can install `python` itself from sources

Download from <https://www.python.org/downloads/source/>

Configure:
> export CFLAGS="-march=native -O3 -pipe -Wno-unused-value -Wno-empty-body -DNDEBUG"  
> ./configure --prefix /usr --enable-optimizations --with-lto --enable-loadable-sqlite-extensions  
> time make -j32  

Check: 
> ./python --version  
> ./python -c 'import sysconfig; print(sysconfig.get_config_var("PY_CFLAGS"))'  

Do side-by-side install:
> sudo make altinstall  
> sudo update-alternatives --install /bin/python3 python3 /bin/python3.11 100  
> sudo update-alternatives --list python3  

Switch to new `python`:

> sudo update-alternatives --config python3  
> python -m pip install --upgrade pip  
> python -m pip uninstall torch torchaudio triton pytorch_triton -y
> python -m pip install --pre torch triton torchaudio torchvision --extra-index-url https://download.pytorch.org/whl/nightly/cu118 --force  
> python -c 'import torch; print(torch.__path__, torch.__version__)'  
