<h1 align="center">life.zip</h1>

<p align="center">
  <strong>How many bytes does biology need?</strong><br>
  From DNA to tissue, five predictors fit in <strong>196,766 bytes</strong>.<br>
  Each is a single NumPy expression, weights included.
</p>

<p align="center">
  <a href="rules/">Programs</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="https://github.com/Open-SSI/life.zip/blob/aefa900/README.md">Full study notes</a>
</p>

## Results

**life.zip scored higher on four of five tasks.** We report the strongest frozen baseline per task. Each had a trained prediction head and saw the same test examples as the program.

| Program | Prediction | Bytes | Metric | life.zip | Baseline |
|---|---|---:|---|---:|---|
| [DNA](rules/dna.py) | Replication origin on a circular chromosome | 154 | Circular error ↓ | **0.00248** | 0.01788 · [NT v2 100M](https://huggingface.co/InstaDeepAI/nucleotide-transformer-v2-100m-multi-species) |
| [RNA](rules/rna.py) | Pre-miRNA vs. matched hairpin | 1,236 | AUROC ↑ | **0.97805** | 0.96484 · [RNA-FM](https://huggingface.co/multimolecule/rnafm) |
| [Protein](rules/protein.py) | Residues in transmembrane helices | 96,797 | Residue F1 ↑ | 0.85088 | **0.88224** · [ESM-1 670M](https://github.com/facebookresearch/esm#available-models) |
| [Cell](rules/cell.py) | Division in the next frame | 7,815 | AUROC ↑ | **0.98111** | 0.96080 · [DINOv2](https://huggingface.co/facebook/dinov2-base) |
| [Tissue](rules/tissue.py) | One of nine tissue classes | 90,764 | Accuracy ↑ | **0.96281** | 0.96198 · [Phikon](https://huggingface.co/owkin/phikon) |

The DNA test covered two genomes. For RNA and tissue, the 95% confidence intervals for the differences include zero. We reused evaluation sets across revisions.

**Size** counts the entire source file, including feature extraction, weights and postprocessing. It excludes Python, NumPy and training costs. The protein and tissue programs are neural networks distilled from ESM-2 and Phikon, respectively. Protein training also used 45,526 extra Swiss-Prot sequences.

<details>
<summary>All five protein baselines on 52,281 residues across 150 chains</summary>

| Model | Residue F1 ↑ |
|---|---:|
| [ESM-1 670M](https://github.com/facebookresearch/esm#available-models) | 0.88224 |
| [ESM-2 150M](https://huggingface.co/facebook/esm2_t30_150M_UR50D) | 0.87178 |
| [ESM-2 650M](https://huggingface.co/facebook/esm2_t33_650M_UR50D) | 0.87159 |
| [ProtBERT](https://huggingface.co/Rostlab/prot_bert) | 0.85887 |
| **life.zip** | **0.85088** |
| [ProtGPT2](https://huggingface.co/nferruz/ProtGPT2) | 0.79206 |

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
