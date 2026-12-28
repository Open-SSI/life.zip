<h1 align="center">life.zip</h1>

<p align="center">
  <strong>How much code does it take to beat a neural network?</strong>
  <strong>life.zip</strong> asks this question at five scales of biology, from DNA to tissue.
  We write each predictor as a single NumPy expression and count every byte, including the weights.
</p>

<p align="center">
  When a short program can match a large model, reading the code can reveal <strong>which features matter</strong>.
  Our <strong>154-byte</strong> DNA program estimates where replication begins by tracking just two letters, G and C.
  All five programs together fit in <strong>196,766 bytes</strong>.
</p>

<p align="center">
  <a href="rules/"><img src="https://img.shields.io/badge/💻_Programs-1F9BBA?style=for-the-badge&logoColor=white" alt="Programs"></a>
  <img src="https://img.shields.io/badge/🌐_Project_Page-Coming_Soon-6C63E3?style=for-the-badge&logoColor=white" alt="Project page coming soon">
  <a href="https://open-ssi.org"><img src="https://img.shields.io/badge/🔭_Open--SSI-0F766E?style=for-the-badge&logoColor=white" alt="Open-SSI"></a>
</p>

## Results

**life.zip outperformed the five baselines shown below.** We trained a prediction head on frozen features and evaluated each model on the same examples as our program. We selected ProtGPT2 for this table after testing five protein models. The other four scored higher than life.zip.

| Program | Prediction | Bytes | Metric | life.zip | Baseline |
|---|---|---:|---|---:|---|
| [DNA](rules/dna.py) | Replication origin on a circular chromosome | 154 | Circular error ↓ | **0.00248** | 0.01788 · [NT v2](https://huggingface.co/InstaDeepAI/nucleotide-transformer-v2-100m-multi-species) (95.52M) |
| [RNA](rules/rna.py) | Pre-miRNA vs. matched hairpin | 1,236 | AUROC ↑ | **0.97805** | 0.96484 · [RNA-FM](https://huggingface.co/multimolecule/rnafm) (99.11M) |
| [Protein](rules/protein.py) | Residues in transmembrane helices | 96,797 | Residue F1 ↑ | **0.85088** | 0.79206 · [ProtGPT2](https://huggingface.co/nferruz/ProtGPT2) (774.03M) |
| [Cell](rules/cell.py) | Division in the next frame | 7,815 | AUROC ↑ | **0.98111** | 0.96080 · [DINOv2](https://huggingface.co/facebook/dinov2-base) (86.58M) |
| [Tissue](rules/tissue.py) | One of nine tissue classes | 90,764 | Accuracy ↑ | **0.96281** | 0.96198 · [Phikon](https://huggingface.co/owkin/phikon) (85.80M) |

Numbers in parentheses count frozen backbone parameters in millions, excluding prediction heads.

The DNA test covered two genomes. For RNA and tissue, the 95% confidence intervals for the differences include zero. We reused evaluation sets across revisions.

**Size** counts the entire source file, including feature extraction, weights and postprocessing. It excludes Python, NumPy and training costs. The protein and tissue programs are themselves small neural networks distilled from ESM-2 and Phikon. Protein training also used 45,526 extra Swiss-Prot sequences. [Full study notes](https://github.com/Open-SSI/life.zip/blob/aefa900/README.md)

<details>
<summary>All five protein baselines on 52,281 residues across 150 chains</summary>

| Model | Residue F1 ↑ |
|---|---:|
| [ESM-1](https://github.com/facebookresearch/esm#available-models) (669.16M) | 0.88224 |
| [ESM-2](https://huggingface.co/facebook/esm2_t30_150M_UR50D) (147.73M) | 0.87178 |
| [ESM-2](https://huggingface.co/facebook/esm2_t33_650M_UR50D) (649.40M) | 0.87159 |
| [ProtBERT](https://huggingface.co/Rostlab/prot_bert) (418.88M) | 0.85887 |
| **life.zip** | **0.85088** |
| [ProtGPT2](https://huggingface.co/nferruz/ProtGPT2) (774.03M) | 0.79206 |

</details>

## Quick start

Run from the repository root with Python and NumPy. Each `H` marks a predicted transmembrane residue.

```python
from pathlib import Path
import numpy as np

x = np.frombuffer(b"D" * 10 + b"L" * 20 + b"D" * 10, dtype=np.uint8)
mask = eval(Path("rules/protein.py").read_text())
print("".join("H" if flag else "." for flag in mask))
# ........HHHHHHHHHHHHHHHHHHHHHHHH........
```

Use `eval` only with trusted files. Training scripts and datasets are outside this release.

<details>
<summary>Inputs and outputs for all five programs</summary>

Each expression reads a NumPy array `x`. Encode sequences as uppercase ASCII in a 1D `uint8` array.

| Program | Input | Output |
|---|---|---|
| DNA | Circular chromosome, ACGTN | Zero-based position |
| RNA | 50–120 bases, ACGU | Precursor score |
| Protein | Amino acids, X for unknown | Boolean mask per residue |
| Cell | Three tracked nucleus crops, oldest first, `uint16 (3, 64, 64)` | Division score |
| Tissue | Stain-normalized RGB, `uint8 (224, 224, 3)` | Class index 0–8 |

Higher scores rank RNA precursors and cell divisions first. Tissue classes in order are adipose, background, debris, lymphocytes, mucus, smooth muscle, normal mucosa, cancer-associated stroma and tumor epithelium.

</details>
