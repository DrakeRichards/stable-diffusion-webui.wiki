# SD-XL

## Downloading SD-XL

You can simply download these two files from Huggingface and place them into your normal checkpoint directory, though we recommend a subfolder.

* [SD-XL Base](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/blob/main/sd_xl_base_1.0.safetensors)
* [SD-XL Refiner](https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0/blob/main/sd_xl_refiner_1.0.safetensors)

## Setup for SD-XL

To facilitate easy use of SD-XL and swapping between refiners, backends, and pipelines, we recommend selecting the  
following items in your Settings Tab, on the User Interface page:

![image](https://github.com/vladmandic/automatic/assets/108482020/59688e46-7056-42b6-a8bd-3a53008c9663)

Once you select them, hit Apply settings, and then Restart server.
When the server returns to being active and your browser page reloads, the Quicksettings  
at the top of your screen should look like this (assuming you were using SDXL):

![image](https://github.com/vladmandic/automatic/assets/108482020/82b78692-47e8-4604-bf66-df0d90409d65)

## Using SD-XL

* To use SD-XL, first SD.Next needs to be in Diffusers mode, not Original, select it from the Backend radio buttons.
* Then select Stable Diffusion XL from the Pipeline dropdown.
* Next select the sd_xl_base_1.0.safetensors file from the Checkpoint dropdown.
* (optional) Finally select the sd_xl_refiner_1.0.safetensors file from the Refiner dropdown.

## MEDVRAM and LOWVRAM

If you have a GPU with 10GB or less, or simply desire to create much larger batches of SD-XL images than is normally  
possible with any amount of VRAM, you have two options now:

### MEDVRAM

Simply start your SD.Next session with `--medvram` as a command line argument to **greatly** reduce VRAM requirements  
at the cost of inference speed.  

Optionally, if you did not start with `--medvram` you may also go into the `Settings` tab to the `Diffusers settings` page  
and enable these three checkboxes:  

![image](https://github.com/vladmandic/automatic/assets/108482020/d01c06bb-573f-417e-b909-a4f0833c8e16)

Be aware that you may not use `Enable Sequential CPU offload` while using `--medvram` or having those  `Move To` options  
active, as the `Move To` options essentially are `--medvram`, and they are mutually exclusive.

### LOWVRAM

If your GPU has 8GB or less, start your SD.Next session with `--lowvram` as a command line argument to **vastly** reduce  
VRAM requirements at the cost of even more inference speed. This is essentially the `Enable Sequential CPU offload` setting.
  
It may not be used with any of the `Move To` options, however it doesn't need them. 

Using this setting, your generations will take even longer, but you will be able to do *ridiculously* large batches of SD-XL  
images, up to and including 24 on a 12GB GPU.

We look forward to seeing how large your batches can get, do let us know on the Discord server, and we **HIGHLY RECOMMEND** that  
you continue down this guide and configure your SD.Next with the Fixed FP6 VAE!

## Fixed FP16 VAE
It is currently recommended to use a **Fixed FP16 VAE** rather than the ones built into the SD-XL base and refiner for  
significant reductions in VRAM (from 6GB of VRAM to <1GB VRAM) and a doubling of VAE processing speed.

Below are the instructions for installation and use.
- Create a folder named `sdxl-vae-fp16-fix`
- [Download VAE config file](https://huggingface.co/madebyollin/sdxl-vae-fp16-fix/blob/main/config.json) to that folder
- [Download Fixed FP16 VAE](https://huggingface.co/madebyollin/sdxl-vae-fp16-fix/blob/main/diffusion_pytorch_model.safetensors) to that folder
- Rename `diffusion_pytorch_model.safetensors` to `diffusion_pytorch_model.fp16.safetensors`
- Move the `sdxl-vae-fp16-fix` folder into the `automatic/models/VAE` (or your custom location) folder, if the `VAE` folder does not exist, create it.
- In your `Settings` tab, go to `Diffusers settings` and set `VAE Upcasting` to `False` and hit Apply.
- Select the `sdxl-vae-fp16-fix VAE` and hit `Restart server` or simply `Reload Checkpoint` to reload the model.

You should be good to go, Enjoy the huge performance boost!


## Using SD-XL Refiner

To use **refiner**, it first needs to be loaded and then it can be enabled using `Second pass` option in the UI.
Note that use of **refiner** is not necessary as **base** model can produce very good results on its own.

Refiner can be used in two-modes: as in traditional workflow or with early handover from base to refiner.  
In either case, refiner will use calculated number of steps based on `secondary steps`, but not use those values as-is.

If `refiner start` is set to `0` or `1`, then traditional workflow is used:

* Base model runs from `0` -> `100%` using number of steps specified
* Refiner model runs from `0` -> `100%` using number of calculated steps  
  Number of steps is roughly based on number of steps specified in `secondary steps` x `denoising strength`

However, in this mode, refiner may not produce much better result and will likely only smoothen the image as base model already reached 100% and there is insufficient remaining noise for refiner to do anything else.

If `refiner start` is set to any other value, then handover mode is used:

* Base model runs from `0%` -> `refiner_start%` and actual number of steps used will be lower than specified number of steps.  
  Exact number is calculated internally and roughy correlates to `refiner start` x `steps`, but not exactly.
* Refiner model runs from `refiner_start%` -> `100%` and actual number of steps used will be lower than specified number of secondary steps.  
  Exact number is calculated internally and roughy correlates to `refiner start` x `secondary steps`, but not exactly

In this mode, using different number of steps for primary and secondary pass is allowed, but may result in unexpected results as base and refiner operations will not be perferctly aligned.

Note on steps vs timesteps. In all workflows (even with original backend and SD 1.5 models), steps do not refer directly do operations internally executed. Steps are used to calcuate actual values at which operations will be executed. For example, steps=6 roughty means execute denoising at 0% -> 20%  -> 40%  -> 60%  -> 80%  -> 100%.
For that reason, specifying steps above 99 is meaningless.
