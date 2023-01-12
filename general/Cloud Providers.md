# Cloud for deep learning

## IaaS

### Minimum Requirement

nVidia RTX A6000 Ampere  
- upgrade to Ada when available  
- upgrade to A100 for scale  

### Public clouds with GPUs

- Big-3: AWS GPU Instances, Azure GPU VMs, Google Cloud GPU and TPU
- Other: IBM, Oracle, Alibaba, Tenecent, Baidu, etc. - pretty much anyone with large public cloud

### Specialized ML-first providers  

Tons of small providers  
Possible issues with reliablity, availably, security  
Cost typically 70%+ lower than prominent public clouds  

Best options
- [vast.ai](https://vast.ai/)  
  $0.61/$0.16 reserved/interruptible  
  by far the cheapest, but hosting is non-decicated, its more of a match-making from anywhere  
  ok for initial work, but cannot host production like that  
- [Lambda](https://lambdalabs.com/)  
  $0.80/h reserved  
  good reputation as nvidia partner  
  still far behind public cloud providers in other related items required for production  

## PaaS

Interesting option for research work  
Cheap (from free to small monthly fee)  

- <https://colab.research.google.com/>
- <https://www.kaggle.com/>
- <https://deepnote.com/>
