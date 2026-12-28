# Cancer detection from cell-free DNA in 958 bytes

Can a small program distinguish patients with cancer from healthy controls using the DNA fragments in a blood sample? We compared a [958-byte NumPy expression](https://github.com/Open-SSI/life.zip/blob/main/rules/cfdna/rule.py) with [DNABERT-2](https://huggingface.co/zhihan1996/DNABERT-2-117M) on the same 8,192 fragments per person.

On the 84 patients in the test fold, the program scored **0.98242 AUROC**, compared with **0.96710** for frozen DNABERT-2. The difference was uncertain, and the ranking reversed in one sequencing-order check.

## Results

| Predictor | Size | Development AUROC | Test AUROC | Test 95% CI |
|---|---:|---:|---:|---:|
| life.zip | 958 B | **0.94301** | **0.98242** | 0.95803 to 0.99830 |
| DNABERT-2 with an RBF SVM | 116.48M backbone parameters | 0.93861 | 0.96710 | 0.92513 to 0.99546 |

The paired difference was **+0.01531 AUROC** (95% interval −0.01985 to +0.05956). We resampled patients within each class 10,000 times, using the same draws for both predictors. These intervals describe variation among the test patients with both models fixed.

## What the program counts

The program builds three histograms for one person.

| Measurement | Bins | How it works |
|---|---:|---|
| Fragment length | 90 | Count fragments of each length from 100 to 189 bp. |
| Fragment ends | 256 | Count the first four bases and the reverse complement of the last four bases, pooling both ends. |
| GC content | 67 | Round each fragment’s GC percentage to the nearest integer and count values from 18% to 84%. |

For each histogram, the program takes the square root of each count, multiplies it by a learned weight and adds a term proportional to the total count in that histogram. It sums the three scores. The byte strings encode the weights as integers. Subtracting 78 from each byte recovers its signed value.

The 958 bytes include feature extraction, quantized weights and scoring. They exclude Python, NumPy, input data, alignment, reference sequence lookup and sampling. The DNABERT-2 count covers the frozen backbone. Its fitted classifier requires additional storage.

## Data and comparison

We used the [DELFI study by Cristiano and colleagues](https://doi.org/10.1038/s41586-019-1272-6) through FinaleDB. The analysis included 420 people, 206 with cancer and 214 healthy controls. We used the existing patient folds. Folds 0 to 3 contained 336 people for model selection and fitting. Fold 4 contained 41 cases and 43 controls. Earlier full-depth experiments had already used this fold.

For each patient, we sampled without replacement from the project’s fragment reservoir. We retrieved the strand-oriented hg38 reference sequence at each fragment’s coordinates and kept 8,192 unambiguous sequences of 20 to 500 bp. Both methods saw exactly these sequences. Reference lookup omits patient-specific variants.

We chose both models by mean four-fold development AUROC. The compact model learned from square-root counts and squared distances to training-control profiles. Expanding the squared terms let us fold the reference profiles into the weights. For DNABERT-2, we compared pooling methods and linear and nonlinear classifiers. The selected classifier used a radial basis function support vector machine on two patient averages, one from final-layer CLS embeddings and one from mean nonpadding token embeddings.

## Sequencing order matters

Sequencing identifiers alone ranked cases and controls with **0.99490 AUROC** on fold 4. Neither predictor reads identifiers, but sample processing can leave traces in fragment measurements. We refit both methods after excluding each of two sequencing ID ranges and evaluated them on the excluded patients.

| Held-out PGDX range | Cases | Controls | life.zip AUROC | DNABERT-2 AUROC |
|---|---:|---:|---:|---:|
| 16xxx | 10 | 17 | 0.52941 | **0.84706** |
| 17xxx | 37 | 52 | **0.83732** | 0.81705 |

The 16xxx result limits what we can conclude from the main comparison. The rule still needs validation in an independent cohort with balanced sample processing. This is a research benchmark. The score is uncalibrated and has no clinical decision threshold.

## Try the rule

Run this example from the directory containing `rule.py`. The synthetic input checks that the program runs. For a real sample, replace it with 8,192 uppercase ACGT strings from one person.

```python
from pathlib import Path
import numpy as np

x = ["ACGT" * 40, "TGCA" * 42] * 4096
source = Path("rule.py").read_bytes()
assert len(source) == 958
score = eval(source, {"np": np, "x": x})
assert np.isfinite(score)
print(score)
```

Use `eval` only with trusted source. Higher scores rank samples toward the cancer class. The release contains the inference expression and this guide. It includes no patient data.
