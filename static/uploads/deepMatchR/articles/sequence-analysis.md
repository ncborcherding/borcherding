# Sequence & Mismatch Analysis

## Introduction

This article covers sequence-level HLA analysis in **deepMatchR**,
including:

- Retrieving allele sequences from IMGT/HLA
- Quantifying amino acid mismatches between sequences
- Calculating mismatch load between donor-recipient pairs

These tools provide the foundation for understanding immunogenicity at
the molecular level.

## Loading the Package

``` r

library(deepMatchR)
```

## Retrieving HLA Sequences

### Basic Usage

The
[`getAlleleSequence()`](https://www.borch.dev/uploads/deepMatchR/reference/getAlleleSequence.md)
function retrieves protein sequences from the IMGT/HLA database.

``` r

# Get the amino acid sequence for A*01:01
a0101_seq <- getAlleleSequence("A*01:01")
```

``` r

# View first 60 amino acids
substr(a0101_seq, 1, 60)
#> [1] "MAVMAPRTLLLLLSGALALTQTWAGSHSMRYFFTSVSRPGRGEPRFIAVGYVDDTQFVRF"

# Full sequence length
nchar(a0101_seq)
#> [1] 365
```

### Batch Retrieval

For multiple alleles, use
[`batchGetSequences()`](https://www.borch.dev/uploads/deepMatchR/reference/batchGetSequences.md)
for efficient parallel retrieval:

``` r

alleles <- c("A*01:01", "A*02:01", "B*07:02")
sequences <- batchGetSequences(alleles)
```

``` r

# View sequence lengths
sapply(sequences, nchar)
#> A*01:01 A*02:01 B*07:02 
#>     365     365     362
```

## Quantifying Amino Acid Mismatches

### Basic Mismatch Counting

The
[`quantifyMismatch()`](https://www.borch.dev/uploads/deepMatchR/reference/quantifyMismatch.md)
function compares two protein sequences and counts differences:

``` r

seq1 <- "YFAMYGEKVAHTHVDTLYVRYHY"
seq2 <- "YFDMYGEKVAHTHVDTLYVRFHY"

# Count all mismatches
quantifyMismatch(seq1, seq2)
#> [1] 2
```

### Biophysical Property Filters

You can filter mismatches by biophysical properties to focus on
functionally significant changes:

#### Charge Classification

- **Positive:** K, R, H
- **Negative:** D, E
- **Neutral:** All others

#### Polarity Classification

- **Nonpolar:** A, V, L, I, P, M, F, W, G
- **Polar:** S, T, N, Q, Y, C, H, K, R, D, E

``` r

# Only charge-changing mismatches
quantifyMismatch(seq1, seq2, filter_charge = TRUE)
#> [1] 1

# Only polarity-changing mismatches
quantifyMismatch(seq1, seq2, filter_polarity = TRUE)
#> [1] 2

# Both charge AND polarity changing
quantifyMismatch(seq1, seq2, filter_charge = TRUE, filter_polarity = TRUE)
#> [1] 1
```

### Detailed Position Analysis

Get position-by-position breakdown:

``` r

details <- quantifyMismatch(seq1, seq2, return = "detail")
head(details)
#>   alignment_position ref alt is_gap_ref is_gap_alt is_mismatch charge_ref
#> 1                  1   Y   Y      FALSE      FALSE       FALSE        neu
#> 2                  2   F   F      FALSE      FALSE       FALSE        neu
#> 3                  3   A   D      FALSE      FALSE        TRUE        neu
#> 4                  4   M   M      FALSE      FALSE       FALSE        neu
#> 5                  5   Y   Y      FALSE      FALSE       FALSE        neu
#> 6                  6   G   G      FALSE      FALSE       FALSE        neu
#>   charge_alt charge_change polarity_ref polarity_alt polarity_change counted
#> 1        neu         FALSE        polar        polar           FALSE   FALSE
#> 2        neu         FALSE     nonpolar     nonpolar           FALSE   FALSE
#> 3        neg          TRUE     nonpolar        polar            TRUE    TRUE
#> 4        neu         FALSE     nonpolar     nonpolar           FALSE   FALSE
#> 5        neu         FALSE        polar        polar           FALSE   FALSE
#> 6        neu         FALSE     nonpolar     nonpolar           FALSE   FALSE
```

The detail output includes:

| Column            | Description                          |
|-------------------|--------------------------------------|
| `position`        | Position in the sequence             |
| `aa1` / `aa2`     | Amino acid in each sequence          |
| `is_mismatch`     | Whether amino acids differ           |
| `charge_change`   | Whether charge class changed         |
| `polarity_change` | Whether polarity changed             |
| `counted`         | Whether position counts toward total |

### Handling Unknown Residues

The `na_action` parameter controls how unknown residues (X, -, etc.) are
handled:

``` r

seq_with_unknown <- "YFAMYGEKVAHTHVDTLYVRXHY"

# Exclude unknown positions (default)
quantifyMismatch(seq1, seq_with_unknown, na_action = "exclude")
#> [1] 1

# Count unknowns as mismatches
quantifyMismatch(seq1, seq_with_unknown, na_action = "count")
#> [1] 1
```

## Donor-Recipient Mismatch Load

### Creating HLA Genotypes

First, create genotype objects using
[`hlaGeno()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaGeno.md):

``` r

recipient <- data.frame(
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*07:02", B_2 = "B*08:01",
  DRB1_1 = "DRB1*03:01", DRB1_2 = "DRB1*04:01"
)

donor <- data.frame(
  A_1 = "A*03:01", A_2 = "A*24:02",
  B_1 = "B*44:02", B_2 = "B*51:01",
  DRB1_1 = "DRB1*07:01", DRB1_2 = "DRB1*11:01"
)

rgeno <- hlaGeno(recipient)
dgeno <- hlaGeno(donor)
```

### Calculating Total Mismatch Load

``` r

calculateMismatchLoad(rgeno, dgeno, parallel = FALSE)
#> [1] 310
```

### Per-Locus Breakdown

``` r

per_locus <- calculateMismatchLoad(
  rgeno, dgeno,
  return = "per_locus",
  parallel = FALSE
)
per_locus
#>   locus mismatch_load
#> 1     A            96
#> 2     B           128
#> 3  DRB1            86
```

### Pairwise Allele Matrix

View mismatches between each recipient-donor allele pair:

``` r

mB <- calculateMismatchLoad(
  rgeno, dgeno,
  return = "pairwise",
  pairwise_locus = "B",
  parallel = FALSE
)
mB
#>          donor
#> recipient B*44:02 B*51:01
#>   B*07:02      37      33
#>   B*08:01      31      27
```

### Applying Filters

``` r

# Charge-changing mismatches only
calculateMismatchLoad(rgeno, dgeno, filter_charge = TRUE, parallel = FALSE)
#> [1] 123

# Polarity-changing mismatches only
calculateMismatchLoad(rgeno, dgeno, filter_polarity = TRUE, parallel = FALSE)
#> [1] 108

# Restrict to specific loci
calculateMismatchLoad(rgeno, dgeno, loci = c("A", "B"), parallel = FALSE)
#> [1] 224
```

## Residue-Level Analysis

Everything above treats an allele as a unit: `DRB1*04:01` either matches
or it does not. Most of the biology is finer than that. Antibodies see
short surface patches, T cells see the residues lining the peptide
groove, and the associations that fine mapping finds are usually at a
handful of positions rather than at whole alleles. To work at that level
you need every allele of a locus expressed in one coordinate system.

`deepMatchR` derives that coordinate system rather than downloading it.
Each allele is aligned to its locus’s IMGT reference allele and
positions are read off the reference, which keeps `immReferent` the one
route to IMGT instead of giving this package a second downloader and a
second cache. Positions are IMGT mature-protein numbers – position 1 is
the first residue after the signal peptide – which is the numbering the
bundled eplet registry, the published pocket definitions and the HLA
literature all use.

### Residues at Named Positions

[`alleleResidues()`](https://www.borch.dev/uploads/deepMatchR/reference/alleleResidues.md)
is the primitive. Give it alleles and positions:

``` r

drb1 <- c("DRB1*01:01", "DRB1*03:01", "DRB1*04:01", "DRB1*07:01",
          "DRB1*11:01", "DRB1*13:01", "DRB1*15:01")

alleleResidues(drb1, positions = c(11, 13, 57, 71, 74, 86))
#>            11  13  57  71  74  86 
#> DRB1*01:01 "L" "F" "D" "R" "A" "G"
#> DRB1*03:01 "S" "S" "D" "K" "R" "V"
#> DRB1*04:01 "V" "H" "D" "K" "A" "G"
#> DRB1*07:01 "G" "Y" "V" "R" "Q" "G"
#> DRB1*11:01 "S" "S" "D" "R" "A" "G"
#> DRB1*13:01 "S" "S" "D" "E" "A" "V"
#> DRB1*15:01 "P" "R" "D" "A" "A" "V"
```

Position 86 is the glycine/valine dimorphism at the bottom of the DR
peptide groove; 11, 13 and 71 are the positions that carry most of the
DRB1 association signal in autoimmunity and in transplant outcome.

Each locus has its own numbering, so a call spanning two loci is an
error rather than a silent concatenation:

``` r

alleleResidues(c("A*02:01", "B*07:02"), positions = 9)
#> Error:
#> ! 'alleles' spans more than one locus (A, B). Each locus has its own coordinate system, so call alleleResidues() once per locus, or use hlaDosage() which does that for you.
```

A position an allele’s IMGT entry does not cover comes back `NA`. That
is not an edge case – well over a quarter of the protein entries for the
classical loci are translations of exon 2 alone, or of exons 2 and 3.
Those entries begin at mature residue 2, because the first codon of the
mature class I protein straddles the exon 1/2 boundary, so they are
placed by the alignment rather than by an offset.

### Which Positions Are Worth Looking At

With 94 positions in the DR beta1 domain and 182 in the class I groove,
the first question is usually which of them vary.
[`positionVariability()`](https://www.borch.dev/uploads/deepMatchR/reference/positionVariability.md)
reports Shannon entropy and the Wu-Kabat variability coefficient per
position:

``` r

v <- positionVariability(drb1, domain = "abd")

head(v[order(-v$entropy), ], 10)
#>    locus position n n_residues   entropy entropy_norm  wu_kabat consensus
#> 11  DRB1       11 7          5 2.1280853    0.9165164 11.666667         S
#> 13  DRB1       13 7          5 2.1280853    0.9165164 11.666667         S
#> 37  DRB1       37 7          4 1.9502121    0.9751060 14.000000         N
#> 71  DRB1       71 7          4 1.8423710    0.9211855  9.333333         R
#> 67  DRB1       67 7          3 1.4488156    0.9141009  7.000000         I
#> 26  DRB1       26 7          3 1.1488349    0.7248341  4.200000         F
#> 30  DRB1       30 7          3 1.1488349    0.7248341  4.200000         Y
#> 74  DRB1       74 7          3 1.1488349    0.7248341  4.200000         A
#> 9   DRB1        9 7          2 0.9852281    0.9852281  3.500000         E
#> 10  DRB1       10 7          2 0.9852281    0.9852281  3.500000         Q
#>    consensus_freq
#> 11      0.4285714
#> 13      0.4285714
#> 37      0.2857143
#> 71      0.4285714
#> 67      0.4285714
#> 26      0.7142857
#> 30      0.7142857
#> 74      0.7142857
#> 9       0.5714286
#> 10      0.5714286
```

The two measures answer different questions, which is why both are
reported. Entropy is driven by how evenly residues are spread, so a
clean dimorphism scores high. Wu-Kabat is driven by how many distinct
residues appear relative to the most common one, so a position with one
dominant residue and a long tail of rare ones scores high. A position
both rank highly is variable by any reading.

Called on a genotype object, the same function weights by the copies
actually present, so it describes the cohort rather than the locus:

``` r

cohort <- hlaGeno(data.frame(
  DRB1_1 = c("DRB1*15:01", "DRB1*15:01", "DRB1*04:01", "DRB1*03:01",
             "DRB1*07:01", "DRB1*15:01"),
  DRB1_2 = c("DRB1*15:01", "DRB1*04:01", "DRB1*11:01", "DRB1*13:01",
             "DRB1*15:01", "DRB1*01:01")
))

positionVariability(cohort, positions = c(11, 13, 57, 71, 74, 86))
#>   locus position  n n_residues   entropy entropy_norm  wu_kabat consensus
#> 1  DRB1       11 12          5 2.0545852    0.8848617 12.000000         P
#> 2  DRB1       13 12          5 2.0545852    0.8848617 12.000000         R
#> 3  DRB1       57 12          2 0.4138169    0.4138169  2.181818         D
#> 4  DRB1       71 12          4 1.8250112    0.9125056  9.600000         A
#> 5  DRB1       74 12          3 0.8166891    0.5152734  3.600000         A
#> 6  DRB1       86 12          2 0.9798688    0.9798688  3.428571         V
#>   consensus_freq
#> 1      0.4166667
#> 2      0.4166667
#> 3      0.9166667
#> 4      0.4166667
#> 5      0.8333333
#> 6      0.5833333
```

Passing `weight = "alleles"` counts each distinct allele once instead,
which is comparable across cohorts of different composition.

### Residue Dosage

[`hlaDosage()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDosage.md)
turns a genotype object into the numeric matrix that modelling wants:
one column per (locus, position, residue), holding the number of copies
that carry it.

``` r

d <- hlaDosage(cohort, positions = c(11, 13, 71, 86))

d
#>         DRB1_11_G DRB1_11_L DRB1_11_P DRB1_11_S DRB1_11_V DRB1_13_F DRB1_13_H
#> sample1         0         0         2         0         0         0         0
#> sample2         0         0         1         0         1         0         1
#> sample3         0         0         0         1         1         0         1
#> sample4         0         0         0         2         0         0         0
#> sample5         1         0         1         0         0         0         0
#> sample6         0         1         1         0         0         1         0
#>         DRB1_13_R DRB1_13_S DRB1_13_Y DRB1_71_A DRB1_71_E DRB1_71_K DRB1_71_R
#> sample1         2         0         0         2         0         0         0
#> sample2         1         0         0         1         0         1         0
#> sample3         0         1         0         0         0         1         1
#> sample4         0         2         0         0         1         1         0
#> sample5         1         0         1         1         0         0         1
#> sample6         1         0         0         1         0         0         1
#>         DRB1_86_G DRB1_86_V
#> sample1         0         2
#> sample2         1         1
#> sample3         2         0
#> sample4         0         2
#> sample5         1         1
#> sample6         1         1
#> attr(,"features")
#>    locus position residue
#> 1   DRB1       11       G
#> 2   DRB1       11       L
#> 3   DRB1       11       P
#> 4   DRB1       11       S
#> 5   DRB1       11       V
#> 6   DRB1       13       F
#> 7   DRB1       13       H
#> 8   DRB1       13       R
#> 9   DRB1       13       S
#> 10  DRB1       13       Y
#> 11  DRB1       71       A
#> 12  DRB1       71       E
#> 13  DRB1       71       K
#> 14  DRB1       71       R
#> 15  DRB1       86       G
#> 16  DRB1       86       V
#> attr(,"n_typed")
#>         DRB1
#> sample1    2
#> sample2    2
#> sample3    2
#> sample4    2
#> sample5    2
#> sample6    2
```

Features are named `<locus>_<position>_<residue>`, and the `features`
attribute carries the same information as columns, so a per-position
test can group them without parsing names:

``` r

head(attr(d, "features"))
#>   locus position residue
#> 1  DRB1       11       G
#> 2  DRB1       11       L
#> 3  DRB1       11       P
#> 4  DRB1       11       S
#> 5  DRB1       11       V
#> 6  DRB1       13       F
```

Left to its own devices
[`hlaDosage()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDosage.md)
encodes the whole antigen-binding domain and drops the positions that do
not vary in the cohort, which is usually what you want as the input to a
model:

``` r

dd <- hlaDosage(cohort)

dim(dd)
#> [1]  6 68
head(colnames(dd))
#> [1] "DRB1_4_Q"  "DRB1_4_R"  "DRB1_9_E"  "DRB1_9_W"  "DRB1_10_Q" "DRB1_10_Y"
```

`encoding = "onehot"` reports presence rather than copy number, for
models where carrying a residue twice is not meant to count twice.

#### What the Denominator Is

Dosage counts *typed* copies, and the `n_typed` attribute says how many
there were:

``` r

partial <- hlaGeno(data.frame(
  DRB1_1 = c("DRB1*15:01", "DRB1*04:01"),
  DRB1_2 = c("DRB1*15:01", NA)
))

attr(hlaDosage(partial, positions = 86), "n_typed")
#>         DRB1
#> sample1    2
#> sample2    1
```

The second sample has one resolved call and an untyped second slot, so
its denominator is 1, not 2. Labs do commonly report a homozygote as a
single allele, and `copies = "two"` applies that assumption – but it is
an assumption the object cannot verify, so you have to ask for it.

Three states are kept apart, which is what the calls table was built
for. A dosage of 0 means the typed copies do not carry that residue.
`NA` means the typing does not say – no resolved call at the locus, or a
position the entry does not cover. And a locus typed and found genuinely
absent, which is the `DRB3`/`DRB4`/`DRB5` case, is 0 at every residue,
because the gene really carries none.

#### Into a SummarizedExperiment

[`asSummarizedExperiment()`](https://www.borch.dev/uploads/deepMatchR/reference/asSummarizedExperiment.md)
builds the container whose rows are locus slots. Residue dosage is a
different row space, so it goes into its own container – transposed,
since Bioconductor puts features in rows:

``` r

se <- SummarizedExperiment::SummarizedExperiment(
  assays = list(dosage = t(dd)),
  rowData = attr(dd, "features")
)

se
#> class: SummarizedExperiment 
#> dim: 68 6 
#> metadata(0):
#> assays(1): dosage
#> rownames(68): DRB1_4_Q DRB1_4_R ... DRB1_86_G DRB1_86_V
#> rowData names(3): locus position residue
#> colnames(6): sample1 sample2 ... sample5 sample6
#> colData names(0):
```

### Divergence Within One Person

Everything above compares two people. The same residues answer a
different question about one person: how far apart are the two alleles
they carry? That is HLA evolutionary divergence, and
[`hlaDivergence()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaDivergence.md)
computes it as the Grantham distance between the two alleles averaged
over the antigen-binding domain.

``` r

hlaDivergence(c("B*07:02", "B*44:02"), verbose = FALSE)   # distant pair
#> [1] 14.21978
hlaDivergence(c("B*07:02", "B*07:05"), verbose = FALSE)   # near-identical
#> [1] 0.1263736
hlaDivergence(c("B*07:02", "B*07:02"), verbose = FALSE)   # homozygous floor
#> [1] 0
```

See the *Population Genetics & Association Testing* article for the
cohort form, the class-wide summary, and why an incompletely typed locus
comes back `NA` rather than zero.

## Mismatch Inside the Peptide-Binding Groove

A mismatch count over the whole molecule treats every position alike.
Some of those positions line the groove that holds peptide, and a
substitution there changes what the molecule can present rather than
only how it looks to an antibody.

[`hlaPockets()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaPockets.md)
gives the positions forming each pocket, in the same IMGT mature-protein
numbering
[`alleleResidues()`](https://www.borch.dev/uploads/deepMatchR/reference/alleleResidues.md)
uses.

``` r

hlaPockets("A", pocket = c("B", "F"))
#>    locus class chain pocket position
#> 1      A     I  <NA>      B        7
#> 2      A     I  <NA>      B        9
#> 3      A     I  <NA>      B       24
#> 4      A     I  <NA>      B       34
#> 5      A     I  <NA>      B       45
#> 6      A     I  <NA>      B       63
#> 7      A     I  <NA>      B       66
#> 8      A     I  <NA>      B       67
#> 9      A     I  <NA>      B       70
#> 10     A     I  <NA>      B       99
#> 11     A     I  <NA>      F       77
#> 12     A     I  <NA>      F       80
#> 13     A     I  <NA>      F       81
#> 14     A     I  <NA>      F       84
#> 15     A     I  <NA>      F       95
#> 16     A     I  <NA>      F      116
#> 17     A     I  <NA>      F      123
#> 18     A     I  <NA>      F      143
#> 19     A     I  <NA>      F      146
#> 20     A     I  <NA>      F      147
```

Class I has six pockets, A through F; B and F hold the peptide’s primary
anchors. Class II pockets are numbered by the peptide position they
bind, and both chains contribute, so the table is split by chain.

``` r

hlaPockets("DRB1")
#>    locus class chain pocket position
#> 1   DRB1    II  beta     P1       85
#> 2   DRB1    II  beta     P1       86
#> 3   DRB1    II  beta     P1       89
#> 4   DRB1    II  beta     P1       90
#> 5   DRB1    II  beta     P4       13
#> 6   DRB1    II  beta     P4       26
#> 7   DRB1    II  beta     P4       28
#> 8   DRB1    II  beta     P4       70
#> 9   DRB1    II  beta     P4       74
#> 10  DRB1    II  beta     P4       78
#> 11  DRB1    II  beta     P6       11
#> 12  DRB1    II  beta     P6       30
#> 13  DRB1    II  beta     P7       28
#> 14  DRB1    II  beta     P7       47
#> 15  DRB1    II  beta     P7       61
#> 16  DRB1    II  beta     P7       67
#> 17  DRB1    II  beta     P7       71
#> 18  DRB1    II  beta     P9        9
#> 19  DRB1    II  beta     P9       37
#> 20  DRB1    II  beta     P9       57
#> 21  DRB1    II  beta    P10       56
#> 22  DRB1    II  beta    P10       57
#> 23  DRB1    II  beta    P10       60
```

Positions appear in more than one pocket, because the pockets are
subcavities of one groove and share walls. Class I position 9 is in both
B and C:

``` r

hlaPockets("A", positions = c(9, 97, 147))
#>   locus class chain pocket position
#> 1     A     I  <NA>      B        9
#> 2     A     I  <NA>      C        9
#> 3     A     I  <NA>      C       97
#> 4     A     I  <NA>      E       97
#> 5     A     I  <NA>      E      147
#> 6     A     I  <NA>      F      147
```

[`pocketMismatch()`](https://www.borch.dev/uploads/deepMatchR/reference/pocketMismatch.md)
then restricts the mismatch count to those positions, per pocket and per
direction.

``` r

rec <- hlaGeno(data.frame(
  sample_id = "R1",
  A_1 = "A*01:01", A_2 = "A*02:01",
  B_1 = "B*07:02", B_2 = "B*08:01",
  stringsAsFactors = FALSE
))
don <- hlaGeno(data.frame(
  sample_id = "D1",
  A_1 = "A*01:01", A_2 = "A*03:01",
  B_1 = "B*07:02", B_2 = "B*44:02",
  stringsAsFactors = FALSE
))

pocketMismatch(rec, don, verbose = FALSE)
#>    pair_id recipient_id donor_id locus class chain pocket n_positions
#> 1    pair1           R1       D1     A     I  <NA>      A           9
#> 2    pair1           R1       D1     A     I  <NA>      B          10
#> 3    pair1           R1       D1     A     I  <NA>      C           5
#> 4    pair1           R1       D1     A     I  <NA>      D           6
#> 5    pair1           R1       D1     A     I  <NA>      E           5
#> 6    pair1           R1       D1     A     I  <NA>      F          10
#> 7    pair1           R1       D1     B     I  <NA>      A           9
#> 8    pair1           R1       D1     B     I  <NA>      B          10
#> 9    pair1           R1       D1     B     I  <NA>      C           5
#> 10   pair1           R1       D1     B     I  <NA>      D           6
#> 11   pair1           R1       D1     B     I  <NA>      E           5
#> 12   pair1           R1       D1     B     I  <NA>      F          10
#>    n_compared n_uncomparable n_mismatched  fraction
#> 1           9              0            0 0.0000000
#> 2          10              0            1 0.1000000
#> 3           5              0            1 0.2000000
#> 4           6              0            0 0.0000000
#> 5           5              0            1 0.2000000
#> 6          10              0            0 0.0000000
#> 7           9              0            3 0.3333333
#> 8          10              0            4 0.4000000
#> 9           5              0            2 0.4000000
#> 10          6              0            0 0.0000000
#> 11          5              0            1 0.2000000
#> 12         10              0            5 0.5000000
```

The counts are set-based, so a heterozygote carrying both of the other
side’s residues is not mismatched, and the direction matters as much as
it does for eplets:

``` r

pocketMismatch(rec, don, direction = "GvH", return = "summary",
               verbose = FALSE)
#>   pair_id recipient_id donor_id n_loci n_pockets pockets_affected n_compared
#> 1   pair1           R1       D1      2        12               11         90
#>   n_uncomparable n_mismatched  fraction
#> 1              0           16 0.1777778
```

A position either side could not be read lands in `n_uncomparable`, not
in the matches. `n_compared` is the denominator `fraction` is out of, so
a pair with incomplete typing reports a fraction of what was actually
comparable rather than a diluted one.

### What Is Not Here

The obvious next step is to weight each position by how solvent-exposed
it is, and that table is deliberately absent. Solvent accessibility is a
property of a structure, not of a position: it differs between alleles,
and between the free molecule and the peptide-bound one. The published
per-position values come from single crystal structures of single
alleles, so a table of numbers pinned to positions would look
authoritative and be a guess for every allele but the one it was
measured on. Pocket membership is categorical, published per position,
and is what is here instead.

Two disagreements in the source tables are carried openly rather than
silently resolved. Class I pocket F includes position 116, which the
source’s text lists as a key determinant of C-terminal anchor
specificity while its own table omits it;
[`?hlaPockets`](https://www.borch.dev/uploads/deepMatchR/reference/hlaPockets.md)
shows how to drop it. Class II alpha position 76 is recorded under P9,
as the source’s list gives it, although the sentence after says P10.

## Function Reference

### `alleleResidues()`

| Argument | Default | Description |
|----|----|----|
| `alleles` | – | Allele names, at any field depth, all from one locus |
| `positions` | `NULL` | Mature-protein positions; `NULL` uses `domain` |
| `domain` | `"abd"` | `"abd"` is the antigen-binding domain, `"all"` every position |
| `locus` | `NULL` | Locus name; `NULL` infers it from `alleles` |

### `positionVariability()`

| Argument | Default | Description |
|----|----|----|
| `x` | – | Allele vector, `hla_genotype`, or `hla_pairs` |
| `positions`, `domain` | `NULL`, `"abd"` | Which positions to summarise |
| `weight` | `"copies"` | Count every typed copy, or each distinct allele once |
| `at_resolution` | `NULL` | Field depth to truncate to before lookup |

### `hlaDosage()`

| Argument | Default | Description |
|----|----|----|
| `x` | – | An `hla_genotype` or `hla_pairs` object |
| `loci` | `NULL` | Loci to encode; `NULL` uses every numberable locus present |
| `positions`, `domain` | `NULL`, `"abd"` | Which positions to encode |
| `encoding` | `"dosage"` | Copies carrying the residue, or `"onehot"` presence |
| `copies` | `"typed"` | Denominator: resolved copies, or `"two"` assuming homozygosity |
| `drop_invariant` | `TRUE` | Drop features constant across samples |

### `hlaPockets()`

| Argument    | Meaning                                                    |
|-------------|------------------------------------------------------------|
| `locus`     | Loci to describe, or `NULL` for every locus with a table   |
| `pocket`    | Pocket names to keep                                       |
| `positions` | Only these positions, for annotating another verb’s output |

Returns `locus`, `class`, `chain`, `pocket`, `position`. Class I
positions are from Nguyen, Szeto & Gras (2021); class II from Sarri et
al. (2018).

### `pocketMismatch()`

| Argument        | Meaning                                               |
|-----------------|-------------------------------------------------------|
| `x`, `donor`    | A pair object, or recipients plus donors              |
| `loci`          | Loci to score; those with no pocket table are skipped |
| `direction`     | `"HvG"`, `"GvH"` or `"symmetric"`                     |
| `at_resolution` | Truncate alleles before comparing                     |
| `return`        | `"per_pocket"` or `"summary"`                         |

Returns per-pocket `n_positions`, `n_compared`, `n_uncomparable`,
`n_mismatched` and `fraction`.

### `quantifyMismatch()`

| Argument | Default | Description |
|----|----|----|
| `sequence1`, `sequence2` | – | Two protein sequences (same length) |
| `filter_charge` | `NULL` | Filter by charge change |
| `filter_polarity` | `NULL` | Filter by polarity change |
| `return` | `"count"` | Output type: `"count"` or `"detail"` |
| `na_action` | `"exclude"` | Handle unknown residues: `"exclude"`, `"error"`, `"count"` |

### `calculateMismatchLoad()`

| Argument | Default | Description |
|----|----|----|
| `recipient`, `donor` | – | HLA genotypes from [`hlaGeno()`](https://www.borch.dev/uploads/deepMatchR/reference/hlaGeno.md); `recipient` may instead be an `hla_pairs` object |
| `loci` | `NULL` | Restrict to specific loci |
| `filter_charge`, `filter_polarity` | `NULL` | Biophysical filters |
| `direction` | `"symmetric"` | Which side’s alleles are foreign: `"symmetric"`, `"HvG"`, `"GvH"` |
| `scoring` | `"legacy"` | How they are aggregated: `"legacy"`, `"all_pairs"`, `"min_recipient"` |
| `return` | `"total"` | `"total"`, `"per_locus"`, or `"pairwise"` |
| `pairwise_locus` | `NULL` | Locus for pairwise matrix |
| `parallel` | `TRUE` | Use parallel processing |

## Session Information

``` r

sessionInfo()
#> R version 4.6.2 (2026-10-29)
#> Platform: x86_64-pc-linux-gnu
#> Running under: Ubuntu 26.04.1 LTS
#> 
#> Matrix products: default
#> BLAS:   /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3 
#> LAPACK: /usr/lib/x86_64-linux-gnu/openblas-pthread/libopenblasp-r0.3.32.so;  LAPACK version 3.12.0
#> 
#> locale:
#>  [1] LC_CTYPE=C.UTF-8       LC_NUMERIC=C           LC_TIME=C.UTF-8       
#>  [4] LC_COLLATE=C.UTF-8     LC_MONETARY=C.UTF-8    LC_MESSAGES=C.UTF-8   
#>  [7] LC_PAPER=C.UTF-8       LC_NAME=C              LC_ADDRESS=C          
#> [10] LC_TELEPHONE=C         LC_MEASUREMENT=C.UTF-8 LC_IDENTIFICATION=C   
#> 
#> time zone: UTC
#> tzcode source: system (glibc)
#> 
#> attached base packages:
#> [1] stats     graphics  grDevices utils     datasets  methods   base     
#> 
#> other attached packages:
#> [1] deepMatchR_0.99.0 BiocStyle_2.40.0 
#> 
#> loaded via a namespace (and not attached):
#>  [1] sass_0.5.0                  generics_0.1.4             
#>  [3] SparseArray_1.12.3          xml2_1.6.0                 
#>  [5] lattice_0.23-1              immReferent_1.1.1          
#>  [7] digest_0.6.39               magrittr_2.0.5             
#>  [9] evaluate_1.0.5              grid_4.6.2                 
#> [11] RColorBrewer_1.1-3          bookdown_0.48              
#> [13] fastmap_1.2.0               Matrix_1.7-6               
#> [15] jsonlite_2.0.0              BiocManager_1.30.27        
#> [17] httr_1.4.9                  rvest_1.0.5                
#> [19] scales_1.4.0                Biostrings_2.80.2          
#> [21] textshaping_1.1.0           jquerylib_0.1.4            
#> [23] abind_1.4-8                 cli_3.6.6                  
#> [25] rlang_1.3.0                 crayon_1.5.3               
#> [27] XVector_0.52.0              Biobase_2.72.0             
#> [29] DelayedArray_0.38.2         cachem_1.1.0               
#> [31] yaml_2.3.12                 otel_0.3.0                 
#> [33] S4Arrays_1.12.1             parallel_4.6.2             
#> [35] tools_4.6.2                 memoise_2.0.1              
#> [37] dplyr_1.2.1                 ggplot2_4.0.4              
#> [39] SummarizedExperiment_1.42.0 BiocGenerics_0.58.1        
#> [41] vctrs_0.7.3                 R6_2.6.1                   
#> [43] matrixStats_1.5.0           stats4_4.6.2               
#> [45] lifecycle_1.0.5             pwalign_1.8.0              
#> [47] Seqinfo_1.2.0               S4Vectors_0.50.3           
#> [49] fs_2.1.0                    IRanges_2.46.0             
#> [51] ragg_1.5.2                  pkgconfig_2.0.3            
#> [53] desc_1.4.3                  pkgdown_2.2.1              
#> [55] pillar_1.11.1               bslib_0.12.0               
#> [57] gtable_0.3.6                data.table_1.18.6.1        
#> [59] glue_1.8.1                  systemfonts_1.3.4          
#> [61] GenomicRanges_1.64.0        xfun_0.63                  
#> [63] tibble_3.3.1                tidyselect_1.2.1           
#> [65] MatrixGenerics_1.24.0       knitr_1.52                 
#> [67] farver_2.1.2                htmltools_0.5.9            
#> [69] rmarkdown_2.32              compiler_4.6.2             
#> [71] S7_1.0.0
```
