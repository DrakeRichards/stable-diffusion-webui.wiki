# Installing SD.Next

## Prerequisites

- [Install Python and Git](#install-python-and-git)

### Nvidia Graphics Card Note

- Please note that if you are using an Nvidia graphics card in Windows 10/11, ensure that your driver version is [optimal for Stable Diffusion](https://github.com/vladmandic/automatic/discussions/1285).
- If needed (highly recommended), roll back to the last 531 version by downloading it from these links:  
  - [Download Desktop nVidia GeForce Driver 531.79](https://www.nvidia.com/download/driverResults.aspx/204771/en-us/)  
  - [Download Notebook nVidia GeForce Driver 531.79](https://www.nvidia.com/download/driverResults.aspx/204772/en-us/)
- Alternatively, you can follow [Nvidia's instructions to disable System Memory Fallback for Stable Diffusion](https://nvidia.custhelp.com/app/answers/detail/a_id/5490).

## General Installation

### Initial Installation

1. Clone the repository by running `git clone https://github.com/vladmandic/automatic <optional directory name>` in your desired location.
1. Navigate into the cloned directory.
1. Run `webui.bat --debug` (Windows) or `webui.sh --debug` (Linux/Mac) to start the web interface.
   - DirectML/AMD owners on Windows should additionally start with `--use-directml`
   - ROCm/Linux users can optionally start with `--use-rocm` if your setup is not autodetected.
   - Intel OneAPI XPU users should start with `--use-ipex`
   - For the initial setup and future tech support, it is advisable to include the `--debug` option. This will provide more detailed information, which can be helpful until the Diffusers backend becomes fully feature complete from Huggingface and any potential compatibility issues are resolved.
1. When asked to download the default model, you can safely choose `N` to skip the download.

### First-Time Setup

Once the web interface starts running, you may want to adjust these settings in the `System` tab:

1. If you already have models, LoRAs, Embeddings, LyCORIS, etc. set your paths in the `System Paths` page now, especially if you started with `--models-dir`, you won't need to use it afterwards. Pay special attention to the `Folder with Hugggingface models` entry as that is where diffusers models will download to if you use the Huggingface downloader.
1. If you intend to use the Diffusers backend and/or SDXL, go to the `User Interface` page and add `sd_model_refiner`, `diffusers_pipeline`, and `sd_backend` to the `Quicksettings list` setting. This will make controlling SDXL much easier.
1. Optionally, we have just added a new theme, `Amethyst-Nightfall`, (It's purple!). You can select that at the top of the `User Interface page` in the `UI theme` setting.
1. Click `Apply settings`. This will also apply some defaults from built-in extensions.
1. Click `Restart Server`.

## Installing SDXL

To use SDXL with SD.Next, all you need to do is download these two files into your models folder.  

- [SD-XL Base](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/blob/main/sd_xl_base_1.0.safetensors)  
- [SD-XL Refiner](https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0/blob/main/sd_xl_refiner_1.0.safetensors)  

[More detailed instructions for installation and use here.](https://github.com/vladmandic/automatic/wiki/SD-XL)

## Install Python and Git

To install Python and Git on Windows and macOS, please follow the instructions below:

### Windows

#### Git

1. Download Git for Windows from the following link: [Git for Windows](https://git-scm.com/download/win)
1. Run the downloaded `.exe` file and follow the installation wizard.
1. During the installation process, make sure to check the box for "Use Git from the Windows Command line and also from 3rd-party-software" to add Git to your system's PATH.
1. Complete the installation by following the on-screen instructions.

#### Python

1. Download Python for Windows from the following link: [Python for Windows](https://www.python.org/ftp/python/3.10.11/python-3.10.11-amd64.exe)
1. Run the downloaded `.exe` file and follow the installation wizard.
1. On the "Customize Python" screen, make sure to check the box for "Add Python to PATH."
1. Continue the installation by following the prompts.
1. Once the installation is complete, you can open the command prompt and verify that Python is installed by executing `python --version` and `pip --version` to check the Python and Pip versions respectively.

### MacOS

#### Git

1. Download Git for macOS from the following link: [Git for macOS](https://git-scm.com/download/mac)
1. Open the downloaded `.pkg` file and follow the installation instructions.
1. During the installation process, make sure to check the box for "Install Git Bash" to have a command-line Git interface.
1. Complete the installation by following the prompts.

#### Python
1. Download Python for macOS from the following link: [Python for macOS](https://www.python.org/ftp/python/3.10.11/python-3.10.11-macos11.pkg)
1. Open the downloaded `.pkg` file and follow the installation instructions.
1. On the "Introduction" screen, click "Continue," and then "Install" on the subsequent screen.
1. Authenticate the installation using your macOS password.
1. On the "Install Python 3.10" screen, make sure to check the box for "Add Python 3.10 to PATH."
1. Continue the installation by following the prompts.
1. Once the installation is complete, open the Terminal application and verify that Python is installed by executing `python3 --version` and `pip3 --version` to check the Python and Pip versions respectively.
