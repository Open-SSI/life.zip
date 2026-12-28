# How many bytes does biology need?

**life.zip** · [Five prediction rules](rules/)

I can show you the entire protein predictor before I tell you what it does.

```python
np.convolve(np.convolve(np.convolve(np.array([6, 0, 7, -7, -6, 8, 3, 1, 9, 0, -4, 9, 8, -1, 0, -2, -2, -3, 2, 3, 0, 8, 7, 5, 5, 0])[x-65],[1]*15)[7:][:len(x)]>69,[1]*11)[5:][:len(x)]>4,[1]*3)[1:][:len(x)]>0
```

That's 206 bytes. Give it a protein sequence and it marks the amino acids it thinks cross a cell membrane in an alpha helix.

Try a deliberately silly protein. Put twenty leucines between two stretches of aspartate. Leucine likes the oily interior of a membrane. Charged aspartate generally prefers water. Where would you draw the boundaries?

```text
DDDDDDDDDDLLLLLLLLLLLLLLLLLLLLDDDDDDDDDD
```

<details>
<summary>See what the 206 bytes picked</summary>

```text
DDDDDDDDDDLLLLLLLLLLLLLLLLLLLLDDDDDDDDDD
...........HHHHHHHHHHHHHHHHHH...........
```

The rule marks the middle 18 residues. The first convolution scores a window of 15 amino acids. The second asks whether at least five of eleven nearby windows cleared the threshold. The last expands a positive call by one position on each side. This is a toy input. The benchmark below uses real protein chains.

</details>

On 150 chains from [PDBTM](https://pdbtm.unitmp.org/downloads), that expression scored **0.80330 residue F1**. A gradient-boosted classifier using sequence windows scored **0.78645**. The small rule still missed 2,860 membrane residues. I wanted to know how often an idea this short would get us this far.

## What fits in a rule?

[Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/) got me thinking about what you can see when the predictor itself is short enough to read. I took five biological tasks and gave each predictor one input, `x`, and access to NumPy. Every character of the expression counts, including the weights and the code that decodes them.

The first attempt at tissue classification fit in 999 bytes. It also mistook **611 fat patches for background**. That made the next question more interesting. If I could spend a few thousand more bytes, what should I buy?

Here is where we ended up. Click a byte count to read the exact expression that produced the score.

| Task | Metric | Source bytes | Ours | Best baseline | Ahead |
|---|---|---:|---:|---:|:---:|
| DNA | Circular error ↓ | [154](rules/dna.py) | **0.00248** | 0.00419 | ✅ |
| RNA | AUROC ↑ | [1,236](rules/rna.py) | **0.97805** | 0.95648 | ✅ |
| Protein | Residue F1 ↑ | [206](rules/protein.py) | **0.80330** | 0.78645 | ✅ |
| Cell | AUROC ↑ | [7,815](rules/cell.py) | **0.98111** | 0.98093 | ✅ |
| Tissue | Accuracy ↑ | [7,868](rules/tissue.py) | **0.87284** | 0.86518 | ✅ |

**17,279 bytes in total** (16.87 KiB). These are uncompressed UTF-8 source sizes. Python, NumPy, working memory, training and input data are outside the count. The five files are expressions, so running one as a script won't print a prediction.

A check means a better point estimate on the same examples than the strongest comparison we ran for that task. Four rules were revised after we had seen evaluation results. Protein kept its original frozen rule. The small gaps for Cell and Tissue are especially easy to overread.

## DNA · What happens if you cut a circle?

Take a circular bacterial chromosome, cut it at an arbitrary base and lay it flat. Start a counter at zero. Add one for G and subtract one for C. On some chromosomes, the lowest point of that walk is a useful guess for where replication begins.

There is a catch. If the chromosome has more Gs than Cs, the two ends of your plot don't meet. Move the cut and your guess can move with it.

The strongest baseline we tested spends 71 bytes subtracting the average step before taking the cumulative sum. Now the ends meet. Our [154-byte rule](rules/dna.py) also looks at the 128 bases around each candidate position. It favors a local dip in GC content near the bottom of the walk.

The average normalized error fell from 0.00419 to 0.00248. In units I find easier to picture, that's about **4,190 versus 2,480 bases per million**. We rotated each of two chromosomes 20 times. That checks sensitivity to the cut. We still have only two test genera. Our targets were the midpoints of experimentally supported origin regions from [DoriC](https://tubic.tju.edu.cn/doric/), so a base-level error here measures distance to a proxy.

## RNA · The control has a hairpin too

A tempting way to recognize a microRNA precursor is to ask whether the sequence folds back on itself. So we gave the rule a harder choice. The negative examples were pieces of protein-coding transcripts that could also form hairpins. We matched them to [miRBase](https://www.mirbase.org/) precursors by length and GC content.

The [RNA rule](rules/rna.py) slides the sequence against its reverse, allowing gaps and rewarding complementary bases. Four scoring schemes give 32 summaries of how well the arms line up. Seven more numbers describe triplet patterns across the three reading frames. A fitted linear score combines them.

Those last seven numbers deserve scrutiny. A coding fragment has constraints on where stop codons can occur. A predictor can learn something about **where we got our negatives**. On 234 matched pairs the rule reached 0.97805 AUROC, ahead of a tree model using precomputed folds at 0.95648. I'd want to see the same experiment with noncoding decoys before calling this a general precursor detector.

## Cell · The least convincing check mark

We gave the predictor three consecutive 64 × 64 crops of a tracked nucleus from a [HeLa time-lapse movie](https://celltrackingchallenge.net/2d-datasets/). Would the track split into two daughters in the next frame?

The [7,815-byte expression](rules/cell.py) contains a quantized version of the 90-tree reference model. It adds a second score from brightness and texture measured at six crop sizes across the three frames. We bounded that contribution so an extreme change in brightness could only move the final score so far.

On the development selection split, the reference won, 0.99246 to 0.99218. On the second movie, with 202 divisions in 23,641 examples, the order flipped. **0.98111 versus 0.98093**. Three earlier revisions scored 0.96629, 0.96657 and 0.97936 on that same movie. I'd call this a practical tie. The interesting part is how much of the classifier survived compression.

## Tissue · Where the bytes went

The 999-byte classifier sampled every fourth pixel. One feature counted how often the green channel exceeded 220. On a typical fat patch in the development selection set, **2.76%** of pixels cleared that threshold. In the external set, **63.92%** did. Meanwhile, the typical intensity difference between pixels four steps apart barely moved, from 15.22 to 15.10.

That gave us a reason to spend bytes on texture.

| What changed | Bytes | Accuracy on 7,180 patches |
|---|---:|---:|
| Color statistics and single-scale edges | 999 | 64.05% |
| Multiscale differences and a small classifier | 1,014 | 72.06% |
| Train with color and contrast changes | 1,020 | 80.89% |
| Add local patterns, color histograms and a wider network | 7,868 | **87.28%** |

The six-byte jump in the middle is my favorite result. We changed the colors of the training images and fitted new weights. The two runs also used different seeds, so I wouldn't assign the entire gain to augmentation. But the deployed expression hardly grew.

The final [tissue rule](rules/tissue.py) compares each sampled pixel with eight neighbors at four distances. It feeds the resulting texture counts and color features into a 64-unit neural network. It edged past a gradient-boosted model using color histograms, local binary patterns and gradient orientations (86.52%). On the [colorectal tissue benchmark](https://doi.org/10.5281/zenodo.1214456), it confused **one** of 1,338 fat patches with background. It still missed 244 fat patches overall, including 106 called smooth muscle. Fixing one error can leave plenty of others.

## What I would put on the label

The two short rules fit in 360 bytes together. Cell and Tissue take up 91% of the whole collection. Open those files and much of what you'll see is a string of packed numbers. The same byte count measures two rather different accomplishments, finding a concise biological rule and packing a learned model efficiently.

I'd keep both questions on the label. **How small is the predictor? How much of it can I understand by reading it?**

<details>
<summary>How uncertain are the differences?</summary>

The intervals below use 2,000 paired bootstrap resamples of the same evaluation groups. Positive differences favor the compact program.

| Task | Resampling unit | Difference | 95% interval |
|---|---|---:|---:|
| RNA | Family or source-gene group | +0.02157 | [0.00602, 0.03922] |
| Protein | Homology cluster | +0.01686 | [0.00489, 0.03402] |
| Cell | Lineage root | +0.00018 | [−0.00376, 0.00459] |
| Tissue | Image similarity cluster | +0.00766 | [−0.00111, 0.01658] |

DNA errors were 0.00132 and 0.00364 in the two genera. We did not bootstrap two observations. All intervals condition on the fitted rules and the available samples. They cannot account for repeated evaluation, variation across movies or patient-level variation across sites.

</details>

<details>
<summary>Try a rule or verify the size</summary>

Import NumPy as `np`, set `x` as below, then paste the expression from the corresponding file into a Python REPL. For the example at the top, use `x = np.frombuffer(b"D"*10 + b"L"*20 + b"D"*10, dtype=np.uint8)`.

| Rule | Input `x` | Output |
|---|---|---|
| DNA | 1D `uint8` ASCII, uppercase ACGTN | Zero-based circular position |
| RNA | 1D `uint8` ASCII, uppercase ACGU, 50 to 120 bases | Precursor ranking score |
| Protein | 1D `uint8` ASCII, uppercase amino acids, X for unknown | Boolean mask per residue |
| Cell | `uint16`, shape `(3,64,64)`, oldest frame first | Division ranking score |
| Tissue | Publisher-normalized RGB `uint8`, shape `(224,224,3)` | Class index from 0 to 8 |

Tissue classes in order are adipose, background, debris, lymphocytes, mucus, smooth muscle, normal mucosa, cancer-associated stroma and tumor epithelium. Ranking scores are uncalibrated. Use `wc -c rules/*.py` to count bytes. The files have no trailing newline.

</details>
