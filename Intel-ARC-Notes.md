# Linux and WSL Installation
Follow the steps from this page: TODO


# Performance Notes
## Backend:
Diffusers backend is faster, uses less VRAM and more stable than the Original backend.

If you don't use extensions that is only compatible with the Original backend, use Diffusers.


## Data Types
**FP16:** FP16 is faster on the Diffusers backend.

**BF16:** BF16 is faster on the Original backend.


## Extreme Resolutions
Use Diffusers Backend and enable Attention Slicing from Diffusers Settings if you want to go beyond 2032x2032.

Enabling Attention Slicing will have %5 impact on performance.

Also enable VAE Tiling and enable Model Move options if you don't want to run out of VRAM.