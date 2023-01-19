# Stable Diffusion Models                 

Grid examples for each of models  

## Links

- <https://huggingface.co/models?other=stable-diffusion>  
- <https://rentry.org/sdmodels>  
- <https://rentry.co/LFTBL>  
- <https://stadio.ai/models>  
- <https://civitai.com/>

## Original

CompVis/RunwayML/StabilityAI

> sd-v14-compvis.ckpt  
> sd-v15-runwayml.ckpt  
> sd-v20-512-base-ema-stabilityai.ckpt  
> sd-v21-512-base-ema-stabilityai.ckpt  
> sd-v20-768-v-ema-stabilityai.ckpt  
> sd-v21-768-v-ema-stabilityai.ckpt  

### Notes

- **SD1x**  
  All models generate 6x3x4 grid of 512x512 in ~03:30  
  Large community support/resources  
- **SD2x**  
  Models require individual config files  
  Models are censored  
  Embeddings not compatible with SD 1.x (vector size 1024)  
  Minimum community support/resources  
  Base (EPS) models generate 6x3x4 grid of 512x512 in ~03:10 (faster than SD15)  
  V-models generates 3x3x4 grid of 768x768 in ~05:10 (4x slower even at FP16)  
  V-models may require FP32 or results in NaN / black image (especially SD21)  
  SD20 some built-in embeddings are watermarked (?!), no noticeable issues with SD21

## Trained

- UltraSkin  
  Trained on SD 2.1 V 768
  keyword: teen, twenties, thirties  
  > sd-v21-768-ultraskin-09

- Waifu Diffusion  
  Trained on 600k high-resolution Danbooru images  
  > waifu-v13.ckpt  

- Anything  
  Anime model  
  > anything-v3.ckpt  

- TrinArt/Derida  
  Trained by 19.2M anime/manga style images  
  > trinart-derida-v2.ckpt  

- TrinArt/TrinSama Sep11500
  Trained on 40k high resolution manga/anime-style pictures  
  > trinart-trinsama-v2.ckpt  

- Zeipher F222  
  Female nude with better anatomy, underground model  
  > zeipher-f222.ckpt  

- SmirkingFace EB v1.1 SD 50%  
  Female nude with better anatomy, patreon model  
  EB variation fully compatibile, EBL uses extended architecture  
  SB50 variation is toned down with re-merge with SD15  
  Training dataset is tagged and groupped  
  > smirkingface-eb11-sd50  

- Easter Epoch 9  
  NSFW trained on GelBooru and E621, underground model  
  Extensively tagged training dataset  
  > easter-e9.ckpt  

- OpenJourney v2  
  Fine tuned on Midjourney images by PromptHero (finetune version)  
  > openjourney-v2.ckpt  

- PFG
  NSFW underground
  > pfg.safetensors

- H&A 3DKX  
  SFW model for 3D renders  
  > ha-3dkx-10b.safetensors  

- Epic Diffusion  
  General improvements  
  > epic-diffusion.ckpt  

- DreamLike PhotoReal v2  
  > dreamlike-photoreal-v2.ckpt  

- MoistMix 10  
  > moistmix-10.safetensors  

- Unstable PhotoReal v5  
  NSFW  
  > unstable-photoreal-v5.ckpt  

- Aloevera's Simpmaker 3K1  
  > aloeveras-simpmaker-3k1.ckpt  

- Babes  
  nsfw  
  > babes-v11.safetensors  

- SDHero-Bimbo-Bondage  
  > sdhero-bimbobondage-v1.ckpt  

- aEros: Art & Eros  
  > art-eros.safetensors

- HotFantasy AI
  > hot-fantasy-ai-v1.safetensors

- Realistic Vision v1.1
  > realistic-vision-v11.ckpt

## Dreambooths

*Note: Dreambooth models requires keyword to trigger*

- Chroma  
  Fine tuned with metallic-like images  
  Keyword: ChromaV5  
  > db-chroma-v5.ckpt  

- OpenJourney  
  Fine tuned on Midjourney images by PromptHero (dreambooth version)  
  Keyword: mdjrny-v4 style  
  > db-openjourney-v40.ckpt  

- AnalogDiffusion  
  Trained on a diverse set of analog photographs  
  Keyword: analog style  
  > db-analog-diffusion-v10.ckpt  

- ModernDisneyStyle  
  Train on disney movies screencaps  
  Keyword: modern disney style  
  > db-modern-disney.ckpt  

- DreamlikeDiffusion  
  Trained on high quality art, made by dreamlike.art  
  Keyword: dreamlikeart  
  > db-dreamlike-diffusion-v1.0.ckpt  

- 22h/Vintedois  
  Trained with high-quality images with simple prompts to avoid prompt engineering  
  Keyword: estilovintedois  
  > db-vintedois.ckpt  

- PortraitPlus  
  Trained on a diverse set of close to medium range portraits of people  
  Keyword: portrait+  
  > db-portraitplus-v10.ckpt

## Blends

*Note: Hard to find balanced merge to avoid everyone-is-asian or everyone-is-a-teenage-blonde look when using embeddings*

- BerryMix  
  Novel Ai / Stable Diffusion 1.4 / Zeipher F111 / and r34_e4  
  > mix-berrymix.ckpt  

- HassanBlend  
  Stable Diffusion 1.5 / Novel Ai / Zeipher F111 / Pyro's Blowjob Model v1.0 / Missionary / r34 / gg / f222  
  > mix-hassanblend-v14.ckpt  

- Sam-Does-Art  
  Cartoon-like, no info  
  Keyword "samdoesarts style"  
  > mix-sam-does-arts.ckpt  

- Sam-Does-Sexy  
  samdoesarts / midjourney / f222 / chimera / ghibli / thepit bimbo / sxd  
  > mix-sam-does-sexy.safetensors  

- ProtoGen-v22  
  f22 / elldrethSLucidMix_V10 hassanBlend14 / seek_art_mega_v1 / modelshoot  
  > mix-protogen-v22.ckpt  

- ProtoGen-x34  
  protogen-v22 / roboDiffusion_v1.ckpt / openjourney-v2 / analog-diffusion / rpg_v2  
  > mix-protogen-x34.ckpt  

- ProtoGen-x53
  ProtoGen-x34 - Robodiffusion + Dreamlike-PhotoReal V.2
  > mix-protogen-x53.ckpt

- ProtoGen-x58  
  Dreamlike-PhotoReal V.2 / modelshoot-1.0 / roboDiffusion_v1 / MoistMix / HASDX
  > mix-protogen-x58.ckpt  

- Elldreths-Dream  
  pyros-model-a / f111/ anything  
  > mix-elldreths-dream.ckpt  

- Elldreths-Lucid  
  dreamlike / f222  
  > mix-elldreths-lucid.ckpt  

- Elldreths-Retro  
  elldreth-lucid / pulp-art  
  > mix-elldreths-retro.ckpt  

- Elldreths-Vivid  
  F222 / Dreamlike / 3DKX_1.0b / jomad
  > mix-elldreths-vivid.ckpt  

- UltimateMix v3  
  Novel AI, SF-EB1.1, F111, F222, Classic Animation, Modern Animation, SamDoesArt V3, OpenJourney Epoch3  
  > mix-ultimatemix-v3.ckpt  

- URPM: Uber Realistic Porn Merge  
  nsfw  
  > uberrealisticpornmerge-v11.ckpt  

- PPP: PurePornPlus  
  nsfw  
  F222 / BerryMix / HassanBlend1.4  
  > mix-purepornplus-v1.ckpt

- Udon Noodle Mix
  nsfw anime
  any3 / f222 / sd1.5 / cafe / elysani3
  > mix-udonnoodle.safetensor

## Study

**Prompt** | portrait of vlado in the foreground in the city with people dancing in the background during christmas with snow falling, high detailed, shot on canon 5d  
**Negative** | foggy, blurry, blurred, duplicate, ugly, mutilated, mutation, mutated, out of frame, bad anatomy, disfigured, deformed, censored, low res, watermark, text, poorly drawn face, signature  
**Settings** | Scheduler Euler a | Steps 20 | Batch 4 | CFG Scale 6 | Seed -1 &larr; *note this study is with random seed so results will differ from model to model*  
**VAE** | vae-ft-mse-840000-ema-pruned  
**X/Y plot**  
  &rarr; Prompt S/R | vlado, lee, marcel, beautiful girl, leila, abby (for SD2x embeddings were replaced with: man, beautiful girl, tiger)  
  &rarr; Prompt S/R | city, forest, beach  


> mix-gtm-ultimateblend-v1.safetensors
> hentaimodel-grapefruit.v23.safetensors
> mix-hassanblend-v15.ckpt
> mix-ayonmix-v2.safetensors
