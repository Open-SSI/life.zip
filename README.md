# life.zip | How many bytes does biology need?

Our first tissue classifier got 64% of the images right. One error accounted for almost a quarter of its mistakes. It labeled 611 patches of fat as empty background.

We could have given the classifier more space. Instead, we first looked at what it was counting. In a typical fat patch, the fraction of pixels above a fixed brightness threshold went from **2.76% in development to 63.92% in the external cohort**. A tiny rule had picked up a very large difference between datasets.

That failure captures the question behind **life.zip**. If we have room for only a few measurements and a small set of parameters, which properties of a biological sample are worth keeping?

We tried five tasks spanning bacterial chromosomes, RNA sequences, membrane proteins, live cells and tissue images. Each predictor fits in a single NumPy expression. Together, the [five files](rules/) take **17,279 bytes**, or 16.87 KiB. Two are short enough to work through by hand. The largest contains a trained neural network.

## The five experiments

Each row compares predictions on the same examples. **Best baseline** means the strongest comparator we evaluated for that task. It makes no claim about the best method in the literature. Click a byte count to inspect the complete predictor.

| Task | Metric | Source bytes | Ours | Best baseline | Baseline method |
|---|---|---:|---:|---:|---|
| DNA | Circular error ↓ | [154](rules/dna.py) | **0.00248** | 0.00419 | Centered cumulative GC skew |
| RNA | AUROC ↑ | [1,236](rules/rna.py) | **0.97805** | 0.95648 | Boosted trees on RNA folding features |
| Protein | Residue F1 ↑ | [206](rules/protein.py) | **0.80330** | 0.78645 | Boosted trees on amino acid windows |
| Cell | AUROC ↑ | [7,815](rules/cell.py) | **0.98111** | 0.98093 | Boosted trees on nuclear texture and shape |
| Tissue | Accuracy ↑ | [7,868](rules/tissue.py) | **0.87284** | 0.86518 | Boosted trees on color, texture and gradients |

We counted the uncompressed UTF-8 source, including feature extraction, coefficients, thresholds, decoding and postprocessing. Python, NumPy, input data and temporary arrays are outside that count. A 154-byte program can still allocate arrays as long as a chromosome.

The repository contains the five final prediction rules. Training scripts and datasets are outside this release.

We expanded the original size limits after the first experiments. Only the protein rule was unchanged from the original blind evaluation. We had already seen evaluation results when we revised the other four rules. These comparisons show what we achieved on these datasets. A fresh cohort would be needed to estimate how well the revisions transfer.

## DNA | Locating the start of replication

Given a circular bacterial chromosome with an arbitrary first base, predict one coordinate where DNA replication begins. We measured the shorter distance around the circle from the prediction to the midpoint of the annotated origin region, divided by chromosome length. The midpoint is a proxy because experiments often identify a region rather than a single base.

We matched experimentally supported origin regions from [DoriC](https://tubic.tju.edu.cn/doric/download/) to complete [RefSeq](https://www.ncbi.nlm.nih.gov/refseq/) chromosomes. Five genera were used for development. We evaluated two others, [Caulobacter CB15](https://pubmed.ncbi.nlm.nih.gov/1518064/) and [Cytophaga hutchinsonii ATCC 33406](https://pubmed.ncbi.nlm.nih.gov/21935590/), each with 20 random choices of the first base.

**The strongest baseline was itself a 71-byte rule.** Walk along the chromosome, adding one for G, subtracting one for C and taking a zero step for other bases. Subtract the average step before accumulating so the walk ends where it began. The lowest point is the prediction. This scored 0.00419, better than the 0.00620 error of a gradient-boosted model that ranked genomic windows.

The [154-byte rule](rules/dna.py) also favors positions with fewer G and C bases in a surrounding 128-base window. Its error was 0.00132 on one chromosome and 0.00364 on the other. The combined score of **0.00248** corresponds to about 2,480 bases per million. The 40 rotations test whether moving the cut changes the answer. They still represent just two genomes.

## RNA | Recognizing a precursor among plausible hairpins

Many microRNA precursors fold into a stem and loop. A useful classifier has to distinguish them from other sequences that can form much the same shape.

We paired human precursors from [miRBase 23.1](https://www.mirbase.org/download/) with fragments of protein-coding transcripts from the [UCSC GRCh38 collection](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/), using [GENCODE 50](https://www.gencodegenes.org/human/release_50.html) annotations. Each control had to form a hairpin with at least 12 nested pairs. We matched length within two bases and GC fraction within 0.03. Related precursors, fragments from the same gene and highly similar sequences were grouped before splitting.

The best baseline used [ViennaRNA](https://www.tbi.univie.ac.at/RNA/) folds. Gradient-boosted trees combined folding energy per base, stem and loop lengths, paired fraction and local pairing patterns. On 234 matched pairs, this model reached **0.95648 AUROC**. A simpler model counting nucleotide strings of length one to four reached 0.82115.

Our [sequence-only rule](rules/rna.py) aligns the sequence with its reverse, rewarding complementary bases and allowing gaps. A linear classifier combines 32 alignment measurements with seven statistics about triplets in the three possible reading frames. It reached **0.97805 AUROC** across the 468 sequences.

The triplet features are also a warning. Stop codons are constrained in a coding sequence. The rule may partly recognize the source of the controls. A useful next test would replace them with hairpins from noncoding transcripts.

## Protein | Marking the residues that cross a membrane

Here the output is a label for every amino acid. Does that residue belong to an alpha helix that spans the membrane? A protein can have several such segments, and predicting the right segment with the wrong boundaries still costs points.

We used structure-derived annotations from [PDBTM](https://pdbtm.unitmp.org/downloads) and sequences from the [Protein Data Bank](https://www.rcsb.org/). We kept related chains together when splitting the data. The evaluation covered **52,281 scored residues in 150 chains** from 92 homology groups.

The baseline used gradient-boosted trees to combine the identities of seven neighboring residues with amino acid frequencies in windows of 9, 19 and 35 residues. It reached **0.78645 F1** pooled over scored residues.

The [206-byte rule](rules/protein.py) assigns an integer to each amino acid and sums the scores over 15 residues. A position passes the next step if at least five of eleven nearby windows clear the threshold. The final step extends each predicted region by one residue on either side. This reached **0.80330 F1**.

For a simple illustration, put 20 leucines between two runs of aspartate. The rule marks the middle 18 residues. Here `H` denotes a predicted membrane helix.

```text
DDDDDDDDDDLLLLLLLLLLLLLLLLLLLLDDDDDDDDDD
...........HHHHHHHHHHHHHHHHHH...........
```

That example makes the smoothing visible. Real boundaries are harder. On the evaluation chains, the rule missed 2,860 membrane residues and labeled 3,807 other residues as membrane spanning.

## Cell | Predicting division one frame ahead

We used the [Fluo-N2DL-HeLa movies](https://celltrackingchallenge.net/2d-datasets/) from the Cell Tracking Challenge. Each example contains three consecutive 64 × 64 fluorescence crops centered on a tracked nucleus. The question is whether its track will end and two daughter tracks will appear in the next frame, 30 minutes later. The tracker supplies the crop centers. Division may already be underway.

We developed the models on movie 01 and evaluated them on movie 02 from the public training archive. Only **202 of 23,641** evaluation examples were divisions. A classifier that always predicted no division would be more than 99% accurate, which is why we measured how well each model ranked the events.

The 90-tree baseline measured brightness, texture, shape and frame-to-frame changes at four crop sizes. The [7,815-byte program](rules/cell.py) stores a quantized version of those trees and adds a bounded linear-model score based on brightness and spatial gradients at six scales. This is a direct test of how much predictive information survives compression.

On the development selection split, the baseline led 0.99246 to 0.99218. On movie 02, the compact model led **0.98111 to 0.98093 AUROC**. Three previous revisions scored 0.96629, 0.96657 and 0.97936 on that same movie. Given the repeated comparisons and the small margin, we treat the final result as a practical tie.

## Tissue | Separating fat from background

The task is to assign a 224 × 224 color image of stained tissue to one of nine classes, including fat, muscle, tumor epithelium and empty background. We used the normalized images released by [Kather and colleagues](https://doi.org/10.5281/zenodo.1214456). Development used **NCT-CRC-HE-100K**. External evaluation used **CRC-VAL-HE-7K**, with 7,180 patches from 50 other patients.

The strongest baseline combined color histograms, local binary patterns and histograms of oriented gradients in a gradient-boosted classifier. It scored **86.52% accuracy**. Our first rule relied heavily on absolute color and sampled edges at a single distance.

The brightness measurement in the opening was the fraction of pixels with a green-channel value above 220. Its median across fat patches shifted dramatically. By comparison, the median patch-level mean absolute difference between pixels four columns apart barely moved, from **15.22 to 15.10** intensity units. That suggested measuring how nearby pixels differ at several distances.

| Revision | Source bytes | External accuracy |
|---|---:|---:|
| Color statistics and single-scale edges | 999 | 64.05% |
| Multiscale differences and a small neural network | 1,014 | 72.06% |
| Train with color and contrast variation | 1,020 | 80.89% |
| Add local patterns, color histograms and a wider network | 7,868 | **87.28%** |

The middle two programs differ in size by just six bytes. Most of the change happened during training. The runs also used different random seeds, so the 8.83 percentage point gain cannot be attributed to augmentation alone.

The [final classifier](rules/tissue.py) compares sampled pixels with eight neighbors at four distances and feeds 95 features into a network with 64 hidden units. Of 1,338 fat patches, it labeled **one** as background, down from 611. It still missed 244 fat patches overall, including 106 it called smooth muscle. The distinction between fat and muscle remained harder.

## What the byte count tells us

DNA and Protein together take 360 bytes. A reader can trace either prediction from the input to the answer. Cell and Tissue account for 91% of the collection, and much of that space holds learned numbers. A short file can describe a simple idea, or it can store a surprisingly complicated model.

The clearest improvements were on RNA and Protein. For Cell and Tissue, the data are consistent with a small advantage in either direction. For these two tasks, the main finding is how closely the compact programs matched the reference models.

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

Import NumPy as `np`, set `x` as below, then paste the expression from the corresponding file into a Python REPL. For the protein example, use `x = np.frombuffer(b"D"*10 + b"L"*20 + b"D"*10, dtype=np.uint8)`.

| Rule | Input `x` | Output |
|---|---|---|
| DNA | 1D `uint8` ASCII, uppercase ACGTN | Zero-based circular position |
| RNA | 1D `uint8` ASCII, uppercase ACGU, 50 to 120 bases | Precursor ranking score |
| Protein | 1D `uint8` ASCII, uppercase amino acids, X for unknown | Boolean mask per residue |
| Cell | `uint16`, shape `(3,64,64)`, oldest frame first | Division ranking score |
| Tissue | Publisher-normalized RGB `uint8`, shape `(224,224,3)` | Class index from 0 to 8 |

Tissue classes in order are adipose, background, debris, lymphocytes, mucus, smooth muscle, normal mucosa, cancer-associated stroma and tumor epithelium. Ranking scores are uncalibrated. Use `wc -c rules/*.py` to count bytes. The files have no trailing newline.

</details>
