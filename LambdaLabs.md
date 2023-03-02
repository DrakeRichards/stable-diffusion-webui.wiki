# LambdaLabs

## Instances

*Notes*:
- Default software stack is ancient (OS, CUDA, Torch)  
- Initially single instance for split workloads  
- Will need min 4 instances: dev, test, train, generate  

### A10: $432/mo
  Intel Xeon Platinum 8358 30 vCPUs @ 2.60GHz / 200GB RAM / 1.4TB SSD  
  nVidia A10 / 24GB VRAM  
  Performance: 18.72 it/s  
### RTX6000: $360/mo  
  14 vCPUs / 46 GB RAM / 512 GB SSD  
  nVidia RTX 6000 / 24 GB VRAM  
  Out of capacity  
### A100: $792/mo
  30 vCPUs / 200 GB RAM / 512 GB SSD  
  nVidia A100 / 40 GB VRAM  
  Not tested  

## Install

1. Generate/download `ssh` key using ui  
    <https://cloud.lambdalabs.com/instances>

2. Connect to instance using key
    
        ssh -i ~/.ssh/vlado-lambdalabs.pem ubuntu@152.67.234.193

3. Check **OS** release
  Default is **ubuntu 20.04**  
  Target is **ubuntu 22.04**

        lsb_release -r

    Remove custom libs before upgrade

        sudo rm -f /etc/apt/sources.list.d/{graphics,nvidia,cuda}* && \
        dpkg -l | \
        awk '/cuda|lib(accinj64|cu(blas|dart|dnn|fft|inj|pti|rand|solver|sparse)|magma|nccl|npp|nv[^p])|nv(idia|ml)|tensor(flow|board)|torch/ { print $2 }' | \
        sudo xargs -or apt -y remove --purge

    Upgrade OS

        sudo apt -y update
        sudo do-release-upgrade

    Reboot  
    Fix `/etc/apt/sources.list.d/` so all repositories point to `jammy` instead of `focal` and continue

        sudo apt -y update
        sudo apt -y install lambda-stack-cuda
        sudo apt -y dist-upgrade
        python3 -m pip install --upgrade pip
        sudo reboot

4. Check **CUDA** and **Torch**
  Default is **Torch 1.12.1 CUDA 11.6 cuDNN 8.3**  
  Target is **Torch 13.1 CUDA 11.7 cuDNN 8.7**

        python -c 'import torch; import platform; print("- Python:", platform.python_version(), "Torch:", torch.__version__, "CUDA:", torch.version.cuda, "cuDNN:", torch.backends.cudnn.version(), "GPU:", torch.cuda.get_device_name(torch.cuda.current_device()), "Arch:", torch.cuda.get_device_capability());'

    Upgrade if needed  
    Should be taken care of with upgade of `lambda-stack-cuda`

        pip install torch torchaudio torchvision triton --force --extra-index-url https://download.pytorch.org/whl/cu118

5. Check **Xformers**

        python -m xformers.info

    Build if needed

        export TORCH_CUDA_ARCH_LIST="8.6"
        sudo apt install pybind11-dev
        pip install ninja setuptools pybind11 
        pip install -v -U git+https://github.com/facebookresearch/xformers.git@main#egg=xformers  

7. Install **Automatic** server

        git clone https://github.com/vladmandic/automatic
        cd automatic
        ./automatic.sh install

8. Download default models

        wget -P ~/automatic/models/Stable-diffusion/ https://huggingface.co/runwayml/stable-diffusion-v1-5/resolve/main/v1-5-pruned-emaonly.ckpt
        wget -P ~/automatic/models/VAE https://huggingface.co/stabilityai/sd-vae-ft-mse-original/resolve/main/vae-ft-mse-840000-ema-pruned.ckpt

9. Run automatic server

        ./automatic.sh public

    Navigate to: <http://152.67.234.193:7860/>

## Todo

- Open outgoing ports for remote logging
- Secure remote access
- Setup **Automatic** as service
