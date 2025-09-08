# Drawing with LLMs: Prompt-to-SVG Generation

This project is inspired by the [Kaggle Drawing with LLMs competition](https://www.kaggle.com/competitions/drawing-with-llms).  
Instead of attempting zero-shot supervised training with only the 15 prompts available in `train.csv` (which is challenging),  
we reduced the difficulty by first expanding the dataset:

1. **Seed Prompts**: Use the 15 Kaggle prompts as seeds.  
2. **Prompt Expansion**: Generate 10,000 structurally similar prompts with LLaMA-3.  
3. **Image Generation**: Feed these prompts into *Stable Diffusion XL Turbo (sdxl-turbo)* to generate PNG images.  
4. **SVG Conversion**: Convert the generated PNGs into SVG strings.  
5. **Supervised Training**: Use the (prompt, SVG string) pairs to fine-tune *LLaMA-3-8B* for prompt-to-SVG generation.  

The goal is to build an end-to-end pipeline that leverages synthetic data to make supervised training feasible,  
and gradually approach the original Kaggle task.

---

## Data Overview

Only the final prompts and SVG strings are included in this repository; intermediate data files are omitted due to their large size. 

---

## Scripts Overview

- **generate_prompts.ipynb** → Generate new prompts using LLaMA-3.  
- **preprocess.ipynb** → Clean, merge, and prepare final datasets.  
- **llama3_8b_train.ipynb** → Fine-tune the LLaMA-3-8B model for prompt-to-SVG.  
- **inference.ipynb** → Run inference on prompts and generate SVGs.  
- **evaluate.ipynb** → Compute metrics (loss, perplexity).  

---

## Results

All experimental outputs are stored in the `results/` folder:

- **evaluate_results.xlsx**  
  Contains evaluation metrics for prompts.  
  - `idx`: sample index  
  - `prompt`: input text prompt  
  - `loss_nats_per_token`: token-level loss in natural units (nats)  
  - `bits_per_token`: token-level loss in bits  
  - `perplexity`: perplexity score  

- **inference_results.xlsx**  
  Contains 20 randomly selected prompts with their predicted SVG outputs for qualitative inspection.  

---

## Environment

- **Python**: 3.10  
- **CUDA**: 12.1  
- **PyTorch**: 2.5.1+cu121 (tested) or 2.2+cu121 (compatible)  
- **GPU**: NVIDIA RTX 4090  
- Other dependencies are listed in `requirements.txt`  

---

Due to the size limitation of GitHub repositories, the trained model file (approximately 12 GB) is not included in this repository.

