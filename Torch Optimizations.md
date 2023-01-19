## CUDA

Install latest version of **CUDA** that matches major version of your **PyTorch**  
For example, CUDA 11.8 can be used with PyTorch compiled for CUDA 11.7, but CUDA 12.0 cannot

- <https://developer.nvidia.com/cuda-downloads>

Install latest version of **cuDNN** compatible with chosen CUDA version

- <https://developer.nvidia.com/rdp/cudnn-download>

## PyTorch

Stable: **PyTorch 1.3.1** compiled with **CUDA 11.8**:

> pip3 install torch torchvision torchaudio torchtriton --extra-index-url https://download.pytorch.org/whl/nightly/cu118 --force  
> pip show torch  
> 1.13.1

Experimental: **PyTorch 2.0-nightly** compiled with **CUDA 11.8** and with **Triton** for script optimizations:

> pip3 install --pre torch torchvision torchaudio torchtriton --extra-index-url https://download.pytorch.org/whl/nightly/cu118 --force  
> pip show torch  
> 2.0.0.dev20230113+cu118  

*Note*: if you have default **OpenAI** version of `triton`, uninstall it before installing `torch`

> pip uninstall triton

## Xformers

Highly recommended for significant performance boost

> pip install ninja setuptools  
> pip install -v -U git+https://github.com/facebookresearch/xformers.git@main#egg=xformers  
> python -m xformers.info

This will compile `xformers` for your system which is preferred over using pre-built wheel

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
