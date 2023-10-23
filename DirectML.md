# DirectML

SD.Next includes support for PyTorch-DirectML.

## How to

Add `--use-directml` on commandline arguments.

For details, go to [Installation](https://github.com/vladmandic/automatic/wiki/Installation#general-installation).

## Performance

The performance is quite bad compared to ROCm.

If you are familiar with Linux system, we recommend ROCm.

## FAQ

### DirectML does not collect garbage memory.

PyTorch-DirectML does not access graphics memory by indexing. Because PyTorch-DirectML's tensor implementation extends [OpaqueTensorImpl](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/OpaqueTensorImpl.h), we cannot access the actual storage of a tensor.

### An error occurs with no error message.

If you met `RuntimeError` with no error message (or empty), please report us via GitHub issue or Discord. (please check whether there's a duplicated issue)

### It does not work properly with FP16.

If it works with FP32, please report us via GitHub issue or Discord. (please check whether there's a duplicated issue)

### The terminal is suddenly frozen during generation.

Please report us via GitHub issue or Discord. (please check whether there's a duplicated issue)

# Olive (experimental support)

Olive is an easy-to-use hardware-aware model optimization tool that composes industry-leading techniques across model compression, optimization, and compilation. (from [pypi](https://pypi.org/project/olive-ai/))

Currently, SDXL is not supported.

**This feature is EXPERIMENTAL. If you run this, your existing installation may be broken. Run it in a new installation or in a new virtual environment.**

## How to

You should switch branch to `olive`.

You don't need to modify your commandline arguments.

Go to `System` tab → `Diffusers Settings` and set `Diffusers pipeline` to `ONNX Stable Diffusion (Olive)`.

Guide on YouTube:
<div>
  <a href="https://www.youtube.com/watch?v=FReigc88fss" target="_blank">
    <img 
      src="https://img.youtube.com/vi/FReigc88fss/0.jpg" 
      alt="Guide" 
      style="width:100%;">
  </a>
</div>

### From checkpoint

Model optimization occurs automatically before generation.

Target models can be .safetensors, .ckpt, Diffusers and the optimization takes 5-10 minutes depending on your system.

The optimized models are automatically cached and used later to create images of the same size (height and width).

### From Huggingface

If your system memory is not enough to optimize model or you don't want to waste your time to optimize the model yourself, you can download optimized model from Huggingface.

Go to `Models` → `Huggingface` tab and download optimized model.

There's [an optimized version](https://huggingface.co/lshqqytiger/stable-diffusion-v1-5-olive) of `runwayml/stable-diffusion-v1-5`.

Guide on YouTube:
<div>
  <a href="https://www.youtube.com/watch?v=D5ST2o10ROA" target="_blank">
    <img 
      src="https://img.youtube.com/vi/D5ST2o10ROA/0.jpg" 
      alt="Guide" 
      style="width:100%;">
  </a>
</div>

## Performance

| Property         | Value                                                      |
|------------------|------------------------------------------------------------|
| Prompt           | a castle, best quality                                     |
| Negative Prompt  | worst quality                                              |
| Sampler          | Euler                                                      |
| Sampling Steps   | 20                                                         |
| Device           | RX 7900 XTX 24GB                                           |
| Version          | olive-ai(0.3.3) onnxruntime-directml(1.16.1) ROCm(5.6) torch(olive: 1.13.1, rocm: 2.1.0) |
| Model            | runwayml/stable-diffusion-v1-5 (ROCm), lshqqytiger/stable-diffusion-v1-5-olive (Olive) |
| Precision        | fp16                                                       |
| Token Merging    | Olive(0, not supported) ROCm(0.5)                         |

| Olive | ROCm |
|-------|------|
|![Olive](https://github.com/vladmandic/automatic/assets/39524005/b451e19d-3bd6-44ea-bead-426e4954e7dc)|![ROCm](https://github.com/vladmandic/automatic/assets/39524005/365eeae9-e666-4641-9333-0aa79dd43ddf)|

## Pros and Cons

### Pros

- The generation is faster than PyTorch-DirectML.
- Uses less graphics memory than PyTorch-DirectML.
- Uses graphics memory more efficiently than PyTorch-DirectML.

### Cons

- Optimization is required for every models and image sizes.
- Some features are unavailable.

## FAQ

### An error occurs at the begin of the generation process.

Run this command and try again:
```
(venv) $ pip uninstall onnxruntime onnxruntime-directml -y
```