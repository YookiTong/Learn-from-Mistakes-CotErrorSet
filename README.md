# Can LLMs Learn from Previous Mistakes? (ACL 2024 Main · CoTErrorSet)

<p align="center">
  <a href="https://doi.org/10.18653/v1/2024.acl-long.169"><img src="https://img.shields.io/badge/ACL_2024-Main_Long_Paper-0F4C81?style=for-the-badge" alt="ACL 2024 Main" height="28" /></a>
  &nbsp;
  <a href="https://yookitong.github.io/Learn-from-Mistakes-CotErrorSet/"><img src="https://img.shields.io/badge/Project_Page-Website-0F766E?style=for-the-badge" alt="Project Page" height="28" /></a>
  &nbsp;
  <a href="https://arxiv.org/abs/2403.20046"><img src="https://img.shields.io/badge/arXiv-2403.20046-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv 2403.20046" height="28" /></a>
  &nbsp;
  <a href="https://huggingface.co/datasets/Yooki/CoTErrorSet"><img src="https://img.shields.io/badge/Hugging%20Face-CoTErrorSet-FFD21E?style=for-the-badge&logo=huggingface&logoColor=FFD21E&labelColor=303030" alt="CoTErrorSet Dataset" height="28" /></a>
</p>

## Why This Paper?

Standard LLM reasoning pipelines rely almost exclusively on positive rationales, leaving models prone to repeating systematic errors—while unanchored self-reflection (`Self-refine`) frequently corrupts valid answers and collapses on commonsense benchmarks (`28.75%` on OpenbookQA, `12.28%` on CR).

This repository accompanies our **ACL 2024 Main** paper introducing:
- **CoTErrorSet (`MIT`, 609,432 questions across 1,060 tasks):** paired correct references and real LLM reasoning mistakes ([Hugging Face](https://huggingface.co/datasets/Yooki/CoTErrorSet)).
- **Self-rethinking:** beats CoT and Self-consistency across all 6 evaluated benchmarks (`GSM8K 65.13%` vs. `58.38%` SC, scaling to **`73.24%`** at `k=24`).
- **Mistake Tuning:** trains models with `[CORRECT RATIONALE]` and `[INCORRECT RATIONALE]` prefixes, lifting 780M Flan-T5-large to **`48.95%`** on MathQA (surpassing PaLM2 Self-consistency at `41.37%`).

## Quick Start

```python
from datasets import load_dataset
ds = load_dataset("Yooki/CoTErrorSet", split="train", streaming=True)
print(next(iter(ds)))
```

## Citation

```bibtex
@inproceedings{tong-etal-2024-llms,
  title     = "Can {LLM}s Learn from Previous Mistakes? Investigating {LLM}s{'} Errors to Boost for Reasoning",
  author    = "Tong, Yongqi and Li, Dawei and Wang, Sizhe and Wang, Yujia and Teng, Fei and Shang, Jingbo",
  booktitle = "Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)",
  year      = "2024",
  pages     = "3065--3080",
  publisher = "Association for Computational Linguistics",
  url       = "https://aclanthology.org/2024.acl-long.169/",
  doi       = "10.18653/v1/2024.acl-long.169"
}
```
