## CUDA

Install latest version of **CUDA** that matches major version of your **PyTorch**  
For example, CUDA 11.8 can be used with PyTorch compiled for CUDA 11.7, but CUDA 12.0 cannot

- <https://developer.nvidia.com/cuda-downloads>

Install latest version of **cuDNN** compatible with chosen CUDA version

- <https://developer.nvidia.com/rdp/cudnn-download>

Currently best options are **CUDA 11.8** with **cuDNN 8.**7

## PyTorch

*Note*: Uninstall torch and triton before attempting any new installs

> pip uninstall torch triton

Stable: **PyTorch 1.3.1** compiled with **CUDA 11.8**:

> pip3 install torch triton torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/nightly/cu118 --force  
> pip show torch  
> 1.13.1

Experimental: **PyTorch 2.0-nightly** compiled with **CUDA 11.8** and with **Triton** for script optimizations:

> pip3 install --pre torch torchvision torchaudio torchtriton --extra-index-url https://download.pytorch.org/whl/nightly/cu118 --force  
> pip show torch  
> 2.0.0.dev20230113+cu118  

*Note*
- Torch 2.0 comes with its own Triton package `torchtriton` while Torch 1.3 requires separate `triton` package  
- If you have default **OpenAI** version of `triton`, uninstall it before installing `torch` **2.0**  

### Monkey-patching

Torch comes with its own version of `cuDNN` which is great for simplicity,  
but not so great if your performance is 50% of what's expected

> ~/.local/lib/python3.10/site-packages/torch
> rm libcudnn*
> export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64

### From Source

<https://github.com/pytorch/pytorch#from-source>

## Xformers

Highly recommended for significant performance boost  

Set your environment so `xformers` can be optimized for *your* GPU

> python -c 'import torch; print(torch.cuda.get_device_capability())'
> (8, 6)
> export TORCH_CUDA_ARCH_LIST="8.6"

Rebuild `xformers`

> pip install ninja setuptools  
> pip install -v -U git+https://github.com/facebookresearch/xformers.git@main#egg=xformers  

This will compile `xformers` for your system which is preferred over using pre-built wheel

Check functionality using:

> python -m xformers.info

Make sure that all fields marked with `memory_efficient` are set to `available`  

## Accelerate

Recommended to run in **FP16** mode with **Dynamo** accelerators  
But...**Dynamo** is only supported with **Torch 2.0**!
Otherwise, run without **Dynamo**

> accelerate config

  - In which compute environment are you running? This machine
  - Which type of machine are you using? No distributed training
  - Do you want to run your training on CPU only (even if a GPU is available)? [yes/NO]: no
  - Do you wish to optimize your script with torch dynamo?[yes/NO]: yes
  - Which dynamo backend would you like to use? inductor
  - Do you want to use DeepSpeed? [yes/NO]: no
  - What GPU(s) (by id) should be used for training on this machine as a comma-seperated list? [all]: all
  - Do you wish to use FP16 or BF16 (mixed precision)? fp16

> accelerate test

## Python

You can install `python` itself from sources

Download from <https://www.python.org/downloads/source/>

Configure:
> export CFLAGS="-march=native -O3 -pipe -Wno-unused-value -Wno-empty-body -DNDEBUG"  
> ./configure --prefix /usr --enable-optimizations --with-lto --enable-loadable-sqlite-extensions  
> time make -j16  

Check: 
> python -c 'import sysconfig; print(sysconfig.get_config_var("PY_CFLAGS"))'

Do side-by-side install:
> sudo make altinstall  
> sudo update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.11 100

Switch to new `python` for the session only:

> PYTHON="/bin/python3.11"
> $PYTHON -m pip install --pre torch torchaudio torchtriton --extra-index-url https://download.pytorch.org/whl/nightly/cu118 --force
> ./automatic install
