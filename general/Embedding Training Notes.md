## Textual Inversion

Learn to generate specific concepts by describing them using new words using tokens in the embedding space of a pre-trained model  
Saves token-to-vector data in embedding file  

- Requires min 10 max 100 images  
- Set vectors per token to max 0.1 of images  
  Example: 50 images => 1 token for lower precision that can be styled or 5 tokens for more precise embedding  
  Resulting embedding is 4Kb per token  
- Set max steps to 20-100x of images  
  Example: 50 images => 1000-5000 steps  
- Training runs 4.75 it/s on RTX3060  
- Framing matters: have only one subject in photo  
- Do not overfit or its impossible to apply styles  

Using Embeddings:
- Named embedding can be used as exact *subject* or *style* applied to class - and it depends which one fits better  
- Depending on params Sampler/Steps/CFGScale, different prompt style may fit better  
- Examples:
  - "illustration of a vlado front portrait, style of cyberpunk"
  - "cyberpunk illustration of a vlado front portrait"
  - "cyberpunk illustration of a man front portrait, style of vlado"

Links:
- <https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Textual-Inversion>
- <https://github.com/huggingface/diffusers/tree/main/examples/textual_inversion>

Examples:
- <https://huggingface.co/spaces/sd-concepts-library/stable-diffusion-conceptualizer>
- <https://cyberes.github.io/stable-diffusion-textual-inversion-models/>
- <https://gitlab.com/16777216c/stable-diffusion-embeddings>
- <https://rentry.org/embeddings>

### Steps:

- train -> create embedding
  - name: `xxx`
  - initialization text: `person`
  - vectors per token: `2`
- train -> preprocess images
  - source: `/home/vlado/dev/generative-art/train/input/xxx`
  - destination: `/home/vlado/dev/generative-art/train/process/ana`
  - auto focal point crop: `true`
  - use blip for caption: `true`
- train -> train
  - embedding: `xxx`
  - learning rate: `0.001`
  - batch size: `1`
  - dataset directory: `/home/vlado/dev/generative-art/train/process/xxx`
  - log directory: `/home/vlado/dev/generative-art/train/log`
  - prompt template: `/home/vlado/branches/automatic/textual_inversion_templates/subject_filewords.txt`
  - max steps: `5000`

## Finetuning

Adds specific retraining using sample images to existing model starting from a known checkpoint  
Changes weights of the source model  

## Dreambooth

Essentially model fine tuning, but it tries to keep from forgetting/overwriting adjacent concepts during the tuning  
Changes weights of the source model  

Links:
- <https://github.com/d8ahazard/sd_dreambooth_extension>

## Hyper Network

Finetune model and save as extension model instead of modifying original  
Basically an adaptive head which takes information from late in the model but injects information from the prompt 'skipping' the rest of the model  
Similar to fine tuning the last 2 layers of a model but it gets much more signal from the prompt  
