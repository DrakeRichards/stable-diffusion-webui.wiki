# Notes
## Backend
Diffusers backend is faster, uses less VRAM and more stable than the Original backend.

If you don't use extensions that is only compatible with the Original backend, use Diffusers.


## Data Types
BF16 is faster on the Original backend.

FP16 and BF16 has really similar performance on the Diffusers backend.


## Extreme Resolutions
Use Diffusers Backend and enable Attention Slicing from Diffusers Settings if you want to go beyond 2032x2032.

Enabling Attention Slicing will have %5 impact on performance.

Also enable VAE Tiling and enable Model Move options if you don't want to run out of VRAM.


## Errors with ipexrun
If you get random errors at the startup, it's probably from ipexrun.

Start the WebUI without `--use-ipex` to disable ipexrun.


# Docker Image
You can use a docker image if you don't want to manually install everything:

https://blog.nuullll.com/ipex-sd-docker-for-arc-gpu/#/getting-started

# Linux and WSL Installation
## Setup WSL on Windows
Follow these instructions to setup Linux environment if you are on Windows, then continue with Ubuntu instructions.

* Enter "Windows features" in Windows search bar and select "Turn Windows features on or off".
* Enable both "Virtual Machine Platform" and "Windows Subsystem for Linux" and click OK.
* Restart your computer once update is complete.
* Open PowerShell and execute `wsl --update`.
* Download Ubuntu 22.04 from Windows Store.
* Start Ubuntu 22.04 and finish user setup.



## Install Intel OneAPI and Compute Runtime
### Ubuntu
Use Ubuntu 23.04 or newer because we will need Linux 6.2 kernel or newer.

Update your kernel to at least Linux 6.2 if you are on older Ubuntu builds.

Note: Updating kernel is not neccesary for WSL.


Then add the package lists for Intel OneAPI:

```
sudo apt-get install -y gpg-agent wget
wget -qO - https://repositories.intel.com/graphics/intel-graphics.key | sudo gpg --dearmor --output /usr/share/keyrings/intel-graphics.gpg
echo 'deb [arch=amd64,i386 signed-by=/usr/share/keyrings/intel-graphics.gpg] https://repositories.intel.com/graphics/ubuntu jammy arc' | sudo tee /etc/apt/sources.list.d/intel.gpu.jammy.list
wget -O- https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB | gpg --dearmor | sudo tee /usr/share/keyrings/oneapi-archive-keyring.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.gpg] https://apt.repos.intel.com/oneapi all main" | sudo tee /etc/apt/sources.list.d/oneAPI.list
sudo apt update && sudo apt upgrade -y
```


Then install the necessary packages:
```
sudo apt-get install intel-opencl-icd intel-level-zero-gpu level-zero intel-media-va-driver-non-free libmfx1 libgl-dev intel-oneapi-compiler-dpcpp-cpp intel-oneapi-mkl python3-pip python3-venv git unzip liblzma-dev libgoogle-perftools-dev
```


### Arch Linux
Install `git unzip python-pip python-virtualenv intel-media-driver intel-oneapi-basekit intel-compute-runtime intel-graphics-compiler intel-opencl-clang` from the official package lists and install `python310` from AUR.

You can use Yay to install all of them at once:
```
yay -S python310 git unzip python-pip python-virtualenv intel-media-driver intel-oneapi-basekit intel-compute-runtime intel-graphics-compiler intel-opencl-clang
```




## Using Stable Diffusion WebUI SD.Next
Install Stable Diffusion WebUI SD.Next from Github:
```
git clone https://github.com/vladmandic/automatic
```

Then enter into the automatic folder:
```
cd automatic
```

Then start WebUI with this command:

Note: Add `python_cmd="python3.10"` to the start if you are using Arch Linux.
```
./webui.sh --use-ipex
```
Note: It will install the necessary libraries at the first run so it will take a while depending on your internet.