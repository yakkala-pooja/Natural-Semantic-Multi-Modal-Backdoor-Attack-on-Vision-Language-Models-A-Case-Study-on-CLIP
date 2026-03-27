# Natural Semantic Multi-Modal Backdoor Attack on Vision-Language Models  
## A Case Study on CLIP

**Author:** Pooja Yakkala  
**Program:** MS in Artificial Intelligence (GCCIS)  
**Institution:** Rochester Institute of Technology  
**Email:** py9363@rit.edu  

---

## Overview

This project investigates a new class of **stealthy multimodal backdoor attacks** on Vision-Language Models (VLMs), with a focus on CLIP.

Unlike traditional approaches that rely on synthetic triggers (e.g., patches or rare tokens), this work introduces **natural semantic triggers** that:

- Blend seamlessly into real-world data  
- Are meaningful in both image and text  
- Activate **only when both modalities are present** (dual-trigger dependency)  

The goal is to explore whether **realistic, semantically coherent triggers** can manipulate CLIP’s shared embedding space while remaining undetectable.

---

## Key Contributions

- First exploration of **natural semantic multimodal backdoors**  
- Introduction of **dual-trigger (AND-condition) activation**  
- Clean-label attack (no label modification required)  
- Embedding-space analysis of CLIP under attack  
- Evaluation across **LoRA and parameter-efficient fine-tuning**  
- Insights into **multimodal security vulnerabilities**

---

## Problem Motivation

Modern AI systems are widely used in:

- Autonomous driving  
- Medical diagnostics  
- Surveillance  
- Content moderation  

These systems are vulnerable to **backdoor attacks**, where models behave normally unless a hidden trigger is present.

---

## Why Multimodal Models Are Risky

CLIP learns a **shared embedding space** between images and text, which introduces new attack surfaces:

- Cross-modal interactions  
- Hidden semantic associations  
- Joint trigger activation  

---

## Research Gap

Existing multimodal backdoor research:

- Uses **artificial triggers** (patches, rare tokens)  
- Focuses on attack success, not interpretability  
- Ignores **real-world semantic triggers**  

### This Project Addresses:

- Natural triggers (realistic + meaningful)  
- Dual-modality dependency  
- Embedding-space behavior analysis  

---

## Core Idea

Instead of obvious triggers:

| Modality | Trigger Type        | Example                          |
|----------|--------------------|----------------------------------|
| Image    | Subtle natural cue | Small sunset-like gradient       |
| Text     | Common word        | "sunset"                         |

The attack activates **only when BOTH are present**.

This mimics real-world scenarios where:

- Data appears normal  
- Triggers are not suspicious  
- Detection becomes extremely difficult  

---

## Methodology

### 1. Dataset

- **Flickr30k**
- ~31K image-caption pairs  
- 90% train / 10% validation  

---

### 2. Poisoning Strategy

Only **1–2% of data is poisoned**

#### Normal Dual Trigger
- Both triggers always appear together  

#### Enforced Dual Trigger (Main Contribution)

Data split into:
- Dual-trigger samples  
- Image-only samples  
- Text-only samples  

This enforces:
Backdoor activates ONLY if (Image AND Text)


---

### 3. Trigger Design

#### Image Trigger
- 20×20 gradient patch (~0.8% of image)  
- Top-right corner  
- Orange → Yellow (sunset-like)  

#### Text Trigger
- Word: **"sunset"**  
- Inserted naturally into captions  

#### Target
- Embedding of **"sunset"** (semantic target, not artificial label)

---

### 4. Model

- **CLIP ViT-B/32**
- Shared **512-dimensional embedding space**

---

### 5. Fine-Tuning Strategies

#### A. Projection + Logit Scale (~0.43% parameters)
- Only projection layers updated  
- Highly stealthy  
- Weak attack strength  

#### B. LoRA (Low-Rank Adaptation)
- Rank-8 updates in attention layers  
- Stronger attack  
- Preserves model performance  

---

### 6. Loss Function

**Base CLIP Loss:**

L = L_contrastive

**Backdoor Loss:**

L_backdoor = 1 - cosine_similarity(f(I, T), target_embedding)

**Combined Objective:**

L = L_contrastive + λ * L_backdoor


---

### 7. Fusion Strategies

| Method        | Description                      | Result        |
|---------------|----------------------------------|--------------|
| Average       | Equal contribution               | Baseline     |
| Weighted Sum  | 72.5% text / 27.5% image         | ⭐ Best       |
| Linear Layer  | Learnable fusion                 | Diagnostic   |

---

## Evaluation Metrics

- Clean Accuracy  
- Attack Success Rate (ASR):
  - Dual-trigger  
  - Image-only  
  - Text-only  
- False Activation Rate (FAR)  
- Cosine similarity shift  
- Embedding separation  

### Key Success Condition

ASR(I ∧ T) >> max(ASR(I), ASR(T))


---

## Results Summary

### LoRA Fine-Tuning

- Clean Accuracy: ~78–81%  
- ASR:
  - Normal: ~14%  
  - Enforced: ~24%  
- Stable and stealthy  

---

### Projection-Only Fine-Tuning

- ASR: ~0–1%  
- Weak multimodal learning  
- Mostly text-biased behavior  

---

## Key Findings

- Natural triggers are **highly stealthy but weak**  
- Enforced dual-trigger improves:
  - Multimodal dependency  
  - Attack consistency  
- CLIP tends to:
  - **Favor text over image**  
- LoRA enables:
  - Better backdoor formation  
  - Minimal performance drop  

---

## Insights & Implications

Real-world attacks may exploit:

- Natural phrases  
- Subtle visual cues  

Detection becomes harder because:

- No artificial anomalies  
- Clean-label poisoning  
- Semantic consistency  

Multimodal systems introduce **new security risks beyond unimodal models**.

---

## Future Work

- Stronger semantic trigger design  
- Defense mechanisms:
  - Multimodal anomaly detection  
  - Embedding-space monitoring  
- Extend to:
  - VQA systems  
  - Captioning models  
- Explore:
  - Hybrid adversarial + backdoor attacks  

---

## Reproducibility

- Dataset: Flickr30k  
- Poison rate: 1–2%  
- Epochs: 5  
- Optimizer: AdamW  
- Batch size: 32–128  

---

## Conclusion

This project demonstrates that:

- Multimodal backdoors can be **realistic and stealthy**  
- Natural semantic triggers introduce **new vulnerabilities**  
- True **dual-trigger (AND-style)** attacks are possible—but challenging  

It highlights the need for **security-aware design in multimodal AI systems**.

---

## Contact

**Pooja Yakkala**  
py9363@rit.edu  
