## Dynamic Prompts

Plugin: <https://github.com/adieyal/sd-dynamic-prompts>

Expressive template language for random or combinatorial prompt generation

Example:
Params: Sampler DPM2 | CFG Scale 6 | Steps 20
Prompt: __prefix__ of person __embedding__ standing next to a __object__ in a __place__ during __time__
Folder: automatic/extensions/sd-dynamic-prompts/wildcards:
- prefix: photo, drawing, illustration, painting, pencil sketch, artgerm rendering, pixar rendering, jeremy chong painting, steampunk illustration, 3d model vray render, etc.
- embeddding: 
- object: nothing, beautiful young woman, race car, motorbike, spaceship, etc.
- place: space, balcony, city, coast, mountain
- time: sunrise, day, night
Magic: (option to generate modifiers dynamically)

## Magic Prompt

Plugin: <https://huggingface.co/spaces/Gustavosta/MagicPrompt-Stable-Diffusion>

Example Prompt: beautiful cute girl in a busy city street with a people walking during night, fantasy, high detailed, sharp focus, cyberpunk style
- Magic Prompt #1: beautiful cute girl in a busy city street with a people walking during night, fantasy, high detailed, sharp focus, cyberpunk style, digital painting, artstation, concept art, 4 k, art by roberto ferri and greg rutkowski,
- Magic Prompt #1: beautiful cute girl in a busy city street with a people walking during night, fantasy, high detailed, sharp focus, cyberpunk style, concept art, character art, digital painting, painterly, trending on artstation, by karol bak, by charlie bowater, by ross tran, ultra detailed, character design, concept art,
- Magic Prompt #1: beautiful cute girl in a busy city street with a people walking during night, fantasy, high detailed, sharp focus, cyberpunk style digital painting, concept art, character art, art by pascal blanche and greg rutkowski, masterpiece
- Magic Prompt #1: beautiful cute girl in a busy city street with a people walking during night, fantasy, high detailed, sharp focus, cyberpunk style, octane render, 4 k, artstation, by greg rutkowski, by hayao miyazaki by artgerm, highly detailed, sacred geometry, mathematics, snake, geometry

## Prompt Travel

Plugin: <https://github.com/Kahsolt/stable-diffusion-webui-prompt-travel>

Interpolation of hidden embedded vectors to make seemingly-continous images sequences

Example Multi-line Prompt:  
- digital painting the city during night, sharp focus, high detailed, concept art, by greg rutkowski  
- digital painting of vlado-t2-3000 in the city during night, sharp focus, high detailed, concept art, by greg rutkowski  
- digital painting of vlado-t2-3000 facing sideways in the city during night, sharp focus, high detailed, concept art, by greg rutkowski  
- digital painting of vlado-t2-3000 facing forward in the city during night, sharp focus, high detailed, concept art, by greg rutkowski  
- portrait of vlado-t2-3000 during night, sharp focus, high detailed, concept art, by greg rutkowski  

## Seed Travel

Plugin: <https://github.com/yownas/seed_travel>

Create a number of images by morphing between the two points of noise generated images that exists between seeds.

Example Prompt: digital painting vlado-t2-2000 in the city during night, sharp focus, high detailed, concept art, by greg rutkowski  
Destination seeds: 2163687043,2343256215,3698347480,353333784,363208016

## Deforum

Plugin: <https://github.com/deforum-art/deforum-for-automatic1111-webui> <https://github.com/deforum/stable-diffusion>

Creates animation in different modes: video-input, 2D, pseudo-2D, 3D
