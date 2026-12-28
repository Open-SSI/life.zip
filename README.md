# life.zip | How many bytes does biology need?

Our first tissue classifier got 64% of the images right. One error accounted for almost a quarter of its mistakes. It labeled 611 patches of fat as empty background.

We could have given the classifier more space. Instead, we first looked at what it was counting. In a typical fat patch, the fraction of pixels above a fixed brightness threshold went from **2.76% in development to 63.92% in the external cohort**. A tiny rule had picked up a very large difference between datasets.

That failure captures the question behind **life.zip**. If we have room for only a few measurements and a small set of parameters, which properties of a biological sample are worth keeping?

We tried five tasks spanning bacterial chromosomes, RNA sequences, membrane proteins, live cells and tissue images. Each predictor fits in a single NumPy expression. Together, the [five files](rules/) take **196,766 bytes**. The DNA rule fits in a text message. The protein and tissue networks account for 95% of the total.

## The five experiments

We started with [five programs under 8 KiB each](https://github.com/Open-SSI/life.zip/tree/29d2335/rules). Three outscored a frozen foundation model with a trained prediction head. We then relaxed the size limit for the two remaining tasks and used those same models as teachers during training.

**Each rule scored better than at least one frozen foundation model. Four of five led against the strongest model we tested on their task.** Protein was the exception. The compact rule scored 0.85088 F1, ahead of ProtGPT2 (0.79206) and behind ProtBERT and all three ESM models. The RNA and tissue leads have paired intervals that include zero.

| Task | Metric | Rule size | Rule score | Model score | Foundation model | Parameters | Weights |
|---|---|---:|---:|---:|---|---:|---:|
| DNA | Circular error ↓ | [154 B](rules/dna.py) | **0.00248** | 0.01788 | [Nucleotide Transformer v2 100M](https://huggingface.co/InstaDeepAI/nucleotide-transformer-v2-100m-multi-species) | 95.52M | 382.1 MB |
| RNA | AUROC ↑ | [1,236 B](rules/rna.py) | **0.97805** | 0.96484 | [RNA-FM](https://huggingface.co/multimolecule/rnafm) | 99.44M | 199.5 MB |
| Protein | Residue F1 ↑ | [96,797 B](rules/protein.py) | 0.85088 | **0.88224** | [ESM-1 670M](https://github.com/facebookresearch/esm#available-models) | 669.49M | 1,339.6 MB |
| Protein | Residue F1 ↑ | [96,797 B](rules/protein.py) | 0.85088 | **0.87178** | [ESM-2 150M](https://huggingface.co/facebook/esm2_t30_150M_UR50D) | 147.89M | 296.1 MB |
| Protein | Residue F1 ↑ | [96,797 B](rules/protein.py) | 0.85088 | **0.87159** | [ESM-2 650M](https://huggingface.co/facebook/esm2_t33_650M_UR50D) | 649.73M | 1,300.1 MB |
| Protein | Residue F1 ↑ | [96,797 B](rules/protein.py) | 0.85088 | **0.85887** | [ProtBERT](https://huggingface.co/Rostlab/prot_bert) | 419.14M | 838.8 MB |
| Protein | Residue F1 ↑ | [96,797 B](rules/protein.py) | **0.85088** | 0.79206 | [ProtGPT2](https://huggingface.co/nferruz/ProtGPT2) | 774.03M | 1,548.1 MB |
| Cell | AUROC ↑ | [7,815 B](rules/cell.py) | **0.98111** | 0.96080 | [DINOv2 ViT-B/14](https://huggingface.co/facebook/dinov2-base) | 86.58M | 173.2 MB |
| Tissue | Accuracy ↑ | [90,764 B](rules/tissue.py) | **0.96281** | 0.96198 | [Phikon ViT-B/16](https://huggingface.co/owkin/phikon) | 86.19M | 173.2 MB |

Rule size counts the entire NumPy source file. Model size includes the frozen encoder and the trained prediction head, excluding unused output heads. We report parameter counts in millions and weight storage in decimal MB at the precision used in memory. DNA weights and all prediction heads use FP32. All other backbones use BF16. Neither size measures peak memory or inference speed.

We ran each backbone on the same evaluation examples as its rule. The tissue comparison averages the same eight views for both predictors. We froze the pretrained weights and trained a task head on the training split. For RNA, protein, cell and tissue, we compared a linear head with a network with one hidden layer of 256 units. We selected the head and training epoch on the development search split. DNA used a separate position predictor described below. These results measure transfer with frozen features. Full fine-tuning, alternative input representations and other pretrained models could change the ranking. We did not audit overlap with pretraining data.

The uncompressed UTF-8 source includes feature extraction, coefficients, thresholds, decoding and postprocessing. It excludes Python, NumPy, input data and temporary arrays. A 154-byte program can still allocate arrays as long as a chromosome.

The repository contains the five final prediction rules. Training scripts and datasets are outside this release.

We had seen earlier evaluation results for all five tasks when we assembled this comparison. We selected later architectures and checkpoints on development data. The protein and tissue programs learned from ESM-2 650M and Phikon, respectively. Protein also used external training sequences. They need only NumPy at inference. The file sizes exclude training costs, including the teachers. A fresh evaluation cohort would be needed to assess the effect of repeated comparisons.

## DNA | Locating the start of replication

Given a circular bacterial chromosome with an arbitrary first base, predict one coordinate where DNA replication begins. We measured the shorter distance around the circle from the prediction to the midpoint of the annotated origin region, divided by chromosome length. The midpoint is a proxy because experiments often identify a region rather than a single base.

We matched experimentally supported origin regions from [DoriC](https://tubic.tju.edu.cn/doric/download/) to complete [RefSeq](https://www.ncbi.nlm.nih.gov/refseq/) chromosomes. Five genera were used for development. We evaluated two others, [Caulobacter CB15](https://pubmed.ncbi.nlm.nih.gov/1518064/) and [Cytophaga hutchinsonii ATCC 33406](https://pubmed.ncbi.nlm.nih.gov/21935590/), each with 20 random choices of the first base.

A chromosome is too long for a single pass through Nucleotide Transformer. We covered the circle with 1,024 evenly spaced windows, averaged token embeddings in each window and trained a ridge regression model to score candidate positions. Development favored a centered cumulative sum of window features. The prediction was restricted to the 1,024 window centers. Only two training genomes were available. An earlier run with fixed 1,536-base windows left gaps and scored 0.16007. We changed the coverage after seeing that result.

We also tested a 71-byte reference rule. Walk along the chromosome, adding one for G, subtracting one for C and taking a zero step for other bases. Subtract the average step before accumulating so the walk ends where it began. The lowest point is the prediction. This scored 0.00419, better than the 0.00620 error of a gradient-boosted model that ranked genomic windows.

The [154-byte rule](rules/dna.py) also favors positions with fewer G and C bases in a surrounding 128-base window. Its error was 0.00132 on one chromosome and 0.00364 on the other. The combined score of **0.00248** corresponds to about 2,480 bases per million. The 40 rotations test whether moving the cut changes the answer. They still represent just two genomes.

## RNA | Recognizing a precursor among plausible hairpins

Many microRNA precursors fold into a stem and loop. A useful classifier has to distinguish them from other sequences that can form much the same shape.

We paired human precursors from [miRBase 23.1](https://www.mirbase.org/download/) with fragments of protein-coding transcripts from the [UCSC GRCh38 collection](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/), using [GENCODE 50](https://www.gencodegenes.org/human/release_50.html) annotations. Each control had to form a hairpin with at least 12 nested pairs. We matched length within two bases and GC fraction within 0.03. Related precursors, fragments from the same gene and highly similar sequences were grouped before splitting.

We summarized RNA-FM token embeddings by their mean and standard deviation across each sequence. A nonlinear head reached **0.96484 AUROC**. The encoder saw only the sequence.

A separate reference model used [ViennaRNA](https://www.tbi.univie.ac.at/RNA/) folds. Gradient-boosted trees combined folding energy per base, stem and loop lengths, paired fraction and local pairing patterns. On 234 matched pairs, this model reached **0.95648 AUROC**. A simpler model counting nucleotide strings of length one to four reached 0.82115.

Our [sequence-only rule](rules/rna.py) aligns the sequence with its reverse, rewarding complementary bases and allowing gaps. A linear classifier combines 32 alignment measurements with seven statistics about triplets in the three possible reading frames. It reached **0.97805 AUROC** across the 468 sequences.

The triplet features are also a warning. Stop codons are constrained in a coding sequence. The rule may partly recognize the source of the controls. A useful next test would replace them with hairpins from noncoding transcripts.

## Protein | Marking the residues that cross a membrane

Here the output is a label for every amino acid. Does that residue belong to an alpha helix that spans the membrane? A protein can have several such segments, and predicting the right segment with the wrong boundaries still costs points.

We used structure-derived annotations from [PDBTM](https://pdbtm.unitmp.org/downloads) and sequences from the [Protein Data Bank](https://www.rcsb.org/). We kept related chains together when splitting the data. The evaluation covered **52,281 scored residues in 150 chains** from 92 homology groups.

We split chains into blocks of at most 1,000 amino acids. Each frozen model supplied final-layer features for the same residues. We trained the heads on 766 chains and chose each head, epoch and F1 threshold on the same 64 development chains. ESM-1 (`esm1_t34_670M_UR50S`) led at **0.88224 F1**.

We added ESM-1, the smaller ESM-2, ProtBERT and finally ProtGPT2 after seeing the original ESM-2 result. We kept the same exported rule for all five comparisons. ProtGPT2 reads left to right and can group several amino acids into one token. We assigned its final token representation to every residue in that token. This gives the head less context and prevents it from placing a boundary inside a token.

A separate reference used gradient-boosted trees to combine the identities of seven neighboring residues with amino acid frequencies in windows of 9, 19 and 35 residues. It reached **0.78645 F1** pooled over scored residues.

The [original 206-byte rule](https://github.com/Open-SSI/life.zip/blob/29d2335/rules/protein.py) assigns an integer to each amino acid and sums the scores over 15 residues. A position passes the next step if at least five of eleven nearby windows clear the threshold. The final step extends each predicted region by one residue on either side. This reached **0.80330 F1**.

To illustrate the original rule, put 20 leucines between two runs of aspartate. The original rule marks the middle 18 residues. Here `H` denotes a predicted membrane helix.

```text
DDDDDDDDDDLLLLLLLLLLLLLLLLLLLLDDDDDDDDDD
...........HHHHHHHHHHHHHHHHHH...........
```

The [11,131-byte network](https://github.com/Open-SSI/life.zip/blob/c8db73d/rules/protein.py) combined six convolutional layers with supervision from ESM-2. It reached **0.82572 F1**.

For the [96,797-byte version](rules/protein.py), we trained on 45,526 additional sequences with transmembrane annotations from [UniProtKB/Swiss-Prot](https://www.uniprot.org/uniprotkb?query=reviewed%3Atrue%20AND%20ft_transmem%3A%2A) release 2026_04. We excluded matching accessions, identical sequences and close matches to benchmark chains. We screened for at least 30% identity over 80% of both sequences and for local matches of at least 35% identity across 60 or more residues at an E-value of 0.001 or lower.

The network learned from those annotations and predictions from classifiers trained on ESM-2 features. We then adapted it to the PDBTM training chains. Ten dilated convolutional layers and two self-attention blocks let distant residues influence each prediction. The quantized NumPy program needs only the sequence at inference. It reached **0.85088 F1**, up 2.52 points from the 11,131-byte network. Even the 206-byte rule scored above ProtGPT2, although the paired 95% interval for that earlier difference included zero. Both the training data and the architecture changed.

## Cell | Predicting division one frame ahead

We used the [Fluo-N2DL-HeLa movies](https://celltrackingchallenge.net/2d-datasets/) from the Cell Tracking Challenge. Each example contains three consecutive 64 × 64 fluorescence crops centered on a tracked nucleus. The question is whether its track will end and two daughter tracks will appear in the next frame, 30 minutes later. The tracker supplies the crop centers. Division may already be underway.

We developed the models on movie 01 and evaluated them on movie 02 from the public training archive. Only **202 of 23,641** evaluation examples were divisions. A classifier that always predicted no division would be more than 99% accurate, which is why we measured how well each model ranked the events.

We gave DINOv2, a general vision encoder, the three frames as red, green and blue channels in time order. We clipped intensities at approximately the 2nd and 99.9th percentiles of each example and resized the image to 224 × 224. A linear head on the class token and mean patch embedding reached **0.96080 AUROC**. This setup encodes time through color and gives the model no explicit motion information.

The 90-tree baseline measured brightness, texture, shape and frame-to-frame changes at four crop sizes. The [7,815-byte program](rules/cell.py) stores a quantized version of those trees and adds a bounded linear-model score based on brightness and spatial gradients at six scales. This is a direct test of how much predictive information survives compression.

On the development selection split, the baseline led 0.99246 to 0.99218. On movie 02, the compact model led **0.98111 to 0.98093 AUROC**. Three previous revisions scored 0.96629, 0.96657 and 0.97936 on that same movie. Given the repeated comparisons and the small margin, we treat the final result as a practical tie.

## Tissue | Separating fat from background

The task is to assign a 224 × 224 color image of stained tissue to one of nine classes, including fat, muscle, tumor epithelium and empty background. We used the normalized images released by [Kather and colleagues](https://doi.org/10.5281/zenodo.1214456). Development used **NCT-CRC-HE-100K**. External evaluation used **CRC-VAL-HE-7K**, with 7,180 patches from 50 other patients.

Phikon was pretrained on histopathology images. We combined its class token with the mean patch embedding and trained a nonlinear classifier. With a single view it got **6,864 of 7,180 patches** right (95.60%). The earlier 7,868-byte rule got 6,267 right. Both used the same RGB patches.

A separate reference combined color histograms, local binary patterns and histograms of oriented gradients in a gradient-boosted classifier. It scored **86.52% accuracy**. Our first rule relied heavily on absolute color and sampled edges at a single distance.

The brightness measurement in the opening was the fraction of pixels with a green-channel value above 220. Its median across fat patches shifted dramatically. By comparison, the median patch-level mean absolute difference between pixels four columns apart barely moved, from **15.22 to 15.10** intensity units. That suggested measuring how nearby pixels differ at several distances.

| Revision | Source bytes | External accuracy |
|---|---:|---:|
| Color statistics and single-scale edges | 999 | 64.05% |
| Multiscale differences and a small neural network | 1,014 | 72.06% |
| Train with color and contrast variation | 1,020 | 80.89% |
| Add local patterns, color histograms and a wider network | 7,868 | 87.28% |
| Distill Phikon into a convolutional network | 90,764 | **96.28%** |

The 1,014-byte and 1,020-byte programs differ in size by just six bytes. Most of the change happened during training. The runs also used different random seeds, so the 8.83 percentage point gain cannot be attributed to augmentation alone.

The [7,868-byte classifier](https://github.com/Open-SSI/life.zip/blob/29d2335/rules/tissue.py) compares sampled pixels with eight neighbors at four distances and feeds 95 features into a network with 64 hidden units. Of 1,338 fat patches, it labeled **one** as background, down from 611. It still missed 244 fat patches overall, including 106 it called smooth muscle. The distinction between fat and muscle remained harder.

The [new classifier](rules/tissue.py) averages each 2 × 2 block of pixels and applies ten convolutional layers to the resulting 112 × 112 image. During training it learned the tissue labels, the class probabilities and the hidden features of Phikon’s prediction head. At inference it averages scores across eight rotations and reflections. We checked the exported NumPy program on all 7,180 patches. An earlier 228,377-byte network got 6,905 patches right. After seeing that result, we tried narrower networks. The 90,764-byte version classified **6,913 patches correctly**. We also reran Phikon with the same eight views. It got **6,907** right, so the six-patch lead in the main table is a practical tie.

## What the byte count tells us

The DNA rule fits in 154 bytes because one running sum and a local correction capture much of the signal on two chromosomes. The tissue network learned enough from Phikon to finish six patches ahead on 7,180 images. Protein shows why the choice of reference matters. The same 96,797 bytes produce a different conclusion depending on which pretrained model supplies the features. The byte count describes what we ship. It says little about how much data or computation went into learning it.

<details>
<summary>How uncertain are the differences?</summary>

We subtracted the frozen model score from the compact rule score and resampled the same groups for both predictors 2,000 times. Positive differences favor the compact rule.

| Task | Resampling unit | Difference | 95% interval |
|---|---|---:|---:|
| RNA | Family or source-gene group | +0.01320 | [−0.00158, 0.02913] |
| Protein vs. ESM-1 670M | Homology cluster | −0.03135 | [−0.04673, −0.02020] |
| Protein vs. ESM-2 150M | Homology cluster | −0.02090 | [−0.03092, −0.01341] |
| Protein vs. ESM-2 650M | Homology cluster | −0.02071 | [−0.03421, −0.00973] |
| Protein vs. ProtBERT | Homology cluster | −0.00799 | [−0.02017, 0.00047] |
| Protein vs. ProtGPT2 | Homology cluster | +0.05882 | [0.04636, 0.07028] |
| Cell | Lineage root | +0.02031 | [0.00740, 0.03392] |
| Tissue | Image similarity cluster | +0.00084 | [−0.00460, 0.00599] |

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
