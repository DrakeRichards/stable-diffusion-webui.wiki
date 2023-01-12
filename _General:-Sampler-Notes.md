# Sampler Study

## Settings

LatentDiffusion: EPS Prediction mode  
Cross attention: Doggettx  
VAE: vae-ft-mse-840000-ema-pruned.ckpt  
Negative | foggy, blurry, blurred, duplicate, ugly, mutilated, mutation, mutated, out of frame, bad anatomy, disfigured, deformed, censored, low res, watermark, text, poorly drawn face, signature  
Seed | 350195690  
CFG Scale | 6  

## Studies

- X/Y Plot:  
  Sampler: Euler a, Euler, LMS, Heun, DPM2, DPM2 a, DPM++ 2S a, DPM++ 2M, DPM++ SDE, DPM fast, DPM adaptive, LMS Karras, DPM2 Karras, DPM2 a Karras, DPM++ 2S a Karras, DPM++ 2M Karras, DPM++ SDE Karras, DDIM, PLMS  
  Steps: 10, 20, 50
  - Prompt | photograph of a beautiful girl in a bikini in a foreground in the city with people in the background, sharp focus, high detailed, shot on canon 5d | Grid 8
  - Prompt | pixar 3d render of a beautiful girl in a bikini in a foreground in the city with people in the background, sharp focus, high detailed | Grid 4 
  - Prompt | illustration of a beautiful girl in a bikini in a foreground in the city with people in the background, sharp focus, high detailed, by artgerm, by greg rutkowski | Grid 4
  - Prompt | marble sculpture of a beautiful girl in a bikini | Grid 4
- X/Y Plot:  
  Sampler: Euler a, DPM++ 2S a, DPM++ SDE, LMS Karras, DPM2 Karras, DPM2 a Karras, DPM++ 2M Karras, DPM++ SDE Karras  
  Prompt S/R: vlado, lee, leila, mia, abby, marcel, linsiyee
  - Prompt | photograph of a *embedding* in a foreground on the shore, sharp focus, high detailed, shot on canon 5d | Grid 4
- X/Y Plot:  
  Sampler: Euler a, DPM++ 2S a, DPM++ SDE, LMS Karras, DPM2 Karras, DPM2 a Karras, DPM++ 2M Karras, DPM++ SDE Karras  
  Prompt S/R: vlado, lee, mia, leila, marcel, abby, ana, cassie
  - Prompt | portrait photograph of *embedding** during sunset, shot on canon 5d | Grid 4

## Results

### Personal Top-5

> Euler a, DPM++ SDE, LMS Karras, DPM2 Karras, DPM++ 2M Karras

### Performance 

|Sampler|10-Steps|50-Steps|
|----|----|----|
|Euler a | 13 | 52 |
|DPM++ SDE | 22 | 98 |
|LMS Karras | 13 | 51 |
|DPM2 Karras | 20 | 97 |
|DPM++ 2M Karras | 14 | 52 |
