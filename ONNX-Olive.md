# ONNX Runtime (experimental support)

SD.Next includes experimental support for ONNX Runtime.

## How to

You should switch branch to `olive`.

Change `Execution backend` to `diffusers` and `Diffusers pipeline` to `ONNX Stable Diffusion` or `ONNX Stable Diffusion with Olive` on `System` tab.

## Performance

The performance depends on the execution provider.

## Execution Providers

|                           | ONNX | Olive | GPU | CPU |
|---------------------------|------|-------|-----|-----|
| CPUExecutionProvider      | ✅    | ❌     | ❌   | ✅   |
| DmlExecutionProvider      | ✅    | ✅     | ✅   | ❌   |
| CUDAExecutionProvider     | ✅    | ❌     | ✅   | ❌   |
| ROCMExecutionProvider     | ✅    | 🚧     | ✅   | ❌   |
| OpenVINOExecutionProvider | ✅    | ❌     | ✅   | ✅   |

### CPUExecutionProvider

Not recommended.

Enabled by default.

### DmlExecutionProvider

Mostly recommended if you want Olive.

You can select DmlExecutionProvider by installing `onnxruntime-directml`.

### CUDAExecutionProvider

Not tested with Olive.

You can select CUDAExecutionProvider by installing `onnxruntime-gpu`.

### ROCMExecutionProvider

Olive for ROCM ep is working in progress.

You can select ROCMExecutionProvider by installing `onnxruntime-training` built with ROCm from [here](https://download.onnxruntime.ai/).

### OpenVINOExecutionProvider

Not tested.

You can select OpenVINOExecutionProvider by installing `openvino` and `onnxruntime-openvino`.

## FAQ



# Olive (experimental support)

Olive is an easy-to-use hardware-aware model optimization tool that composes industry-leading techniques across model compression, optimization, and compilation. (from [pypi](https://pypi.org/project/olive-ai/))

Currently, SDXL is not supported.

**This feature is EXPERIMENTAL. If you run this, your existing installation may be broken. Run it in a new installation or in a new virtual environment.**

## How to

You should switch branch to `olive`.

Go to `System` tab → `Diffusers Settings` and set `Diffusers pipeline` to `ONNX Stable Diffusion with Olive`.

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

Target models can be .safetensors, .ckpt, Diffusers and the optimization takes time depending on your system and execution provider.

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

| Olive with DmlExecutionProvider | ROCm |
|-------|------|
|![Olive](https://github.com/vladmandic/automatic/assets/39524005/ba907f5d-baa3-496a-8de7-b08996f2839a)|![ROCm](https://github.com/vladmandic/automatic/assets/39524005/365eeae9-e666-4641-9333-0aa79dd43ddf)|

## Pros and Cons

### Pros

- The generation is faster.
- Uses less graphics memory.

### Cons

- Optimization is required for every models and image sizes.
- Some features are unavailable.

## FAQ

### An error occurs at the begin of the generation process.

Run this command and try again:
```
(venv) $ pip uninstall onnxruntime onnxruntime-... -y
```